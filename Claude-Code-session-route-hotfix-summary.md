# Claude Code VS Code 幽灵会话路由本地修复总结

> 适用环境：Windows + Claude Code VS Code Extension 2.1.234  
> 修复目标：新建空白会话或隐藏当前会话后，不再因为旧 `session` 路由残留而重新显示旧会话。  
> 修复范围：仅修改 Claude Code VS Code 扩展的 Webview 会话 URL 同步逻辑，不修改 Claude Code、CC Switch、OpenRouter、模型映射或原始会话数据。

## 1. 故障现象

实际观察到的异常流程：

```text
打开一个旧会话
→ 新建空白会话
→ 打开会话历史
→ 界面重新显示旧会话
```

删除或隐藏旧会话后还可能出现：

```text
历史列表中已经没有旧会话
→ 再次打开历史
→ 当前聊天区域却重新显示旧会话正文
```

这类现象可以称为“幽灵会话”：历史列表状态、当前 Webview 状态和磁盘会话状态并不一致。

## 2. 本机取证结果

检查本机日志、Claude 会话文件和 VS Code 状态数据库后确认：

- 旧会话的 `.jsonl` transcript 仍然存在；
- VS Code 全局状态中的 `hiddenSessionIds` 包含旧会话 ID；
- 工作区的 `agentSessions.model.cache` 仍然包含该 ID；
- 历史列表可以隐藏该会话，但当前 Webview 仍可能持有旧 ID；
- 隐藏旧会话以后，日志仍出现针对旧 ID 的 `get_session_request`。

因此 Claude Code 2.1.234 中的 Delete 行为仍然主要是：

```text
保留 JSONL transcript
→ 把会话 ID 加入 hiddenSessionIds
→ 从部分历史列表中隐藏
```

本补丁不改变这种隐藏式删除语义。

## 3. 根因

原版 Webview 会根据当前活动会话 ID 同步 URL：

```javascript
if (sessionId) {
  url.searchParams.set("session", sessionId);
}
```

问题在于：切换到没有 ID 的空白会话时，代码没有删除此前的 `session` 参数。

实际状态可能变成：

```text
当前界面：空白新会话
URL：仍然包含 ?session=<旧会话ID>
```

当会话历史执行刷新或恢复时，扩展会再次读取 URL 中的旧 ID，并可能调用：

```text
loadFromServer()
get_session_request
```

于是旧会话重新出现在当前聊天区域。

## 4. 修复原则

最小修复应当解决旧 ID 的来源，而不是删除会话文件或清空整个缓存。

采用的原则：

1. 有有效会话 ID 时，继续更新 `session` 参数；
2. 当前是无 ID 的空白会话时，删除旧 `session` 参数；
3. 保留合法的历史会话 URL 恢复能力；
4. 不修改 `hiddenSessionIds`、`agentSessions.model.cache` 或 JSONL；
5. 不修改已经生效的 `redacted_thinking` 补丁。

## 5. 实际补丁

修改文件：

```text
$env:USERPROFILE\.vscode\extensions\anthropic.claude-code-2.1.234-win32-x64\webview\index.js
```

逻辑等价于：

```javascript
if (sessionId) {
  url.searchParams.set("session", sessionId);
} else {
  url.searchParams.delete("session");
}

window.history.replaceState({}, "", url.toString());
```

压缩 bundle 中的实际改动是在原有 `searchParams.set()` 后增加：

```javascript
else a.searchParams.delete("session");
```

没有修改 `deleteSession()`、`doListSessions()` 或 `loadFromServer()` 的其他行为。

## 6. 为什么没有直接清空缓存

直接修改或删除以下内容会扩大风险：

```text
hiddenSessionIds
agentSessions.model.cache
原始 .jsonl transcript
```

这些数据还参与历史列表、恢复、Fork、Rewind 或其他 Claude Code 会话功能。

本次故障的直接来源是旧 URL 路由没有随空白会话一起清除，因此只修正 URL 同步即可避免为了一个显示问题破坏会话数据。

## 7. 测试驱动过程

为生产 bundle 建立了回归测试：

```text
claude-session-route-regression.test.mjs
```

测试直接读取 2.1.234 的实际 `index.js`，提取并执行 URL 同步代码，而不是测试一个重新手写的模拟实现。

### 补丁前

```text
空白会话清除旧路由：失败
有效会话更新路由：通过

测试总数：2
通过：1
失败：1
```

失败结果证明原始代码会保留：

```text
?session=old-session-id
```

### 补丁后

```text
空白会话清除旧路由：通过
有效会话更新路由：通过

测试总数：2
通过：2
失败：0
```

同时验证无关 URL 参数仍然保留，不会因为删除 `session` 而破坏其他 Webview 路由状态。

## 8. 隔离 VS Code 验证

补丁写入后，使用独立用户数据目录启动 Claude Code 2.1.234 Extension Development Host，没有操作主 VS Code 窗口，也没有发送模型请求。

验证结果：

```text
合法历史会话可打开：通过
合法 session 参数存在：通过
历史正文“优化后的 Prompt”可见：通过
新建空白会话 session 参数：null
新建空白会话中的旧正文数量：0
redacted_thinking DOM 标记：1
Unsupported content type 报错：0
```

隔离测试窗口、调试端口和临时用户数据目录在测试后均已关闭并清理。

验证截图：

![会话路由补丁验证](./claude-session-route-hotfix-validation.png)

## 9. 与 `redacted_thinking` 补丁的兼容性

会话路由补丁和 `redacted_thinking` 补丁修改的是不同逻辑：

```text
redacted_thinking 补丁
→ 内容块渲染和超长提示词布局

会话路由补丁
→ 当前活动会话 ID 与 Webview URL 同步
```

最终检查结果：

```text
会话路由新分支：1
旧路由分支：0
redacted_thinking 渲染标记：1
redacted_thinking CSS 规则：1
JavaScript 语法：通过
```

两个补丁可以同时存在，不会修改模型推理、Tool Calling、MCP、Subagent 或 Token 使用。

## 10. 保持不变的内容

本次修复没有修改：

- `$env:USERPROFILE\.claude\settings.json`；
- `$env:USERPROFILE\.claude.json`；
- CC Switch 供应商配置；
- OpenRouter Base URL 和认证信息；
- Luna、Haiku、Sonnet、Opus、Fable、Subagent 模型映射；
- `index.css`；
- `hiddenSessionIds`；
- `agentSessions.model.cache`；
- 任何原始会话 JSONL。

受保护 Claude 配置文件在修改前后的 SHA-256 一致。

## 11. 修复边界

本补丁修复的是：

```text
新建空白会话或切换离开旧会话
→ 旧 session URL 参数没有清除
→ 历史刷新时重新加载旧会话
```

它不会把 Claude Code 的 Delete 改成物理删除，也不会清除 VS Code 原生 Agent Sessions 侧栏中的独立缓存。

如果以后出现以下问题，需要单独诊断：

- 原生 Agent Sessions 侧栏仍显示已隐藏会话；
- `.jsonl` 需要永久删除；
- 跨工作区会话缓存不一致；
- Fork、Rewind 或远程会话恢复异常；
- Claude Code 更新后会话路由代码结构发生变化。

## 12. 生效和维护

修改扩展 Webview 文件后，需要执行：

```text
Ctrl+Shift+P
→ 开发人员: 重新加载窗口
```

Claude Code 扩展升级后，本地 `index.js` 通常会被覆盖。升级后应重新检查：

1. 官方版本是否已经加入空白会话的 `searchParams.delete("session")`；
2. 回归测试是否仍能唯一定位 URL 同步代码；
3. `redacted_thinking` 补丁是否仍然存在；
4. 再通过隔离 VS Code 验证后决定是否重新打补丁。

不要把旧版本的完整压缩 bundle 覆盖到新版本。

## 13. 相关文件

```text
Claude-Code-session-route-hotfix-summary.md
claude-session-route-regression.test.mjs
claude-session-route-hotfix-validation.png
```

这些文件只用于记录和验证补丁，不参与 Claude Code 正常运行。
