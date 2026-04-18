## 一键安装提示词

把下面整段复制到 Claude Code 的对话框，回车即可。

---

请帮我把 Claude Code 的 macOS 通知 hooks 装好。步骤：

1. 读取 `~/.claude/settings.json`。若文件不存在，新建为 `{}`。
2. 把现有 `~/.claude/settings.json` 备份到 `~/.claude/settings.json.bak.<当前时间戳>`（时间戳格式 `YYYYMMDD-HHMMSS`）。
3. 把下方 hooks 配置合并进 `settings.json` 的 `"hooks"` 字段：
   - 若 `hooks.Stop` / `hooks.Notification` 已存在，**追加**到已有数组末尾，不要覆盖或删除已有 hooks。
   - 若同一 matcher（`permission_prompt` / `idle_prompt`）下已经存在完全相同的 `command`，跳过不重复添加。
4. 其他字段（例如 `model`、`env`、`statusLine` 等）原样保留，最终 JSON 必须合法。
5. 完成后用一句话告诉我新增了哪几个通知。

要合并的 hooks 配置（macOS only，依赖系统自带 `osascript`）：

```json
{
  "Stop": [
    {
      "hooks": [
        {
          "type": "command",
          "command": "osascript -e 'display notification \"任务已完成\" with title \"Claude Code\" sound name \"Glass\"'"
        }
      ]
    }
  ],
  "Notification": [
    {
      "matcher": "permission_prompt",
      "hooks": [
        {
          "type": "command",
          "command": "osascript -e 'display notification \"需要你的授权\" with title \"Claude Code\" sound name \"Sosumi\"'"
        }
      ]
    },
    {
      "matcher": "idle_prompt",
      "hooks": [
        {
          "type": "command",
          "command": "osascript -e 'display notification \"等待你的输入\" with title \"Claude Code\" sound name \"Sosumi\"'"
        }
      ]
    }
  ]
}
```

---

## 卸载提示词

想卸载时，把下面整段复制给 Claude Code：

请从 `~/.claude/settings.json` 中移除 title 为 `"Claude Code"` 的 osascript 通知 hooks（即本项目安装的 3 个 hook），操作前先备份 `settings.json` 到 `.bak.<时间戳>`。完成后告诉我移除了哪几个。
