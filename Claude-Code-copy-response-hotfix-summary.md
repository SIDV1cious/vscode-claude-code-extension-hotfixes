# Claude Code VS Code「复制回复」本地补丁说明

## 1. 文档目的

本文记录 Windows 本机 Claude Code VS Code 扩展 `2.1.234` 的「复制回复」本地补丁，说明：

- 为什么需要该补丁；
- 补丁修改了什么；
- 哪些数据会被复制；
- 哪些内容明确不会被复制；
- 如何验证、回滚及应对扩展升级；
- 补丁为何不会改变模型性能、路由和配置。

适用扩展目录：

```text
$env:USERPROFILE\.vscode\extensions\anthropic.claude-code-2.1.234-win32-x64
```

实际修改文件：

```text
$env:USERPROFILE\.vscode\extensions\anthropic.claude-code-2.1.234-win32-x64\webview\index.js
```

---

## 2. 原问题

Claude Code VS Code 面板可以渲染 Markdown，但当前扩展没有为每条 assistant 回复提供类似 ChatGPT 的「复制回复」操作。

直接用鼠标选择渲染后的网页文字再复制，得到的是浏览器根据 DOM 生成的纯文本，可能丢失或改变：

- `#` / `##` 标题标记；
- Markdown 有序列表和无序列表标记；
- `**粗体**`、反引号等语法；
- 三反引号代码围栏；
- 原始段落间距。

因此，本补丁不从渲染后的 DOM 反向拼接 Markdown，而是直接读取该条 assistant 消息在 Webview 状态中的原始 `text` content block。

---

## 3. 设计目标

目标行为：

```text
已完成的 assistant 回复
        ↓
显示复制图标
        ↓
点击“复制回复”
        ↓
提取该回复所有 text content block
        ↓
按原顺序用空行连接
        ↓
navigator.clipboard.writeText(rawMarkdown)
```

必须满足：

1. 复制原始 Markdown，而不是渲染后的 DOM 文本；
2. 保留标题、列表、粗体、行内代码和代码围栏；
3. 不复制用户提示词；
4. 不复制 `thinking` 或 `redacted_thinking`；
5. 不复制 `tool_use`、`tool_result` 等工具内容；
6. 流式响应未结束时不显示按钮；
7. synthetic/progress 消息不显示按钮；
8. 剪贴板权限失败时只显示失败状态，不让 Webview 崩溃；
9. 不改 Claude Code 会话记录和 JSONL；
10. 不改 CC Switch、OpenRouter、API Key 或模型映射。

---

## 4. 补丁实现

### 4.1 提取原始 Markdown

补丁新增了纯函数 `ClaudeCopyResponseMarkdown(message)`，逻辑等价于：

```javascript
function ClaudeCopyResponseMarkdown(message) {
  return message.content
    .filter((block) => block.content.type === "text")
    .map((block) => block.content.text || "")
    .filter((text) => text.length > 0)
    .join("\n\n");
}
```

这意味着：

- 只接受 `text` block；
- 保持 text block 原始顺序；
- text block 内部字符不做格式化或重写；
- 多个 text block 之间加入一个空行；
- thinking、redacted thinking 和工具 block 不会进入剪贴板。

### 4.2 控制按钮显示时机

补丁新增了 `ClaudeShouldShowCopyResponse(message, status)`，只有同时满足以下条件才显示按钮：

```text
消息存在 uuid
且不是 synthetic 消息
且状态不是 progress
且至少存在一个 text block
且不存在 isPartial block
```

因此，按钮不会在模型仍在流式生成时提前复制半截内容。

### 4.3 复制按钮组件

补丁新增 `ClaudeCopyResponseButton`：

- 使用扩展现有的按钮容器和 hover 样式；
- 使用扩展已经打包的复制图标和成功图标；
- 点击后调用 `navigator.clipboard.writeText(rawMarkdown)`；
- 成功时暂时显示 `已复制 Markdown`；
- 失败时暂时显示 `复制失败`；
- Promise rejection 已被捕获，不会向 Webview 冒泡。

按钮带有稳定的测试标记：

```html
data-copy-response
```

### 4.4 插入位置

按钮被插入到已完成的 assistant message 操作区域，不修改：

- Markdown renderer；
- reasoning/thinking 数据；
- 消息 reducer；
- session 路由和历史逻辑；
- feedback/点赞点踩逻辑；
- API 请求和模型响应；
- 全局 `Ctrl+C` 行为。

---

## 5. 修改边界

生产 bundle 一共只有三项逻辑编辑：

1. 插入 Markdown 提取函数、可见性函数和按钮组件；
2. 在 assistant message 渲染函数中计算按钮可见性；
3. 在已完成 assistant message 中挂载复制按钮。

验证脚本会把这三项修改反向移除，并检查反演后的文件 SHA-256 是否与修改前备份完全一致。

验证结果：

```json
{
  "status": "verified",
  "currentSha256": "ee7976e2a8615ff9a54f86d7f480c0260a25f0e4c44069bbaad89e99fbce8577",
  "prePatchSha256": "a506126316440bc05c93db7bbe547c6a8264a602361a14d9fb42dca7b527d7c6",
  "reverseMatchesPrePatch": true
}
```

`reverseMatchesPrePatch: true` 表示：除上述三项复制按钮修改外，没有其他 bundle 内容发生变化。

已有的两个本地修复标记也保持不变：

- `redacted_thinking` 渲染兼容修复；
- 新会话清除旧 `session` URL 参数的修复。

---

## 6. 测试过程与结果

### 6.1 测试驱动验证

补丁应用前先运行回归测试，测试因生产代码中不存在复制功能而失败：

```text
AssertionError: missing production marker: function ClaudeCopyResponseMarkdown
```

应用补丁后，同一测试通过：

```text
PASS: copy-response production helper and button preserve raw Markdown
```

覆盖场景包括：

- 单一 text block 原样复制；
- 多个 text block 保持顺序并用空行连接；
- thinking/redacted_thinking/tool block 被排除；
- 无 text block 时不显示按钮；
- partial 流式消息不显示按钮；
- synthetic 和 progress 消息不显示按钮；
- 点击事件传递精确 payload；
- 剪贴板拒绝时进入失败状态且不抛出未处理异常。

### 6.2 JavaScript 语法验证

```powershell
node --check "$env:USERPROFILE\.vscode\extensions\anthropic.claude-code-2.1.234-win32-x64\webview\index.js"
```

结果：退出码 `0`。

### 6.3 隔离 VS Code 真实 Webview 验证

在独立 VS Code 用户目录中加载真实 Claude Code `2.1.234` Webview，打开已有 assistant 回复，并点击真实复制按钮。

为了不覆盖用户当时的系统剪贴板，测试只在 `navigator.clipboard.writeText` 外部边界捕获 payload；生产按钮、DOM、React 状态和点击事件均为真实路径。

结果：

```json
{
  "status": "PASS",
  "buttonCount": 1,
  "copiedChars": 4967,
  "copiedSha256": "6e7ef8e566aef4e88e4524c9588bea5223c1b784ad117717c4beee7094a2a76e",
  "exactJsonlMatch": true,
  "headingMarkers": 8,
  "orderedListMarkers": 53,
  "codeFenceMarkers": 12,
  "unsupportedRedactedThinking": 0
}
```

`exactJsonlMatch: true` 表示复制 payload 与该条 assistant 回复在 JSONL 中保存的原始 Markdown 完全一致。

---

## 7. 对模型性能和配置的影响

该补丁只运行在 VS Code Webview 的 assistant 消息操作区域。

它不会：

- 改变 prompt；
- 增加模型 token；
- 改变上下文窗口；
- 改变 reasoning effort；
- 修改 API 请求或响应；
- 修改 OpenRouter provider routing；
- 修改 Luna、DeepSeek、Opus、Fable 或 Subagent 映射；
- 修改 MCP、permissions、plugins、theme 或 bypass permissions。

按钮只在用户点击时把已经存在于内存中的文本交给浏览器剪贴板 API，因此不会影响大模型的实际推理速度和输出质量。

补丁完成后的配置完整性检查结果：

```text
ANTHROPIC_BASE_URL 正确：是
ANTHROPIC_AUTH_TOKEN 存在：是（未输出值）
ANTHROPIC_API_KEY 为空：是
主模型 Luna[1M]：未改变
Haiku Luna[1M]：未改变
Sonnet DeepSeek V4 Pro[1M]：未改变
Opus Claude Opus 5[1M]：未改变
Fable Claude Fable 5[1M]：未改变
Subagent Luna[1M]：未改变
```

---

## 8. 使用方法

补丁写入后需要重新加载 VS Code：

```text
Ctrl+Shift+P
→ Developer: Reload Window
```

也可以完整退出并重新打开 VS Code。

使用时：

```text
将鼠标移到一条已完成的 Claude 回复上
→ 点击回复底部的复制图标
→ 状态提示“已复制 Markdown”
→ 粘贴到 Markdown 编辑器或聊天输入框
```

---

## 9. 相关文件

### 生产文件

```text
$env:USERPROFILE\.vscode\extensions\anthropic.claude-code-2.1.234-win32-x64\webview\index.js
```

### 修改前回滚备份

```text
$env:USERPROFILE\.vscode\extensions\anthropic.claude-code-2.1.234-win32-x64\webview\index.js.codex-copy-response-prepatch.bak
```

### 应用补丁脚本

```text
<ARTIFACT_DIR>\apply-claude-copy-response-hotfix.mjs
```

### 回归测试

```text
<ARTIFACT_DIR>\claude-copy-response-regression.test.mjs
```

### 精确 diff 反演验证

```text
<ARTIFACT_DIR>\verify-claude-copy-response-hotfix.mjs
```

### 真实 Webview 点击验证脚本

```text
<ARTIFACT_DIR>\validate-claude-copy-response-ui.cjs
```

### UI 验收截图

```text
<ARTIFACT_DIR>\claude-copy-response-ui-validation.png
```

---

## 10. 回滚方法

如需撤销本次复制按钮补丁，将专用备份复制回生产文件：

```powershell
Copy-Item `
  -LiteralPath "$env:USERPROFILE\.vscode\extensions\anthropic.claude-code-2.1.234-win32-x64\webview\index.js.codex-copy-response-prepatch.bak" `
  -Destination "$env:USERPROFILE\.vscode\extensions\anthropic.claude-code-2.1.234-win32-x64\webview\index.js" `
  -Force
```

然后执行：

```text
Developer: Reload Window
```

该专用备份是在复制按钮补丁应用之前创建的，因此回滚复制按钮时仍会保留当时已经存在的其他本地修复。

---

## 11. 扩展更新和汉化插件注意事项

这是针对 Claude Code VS Code `2.1.234` bundle 的本地 hotfix，不是 Anthropic 官方发布的功能。

以下操作可能覆盖补丁：

- Claude Code 扩展升级；
- 重新安装 Claude Code 扩展；
- 手动执行汉化插件的“重新加载汉化”或“还原原版”；
- 其他工具重写 `webview/index.js`。

升级后不要直接把旧 `index.js` 覆盖到新版本。正确做法是：

1. 检查新版本是否已经原生提供复制回复；
2. 检查旧补丁锚点是否仍然唯一；
3. 针对新 bundle 重新生成补丁；
4. 先运行失败测试，再应用补丁；
5. 运行语法、回归、反演和真实 UI 点击验证。

当前 `apply-claude-copy-response-hotfix.mjs` 路径固定为 `2.1.234`，不得不经检查就用于未来版本。

---

## 12. 最终结论

当前本机 Claude Code VS Code `2.1.234` 已实现：

```text
assistant 回复原始 Markdown
→ 点击复制图标
→ 精确写入剪贴板
```

并同时满足：

```text
Markdown 格式保留：✅
不复制 thinking/redacted_thinking：✅
不复制工具调用：✅
不复制用户提示词：✅
不复制未完成的流式正文：✅
剪贴板失败不崩溃：✅
原 redacted_thinking 修复不变：✅
原 session 路由修复不变：✅
Claude Code / CC Switch / OpenRouter 配置不变：✅
模型性能和请求链路不变：✅
```
