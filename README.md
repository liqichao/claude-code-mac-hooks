# Claude Code macOS 通知 Hooks

> 挂 Claude 跑长任务，你顺手去回个消息、刷了会儿手机——回来发现它早就卡在"需要授权"那步一直等你。这个项目让 Claude 在**任务完成 / 请求授权 / 等待输入**时用 macOS 原生通知把你叫回来。

![demo][image-1]

- **平台**：macOS（依赖系统自带 `osascript`，不支持 Linux / Windows）
- **零依赖**：不用 `brew` 装任何东西，macOS 开箱即用
- **零数据留存**：不读你的 prompt，不写数据库，不写日志
- **零覆盖**：合并式安装，不动你 `settings.json` 的其它字段

---

## 为什么做这个

同类方案也能弹通知，但代价往往比你想象的大：要打开 `UserPromptSubmit` hook 把你每次发给 Claude 的 prompt 原文落盘到本地 SQLite、要 `brew install` 一个外部工具、甚至把工作目录路径拼进 shell 命令执行。

做通知本来只需要两个信号："任务完成"和"需要你回来"。这个项目就停在这里：

|                      | 某Notify工具                                    | 本项目                         |
| -------------------- | -------------------------------------------- | --------------------------- |
| 读你发给 Claude 的 prompt | 是，全文入 SQLite                                 | **否**                       |
| 所需 hook 权限           | `UserPromptSubmit` + `Stop` + `Notification` | 仅 `Stop` + `Notification`   |
| 外部依赖                 | 需要 `brew install terminal-notifier`          | **零**（macOS 自带 `osascript`） |
| 本地数据留存               | 数据库 + 日志文件                                   | **零**，通知弹完即散                |
| 命令拼接注入面              | 把 `cwd` 插值进 shell 命令                         | 纯静态命令，不拼接任何数据               |
| 安装方式                 | 改配置 + 跑脚本 + brew                             | 复制一段提示词给 Claude Code        |

一句话：想知道 Claude 是不是在等你，不必让通知工具读完你发给 Claude 的每一句话。

---

## 一键安装

复制下面整段，粘贴到 Claude Code 的对话框，回车即可。它会自动备份并合并到 `~/.claude/settings.json`，不覆盖你已有的配置。

````text
请帮我把 Claude Code 的 macOS 通知 hooks 装好。步骤：

1. 读取 ~/.claude/settings.json。若文件不存在，新建为 {}。
2. 把现有 ~/.claude/settings.json 备份到 ~/.claude/settings.json.bak.<当前时间戳>（时间戳格式 YYYYMMDD-HHMMSS）。
3. 把下方 hooks 配置合并进 settings.json 的 "hooks" 字段：
   - 若 hooks.Stop / hooks.Notification 已存在，追加到已有数组末尾，不要覆盖或删除已有 hooks。
   - 若同一 matcher（permission_prompt / idle_prompt）下已存在完全相同的 command，跳过不重复添加。
4. 其他字段（model、env、statusLine 等）原样保留，最终 JSON 必须合法。
5. 完成后用一句话告诉我新增了哪几个通知。

要合并的 hooks 配置（macOS only，依赖系统自带 osascript）：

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
````

装好后重启一下 Claude Code 会话即可生效。

---

## 三个提醒时刻

| 什么时候响            | 对应 hook                          | 通知文案   | 系统音    |
| ---------------- | -------------------------------- | ------ | ------ |
| 长任务终于跑完          | `Stop`                           | 任务已完成  | Glass  |
| Claude 要你授权某个工具  | `Notification.permission_prompt` | 需要你的授权 | Sosumi |
| Claude 卡住等你输入下一步 | `Notification.idle_prompt`       | 等待你的输入 | Sosumi |

完整源配置在 [`hooks.json`][1]，就 3 行 `osascript`，点进去审一眼——这类工具本来就该一眼看穿。

---

## 卸载

复制下面整段给 Claude Code：

```text
请从 ~/.claude/settings.json 中移除 title 为 "Claude Code" 的 osascript 通知 hooks
（即本项目安装的 3 个 hook），操作前先备份 settings.json 到 .bak.<时间戳>。
完成后告诉我移除了哪几个。
```

---

## 通知没弹出来？

1. **系统设置 → 通知**：确保「脚本编辑器」或「osascript」允许通知。macOS 首次触发时会弹权限请求。
2. **勿扰模式**：专注模式开着的话通知会被静默。
3. **系统音**：系统设置 → 声音 → 「播放用户界面声效」要打开，否则只有通知没有声音。
4. **手动测试一下**：在终端跑一行

```bash
osascript -e 'display notification "测试" with title "Claude Code" sound name "Glass"'
```

   能弹就说明 hooks 也能正常触发。

## License

MIT

[1]:	hooks.json

[image-1]:	assets/demo.png