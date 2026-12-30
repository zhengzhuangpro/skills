# herdr-agent

通过 Herdr 分屏运行可见子 Agent。默认在当前窗格右侧打开 Claude Code，任务结束后保留窗格。

仅在用户明确要求 Herdr、分屏或可见子 Agent 时创建窗格。普通子任务和内部调度沿用原有方式。

## 安装

确保本机可用 `herdr-app`、`hc`、Python 3 和目标 CLI。在仓库根目录运行

```bash
npx skills add ./skills --skill herdr-agent
```

## 使用示例

- “启动一个可见子 Agent，先不用发任务。”
- “用 Herdr 打开 Codex，检查当前改动并汇总风险。”
- “看看刚才那个 Herdr 子任务完成了吗，帮我验收。”

完整流程见 [SKILL.md](SKILL.md)。
