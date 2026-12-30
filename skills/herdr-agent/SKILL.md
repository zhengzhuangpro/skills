---
name: herdr-agent
description: 仅在用户明确要求启动可见子 Agent、用 Herdr 分屏运行 Claude Code 或 Codex，或跟进已有 Herdr 子任务时使用。仅咨询操作方式、编写规则或普通开发请求时不启动子 Agent。
---

# Herdr 可见子 Agent

仅当用户明确要求使用 Herdr、分屏或可见子 Agent 时，才创建窗格。用户只说“启动子 Agent”“并行处理”或“交给 Claude Code 做”，不触发本技能。主 Agent 自行安排的内部子 Agent、后台任务和普通命令沿用原有执行方式，不使用 Herdr 或 hc。不得因本技能主动启动子 Agent。

跟进已有任务时复用对应的 terminal ID，直接读取进度。用户指定的 CLI、分屏方向和任务目录优先。

## 创建窗格

1. 运行 `herdr-app ls` 和 `herdr-app status`，优先定位发起会话所在窗格，否则使用当前活动的终端窗格。记录其 pane ID。
2. 在任务目录中执行以下命令。将 `pane_id` 设为上一步的 ID。默认在右侧启动交互式 Claude Code，用户指定 Codex 时将 `agent_cli` 改为 `codex`。

```bash
agent_cli=claude
argv=$(python3 -c 'import json, os, sys
print(json.dumps(["/bin/sh", "-c", "cd \"$1\" && exec \"$2\"", "herdr", os.getcwd(), sys.argv[1]]))' "$agent_cli")
herdr-app do pane.split --pane "$pane_id" --direction right --argv "$argv"
```

3. 从返回结果记录新终端的 `terminal_id`，用 `hc read "$terminal_id"` 核对 CLI 和工作目录，等待输入提示。不要将源 pane ID 用作 terminal ID。仅要求启动时，确认就绪后告知用户窗格位置即可。

## 下发与验收

- 将任务目标、范围、限制和验收条件写入变量 `task`，用 `hc send "$terminal_id" "$task"` 发送一次。该命令自动回车。发送状态不明时先读取终端，避免重复执行。
- 定期用 `hc read "$terminal_id" --lines 100` 跟踪进度，必要时增加历史行数。遇到登录或授权提示时告知用户，不强制代答。
- 主 Agent 核对实际回复和交付物。代码任务检查相关 diff 并运行适用的测试。汇总完成内容、验证结果和遗留问题，区分子 Agent 自述与主 Agent 已验证的结果。
- 保留窗格供用户查看和交互。Herdr 不可用或启动失败时说明原因，不自动改用后台子 Agent。
