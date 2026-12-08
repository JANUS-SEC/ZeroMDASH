# 复盘报告：gVisor VULN-007 环境准备失败未重试

- **事件类型**：PoC 环境准备失败且未触发修复重试
- **复盘日期**：2026-11-30
- **涉及运行**：`.zeromdash/workspace_for_gvisor`
- **涉及发现**：`VULN-007`
- **涉及节点**：`prepare_environment_and_debugger`
- **报告状态**：草稿

---

## 1. 事件概述

`VULN-007` 的 `plan_poc` 和 `prepare_environment_and_debugger` 两个 Agent 调用都返回
`rc=0`，但最终 PoC 状态为：

```text
VULN-007: environment_failed attempts=0
```

最终结果同时表现为：

```json
{
  "status": "environment_failed",
  "environment_manifest": {},
  "attempt_count": 0,
  "attempts": [],
  "errors": []
}
```

prepare Agent 实际已经返回了详细失败原因和环境 manifest，但编排器只保留了
`environment_failed` 终态，没有保留失败证据，也没有触发第二次环境修复尝试。

## 2. 影响

- PoC 生成在 `generate_poc` 之前终止，`build_and_execute_poc`、`debug_poc` 和
  `verify_poc` 均未执行。
- 一个可以由 Agent 自行修复的 rootfs staging 路径错误被直接归类为终态。
- 失败原因只存在于 attempt log，`poc_results` 和 `final_state.json` 中没有可操作信息。
- 结果看起来像运行器自身失败，容易误导后续排查。

## 3. 事实链

### 3.1 rootfs 被解压到错误目录

prepare Agent 在环境沙箱中执行了等价的 rootfs staging 命令：

```bash
S="$P/smoke"
mkdir -p "$S/rootfs-a2" "$S/bundle-a2"

docker export "$CID" > "$S/rootfs.tar"
docker run --rm --privileged ubuntu:24.04 \
  tar -C "$S/rootfs-a2" -xf "$S/rootfs.tar"

"$R" spec -bundle "$S/bundle-a2" -- /bin/sh -c 'cat /data/marker-a'
```

rootfs 实际位于：

```text
$S/rootfs-a2
```

但 `runsc spec -bundle "$S/bundle-a2"` 生成的 OCI 配置指向：

```text
$S/bundle-a2/rootfs
```

该目录没有被创建，也没有被 symlink 或 bind mount 到 rootfs-a2。

### 3.2 runsc 正确报告源路径不存在

runsc 启动时返回：

```text
Error setting up root FS: binding rootfs
".../env/smoke/bundle-a2/rootfs" at "/proc/fs/root":
no such file or directory
```

失败发生在 `runsc/cmd/sandboxsetup/gofer_mount.go:204`。后续把绑定目标改为
`spec.Root.Path` 后仍然返回同一 `ENOENT`，说明缺失的是 rootfs 源路径，而不是
`/proc/fs/root`。

### 3.3 Agent 返回了合法失败结果

prepare Agent 最终返回：

```json
{
  "status": "failed",
  "environment_manifest": {
    "backend": "agent_sandbox",
    "build_profiles": [],
    "resource_limitations": {},
    "source": {}
  },
  "summary": "Production runsc systrap sandbox startup fails before application startup.",
  "error": "binding rootfs at /proc/fs/root returns ENOENT"
}
```

该 JSON 是 schema 合法的 prepare 结果，`agent_invocation.json` 中为：

```json
{
  "returncode": 0,
  "ok": true
}
```

### 3.4 编排器短路并丢弃失败证据

`PocGenService.run_record()` 调用 `_prepare()` 后立即检查：

```python
if prepared is None or prepared.get("status") != "ready":
    status = "environment_failed"
    return self._finish(...)
```

此时没有保存 `prepared["environment_manifest"]`，也没有把 `summary` 或 `error`
写入 `errors`。因此最终结果中：

```text
environment_manifest = {}
attempt_count = 0
errors = []
```

## 4. 根因分析

### 4.1 直接原因

prepare Agent 创建的 rootfs staging 路径与 OCI `root.path` 不一致。环境验证命令
已经暴露 `bundle-a2/rootfs` 不存在，但 Agent 没有修正并重新执行验证。

### 4.2 编排器缺陷

`_prepare` 只验证输出 schema，把 `status=failed` 视为合法最终输出，没有环境修复
循环。通用输出重试只覆盖 JSON 无效或 artifact 缺失，不会对语义失败重新调用 Agent。

### 4.3 可观测性缺陷

失败 manifest、failure reason 和 runsc 证据没有被写入 finding 级终态，导致
`environment_failed` 成为不可解释的布尔结果。

### 4.4 为什么不是 runsc 缺陷

- `bundle-a2/rootfs` 在 runsc 启动前就不存在。
- 替换绑定目标后仍然是同一 `ENOENT`。
- 修复 staging 路径后，该错误可以在不修改 runsc 的前提下避免。

## 5. 修复

### 5.1 prepare 阶段的有界 Agent 修复循环

`PocGenService._prepare()` 现在维护独立的环境尝试循环，并新增以下配置：

```yaml
poc:
  prepare_max_attempts: 3
  prepare_max_no_progress_rounds: 2
```

循环边界和停止条件由代码控制：

- `status=ready`：退出循环并进入 PoC 生成。
- `failure.retryable=false`：立即停止。
- 相同 failure signature 连续达到阈值：停止，避免重复无效修复。
- attempt 预算耗尽：保留最后一次失败证据并进入 `environment_failed`。

### 5.2 重试原因可被 Agent 直接读取

每次 prepare 尝试都会写入：

```text
poc/<run>/environment_attempts/attempt-N.json
```

记录包含：

- 本次 `status`、`summary`、`error`
- `failure.reason`、`failure.retryable`
- `failure.evidence`、`failure.repair_plan`
- environment manifest
- failure signature

下一次 Agent prompt 明确包含：

```text
Environment preparation attempt: 2/3
Previous environment attempt: <attempt-1.json>
Retry cause: <上一次失败原因>
```

prompt 要求 Agent 先读取上一次尝试，改变失败的 staging 或 readiness 检查，不得
机械重复同一失败命令；只有实际 smoke/readiness 检查成功后才能返回 `ready`。

### 5.3 失败证据进入最终结果

prepare 失败时，`poc_results` 现在保留：

```json
{
  "environment_manifest": {},
  "environment_attempts": [],
  "errors": []
}
```

预算耗尽后会包含实际失败 manifest、全部 attempt 记录和最后一条 failure reason。
每个语义重试使用独立 attempt log 名称，避免覆盖前一次的 stdout/stderr。

### 5.4 保持通用重试层不变

`_invoke_with_output_retry()` 仍只负责单次 Agent 调用、JSON/artifact 校验和格式
重试。环境语义、修复预算和无进展停止由 prepare phase 自身负责，避免把合法的
`status=failed` 错标成输出格式错误。

## 6. 验证

### 6.1 新增测试

覆盖以下行为：

- 第一次返回 `status=failed`，第二次修复成功；第二次 prompt 包含上次原因和
  attempt 文件路径。
- `failure.retryable=false` 时只调用一次。
- 相同 failure signature 连续出现时按无进展阈值停止。
- 最终 `environment_failed` 保留失败 manifest、attempt 记录和 failure reason。

### 6.2 测试结果

```text
PoC generation:        27 tests passed
PoC generation + CLI:  36 tests passed
Pipeline:              11 tests passed
Full test suite:       486 tests passed
```

同时通过：

```text
python -m compileall zeromdash/poc_gen zeromdash/prompts.py tests/test_poc_gen.py
git diff --check
```

## 7. 残余风险

- 是否能够修复仍由 Agent 判断；代码只负责提供证据和限制预算，不硬编码具体环境
  修复步骤。
- `failure` 为可选字段。Agent 未提供结构化 failure 时，代码会回退到 `error` 或
  `summary`，可重试性默认为 true。
- 当前没有替 Agent 执行通用 readiness oracle；不同目标的 readiness 命令仍由
  prepare Agent 根据 build/debug 需求决定。
- 若失败根因是非重试型宿主机能力缺失，Agent 应返回 `failure.retryable=false`，
  否则会在预算内产生有限次无效尝试。

## 8. 改进结论

本次关键缺口不在 Step 4 或最终 `finalize_poc`，而在 prepare 阶段没有把
“Agent 明确报告的环境失败”转化为下一次有上下文的修复尝试。修复后将职责边界固定为：

```text
Agent：诊断原因、提出 repair plan、重新准备并验证环境
Code：传递失败证据、限制重试预算、检测无进展、记录终态
```

这保持了 Agent-Native 的修复能力，同时让每次重试可解释、可审计、可停止。
