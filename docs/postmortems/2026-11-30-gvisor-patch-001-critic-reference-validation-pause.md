# 复盘报告：gVisor `patch-001` critic 引用校验失败导致扫描暂停

- **事件类型**：流程暂停（artifact 语义校验失败）
- **复盘日期**：2026-11-30
- **涉及运行**：`<cwd>/.zeromdash/workspace_for_gvisor`
- **涉及节点**：`critic_subtask` / `patch-001`
- **暂停时间**：2026-11-29 17:40 CST（09:40 UTC）

---

## 1. 问题

### 1.1 现象

`patch-001` 的 critic 运行返回成功，stdout 和 `review.json` 也都是可解析的 JSON，
但 ZeroMDASH 在 artifact 语义校验阶段判定失败：

```text
Runtime recovery: node=critic_subtask subtask=patch-001
Failure: artifact: obligation_assessments[2].hypothesis_ids references unknown hypothesis
```

artifact 与 stdout 内容一致，因此两个结果通道都以同一错误被拒绝。自动重试和显式
fallback 耗尽后，主进程进入人工恢复交互：

```text
ZeroMDASH paused: automatic retries and explicit fallbacks exhausted for node 'critic_subtask'.
Please provide a temporary runtime/config/provider/model for this node.
runtime [codex]:
```

截至 2026-11-30 00:31 CST，主进程仍停留在该 prompt，期间没有活动的 Codex 子进程。

### 1.2 影响范围

暂停发生时，扫描已完成 103/145 个 canonical subtask：

```text
spec     50 / 82
vuln     48 / 50
patch     4 / 7
feature   1 / 6
```

已生成 69 个 primitive，但 chain、summary、`final_state.json` 和
`gate_result.json` 均未开始或生成。由于恢复方式要求人工选择 runtime，扫描在无人
值守状态下停留约 6 小时 50 分钟后才被发现。

本次暂停不是模型 API 失败、磁盘写满或源码分析失败。触发点位于模型输出之后、
review 结果被接受之前的确定性引用完整性校验。

### 1.3 可复核事实

失败 review 中，`coverage_verdict.obligation_assessments[2]` 对应
`patch-001:obl-03`，其映射为：

```json
{
  "obligation_id": "patch-001:obl-03",
  "status": "open",
  "hypothesis_ids": [
    "patch-001:hyp-03",
    "patch-001:hyp-04",
    "patch-001:req-01",
    "patch-001:req-02",
    "patch-001:req-03",
    "patch-001:hyp-06"
  ]
}
```

当前 investigation 的 `hypothesis_results[]` 只包含：

```text
patch-001:hyp-01
patch-001:hyp-02
patch-001:hyp-03
patch-001:hyp-04
patch-001:hyp-06
patch-001:req-01
patch-001:req-02
```

`patch-001:req-03` 不在当前 investigation 结果中。它出现在同一份 review 的：

```json
{
  "hypothesis_id": "patch-001:req-03",
  "obligation_ids": ["patch-001:obl-03"],
  "statement": "A new falsification requirement for the nvproxy host-FD identity primitive."
}
```

因此，本次错误中的 “unknown hypothesis” 并非模型凭空生成的 ID，而是
`required_hypotheses[]` 中真实存在、但尚未进入当前 investigation 结果集的
forward reference。

---

## 2. 直接原因

校验器在
`zeromdash/nodes/core/hypothesis_batch.py:444-449` 构造合法 ID 集合时，只使用当前
investigation 的 `hypothesis_results[].hypothesis_id`：

```python
result_ids = {
    _nonempty(item.get("hypothesis_id"))
    for item in results
    if isinstance(item, dict)
}
```

随后在 `zeromdash/nodes/core/hypothesis_batch.py:550-552` 对每个 obligation
assessment 执行引用检查：

```python
mapped = assessment.get("hypothesis_ids")
if not isinstance(mapped, list) or any(
    _nonempty(item) not in result_ids for item in mapped
):
    return None, (
        f"obligation_assessments[{index}].hypothesis_ids "
        "references unknown hypothesis"
    )
```

`patch-001:req-03` 只属于 review 的 `required_hypotheses[]`，不属于当前
`hypothesis_results[]`，因此被判定为 unknown。校验在遍历
`obligation_assessments` 时直接返回，review 未被接受。

该错误是确定性的：只要 artifact 仍把 `patch-001:req-03` 放入
`obligation_assessments[2].hypothesis_ids`，无论模型运行时如何变化，校验都不会
通过。`patch-001` 的最后几次 critic 调用均返回 `rc=0`，但 artifact 都被同一
引用规则拒绝，最终耗尽重试和 fallback。

---

## 3. 间接原因

### 3.1 Schema、提示词与校验器表达的不是同一套引用语义

`review.schema.json` 只把 `hypothesis_ids` 约束为“非空字符串数组”，没有表达
“只能引用当前 investigation 的 `hypothesis_results`”这一跨字段限制。

同时，critic 提示词要求：

- 独立检查发现遗漏分支时添加 `required_hypotheses[]`；
- 相关状态组合尚未解决时保持 coverage open；
- `required_hypotheses[].obligation_ids` 指定新假设对应的 obligation。

这些规则自然允许 critic 把 `req-03` 关联到 `obl-03`。模型随后把同一关联同时写入
`required_hypotheses[].obligation_ids` 和
`obligation_assessments[].hypothesis_ids`，输出在 JSON Schema 层面完全合法，
直到自定义语义校验阶段才被拒绝。

### 3.2 `required_hypotheses` 的 ID 生命周期没有显式隔离

`required_hypotheses[]` 表示下一轮需要调查的新假设，而
`obligation_assessments[].hypothesis_ids` 被校验器解释为当前轮已有结果。
契约没有说明这两个字段属于不同的 ID 生命周期。

`patch-001` 前几轮已经将 `req-01`、`req-02` 晋升为当前 investigation 的
`hypothesis_results`；本轮 critic 又提出 `req-03`。对模型而言，`req-*` 是同一个
连续命名空间；对校验器而言，只有已晋升的 `req-01`、`req-02` 合法，
新提出的 `req-03` 不合法。该生命周期差异没有在 schema 或提示词中表达。

### 3.3 校验顺序放大了语义歧义

validator 在检查 `obligation_assessments[].hypothesis_ids` 时尚未解析
`required_hypotheses[]`，因此无法区分：

- 一个完全不存在的 ID；
- 一个本轮新提出、明确用于解释 open obligation 的 required hypothesis。

两种情况被折叠为同一条 “unknown hypothesis” 错误。模型收到的反馈也没有列出具体
未知 ID 或允许的 ID 集合，无法从错误文本直接判断 `req-03` 属于“未来轮次 ID”，
于是同一模型在后续尝试中继续生成相同的语义结构。

### 3.4 重试只更换执行次数，没有纠正契约歧义

`critic_subtask` 的自动重试继续使用相同 runtime、profile 和 model，并把同一
校验错误作为反馈重新提交。由于根因位于 schema、提示词和 validator 对 ID 语义的
分歧，而不是单次生成随机错误，重复调用没有解决冲突。该节点没有配置可切换的
fallback，重试次数耗尽后流水线只能暂停等待人工 runtime 输入。

### 3.5 open obligation 的映射语义未区分“已有证据”和“待调查要求”

失败的 assessment 状态为 `open`，并不需要用已有 hypothesis 证明 obligation
已满足。critic 将 `patch-001:req-03` 同时写入 `required_hypotheses[]` 和
`hypothesis_ids[]`，并在 `unresolved_cases[]` 的文字中描述对应的未完成运行时
证据，用于表达“该 obligation 仍由哪些 pending 问题支撑”。

validator 将 `hypothesis_ids` 统一解释为“已有的 evidence-bearing hypothesis”，
没有为 open assessment 定义 required hypothesis 的可引用规则。这使 `open`
assessment 的语义与校验规则不一致，属于契约层面的结构缺口。

---

## 4. 修复方案

### 4.1 显式分离证据引用与待调查引用

没有简单放宽 `hypothesis_ids` 的 unknown-ID 校验，也没有把 required hypothesis
当作已有结果。`obligation_assessments[]` 新增可选字段：

```json
{
  "obligation_id": "patch-001:obl-03",
  "status": "open",
  "hypothesis_ids": ["patch-001:hyp-03", "patch-001:hyp-04"],
  "required_hypothesis_ids": ["patch-001:req-03"],
  "reasoning": "Existing evidence is preserved; the new requirement remains pending."
}
```

两个数组的生命周期和用途不同：

- `hypothesis_ids` 只能引用当前 investigation 的 `hypothesis_results[]`，表示已有证据；
- `required_hypothesis_ids` 只能引用同一份 review 中声明、且属于同一 obligation 的
  `required_hypotheses[]`，表示后续工作；
- pending hypothesis 不构成证据，不能用于 `satisfied` assessment，也不能闭合
  obligation 或 package。

该设计保留了 critic 对 open coverage 的完整解释，同时继续禁止把未调查假设晋升为
事实或结论。后续轮次仍通过现有 manifest 机制接收并调查 required hypothesis；轮次耗尽
时，已有 finalizer 会把它保留为无证据的 inconclusive observation。

### 4.2 对旧输出做安全归一化

旧提示词可能把 required ID 混写进 `hypothesis_ids`。validator 先完整解析并校验
`required_hypotheses`，再检查 obligation assessment，不再依赖原来的字段检查顺序。

当混写 ID 确实在同一份 review 的 `required_hypotheses[]` 中声明、且关联当前
obligation 时，validator 将其从 `hypothesis_ids` 移至 `required_hypothesis_ids`。
归一化发生在 review 被接受之前，stdout 和 artifact 使用同一规则，因此不需要再次
调用模型修复这类纯结构问题。

以下情况仍然拒绝：

- 完全没有声明的 hypothesis ID；
- 跨 obligation 的 required hypothesis 引用；
- `required_hypothesis_ids` 中不存在于 `required_hypotheses[]` 的 ID；
- 用 pending hypothesis 支撑 `satisfied` assessment；
- 存在 required hypothesis 时尝试关闭 package。

未知 ID 的错误现在包含具体 ID，便于区分真正的拼写错误和可安全归一化的旧输出。

### 4.3 同步模型契约和修复反馈

中英文 critic role、JSON Schema 和 schema-repair prompt 均已补充上述规则，明确
`hypothesis_ids` 与 `required_hypothesis_ids` 不能混用。架构文档同步记录引用语义，
避免后续修改重新把两种生命周期合并。

主要修改位置：

- `zeromdash/nodes/core/hypothesis_batch.py`：解析、归一化和跨字段校验；
- `zeromdash/presets/contracts/review.schema.json`：声明新字段及其 pending 语义；
- `zeromdash/presets/roles/critic_subtask.md`：英文 critic 契约；
- `zeromdash/presets/roles/zh_CN/critic_subtask.md`：中文 critic 契约；
- `zeromdash/nodes/critic_subtask.py`：修复重试提示；
- `tests/test_nodes_subtask_flow.py`：兼容和负向边界测试。

---

## 5. 验证与恢复

### 5.1 自动化测试

在本地及部署目标环境分别运行了相关测试，均通过：

```text
subtask flow + runtime recovery: 162 tests
critic + presets:                 55 tests
patched source combined run:     218 tests
```

新增测试覆盖旧混写输出的归一化、pending 引用不能满足 obligation、未知 ID 拒绝以及
跨 obligation 引用拒绝。`git diff --check` 和 Python 语法编译检查也通过。

### 5.2 现场 artifact 回放

使用本次失败时实际保存的 `finding.json` 和 `review.json` 回放 validator：

- 原 validator 继续以 `references unknown hypothesis` 拒绝原始 review；
- 仅把 `req-03` 分离到 `required_hypothesis_ids` 后，原 validator 即可接受；
- 安装修复后的 validator 直接接受原始 review，并保留已有 evidence IDs，同时将
  `patch-001:req-03` 归一化为 pending ID；
- 没有生成 `batch_contract_errors`，没有把 pending hypothesis 当作证据或结论。

这证明修复针对的是实际触发条件，而不只是人工构造的测试样例。

### 5.3 部署与恢复

未提交或推送代码。仅导出代码、测试及模型契约的 patch，在独立源码目录应用到干净
副本，通过测试后使用 uv 从该目录安装；复盘中不包含内部运行路径或访问信息。

旧进程已停止，并使用原恢复参数从现有 workspace 重启。恢复入口复用已落盘的
canonical results，仅重新派发未完成的 subtask，不从头重跑扫描。启动后进程正常，
没有再出现本次 unknown-hypothesis 引用错误。

## 6. 后续建议

- 保持 evidence IDs 与 pending IDs 的字段边界，后续扩展 coverage 状态时同步更新
  schema、role prompt 和 validator。
- 无人值守运行使用已有的 `ZEROMDASH_NONINTERACTIVE=1`，避免确定性 artifact 错误
  长时间停在交互式 runtime prompt。
- 对反复出现的契约错误优先保留并回放原始 artifact，先判断能否安全归一化，避免仅
  通过增加模型重试或切换 runtime 处理确定性结构问题。
