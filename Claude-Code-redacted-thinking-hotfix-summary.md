# Claude Code VS Code `redacted_thinking` 本地修复总结

> 适用环境：Windows + Claude Code VS Code Extension 2.1.233  
> 修复目标：隐藏 `Unsupported content type: redacted_thinking`，同时保证最终正文正常显示。  
> 修复范围：仅修改 VS Code 扩展的 Webview 渲染和布局，不修改 Claude Code、CC Switch、OpenRouter 或模型配置。

## 1. 故障现象

部分模型响应会包含合法的：

```text
redacted_thinking
```

VS Code 扩展原本不能正确展示这种内容块，可能出现：

```text
Unsupported content type: redacted_thinking
```

初步隐藏错误块以后，报错消失，但超长提示词场景中最终正文仍看起来像“消失了”。

## 2. 先确认问题不在模型和 API

检查 Claude Code 的 JSONL 会话记录和扩展日志后，确认 Luna 实际完整返回了：

```text
redacted_thinking
→ thinking
→ text
→ stop_reason=end_turn
```

证据包括：

- 最终 `text` 已完整写入 JSONL；
- 模型请求没有取消、中断或网络错误；
- 会话状态最终从 `running` 变为 `idle`；
- CLI 可以读取同类响应；
- 故障集中在 VS Code Webview 显示层。

因此可以排除模型没有返回正文、OpenRouter 路由错误、配置错误或 Claude Code 后端进程中途退出。

## 3. 第一次修复为什么不够

最初在内容渲染组件中遇到 `redacted_thinking` 时直接返回空内容：

```javascript
return null;
```

这可以让错误文字消失，但只解决“未知类型被渲染成错误提示”的问题，没有解决正文被其他页面元素覆盖的问题。

如果 `return null` 只发生在 Webview 渲染组件中，它通常不会删除 JSONL 原始块；但仅隐藏错误并不等于整个显示链路正常。

## 4. 正文“消失”的真正原因

通过 Chrome DevTools Protocol 连接隔离启动的 VS Code Webview，直接检查真实 DOM、计算样式和节点位置，发现：

```text
超长用户提示词高度：约 4239px
用户提示词容器：position: sticky
用户提示词层级：z-index: 2

assistant 正文高度：约 7305px
```

超长用户提示词和 assistant 正文几乎从同一个纵坐标开始绘制。

实际发生的是：

```text
assistant 正文已经存在
        ↓
超长用户提示词被 sticky 固定
        ↓
用户提示词覆盖在 assistant 正文上方
        ↓
用户仍然只看到原始提示词
        ↓
看起来像“最终正文被吞掉”
```

所以本机复现中的正文不是被 API、模型或会话数据层吞掉，而是被 VS Code Webview 的 sticky 布局覆盖。

## 5. 最终采用的两层补丁

### 5.1 渲染层：识别并隐藏 `redacted_thinking`

修改文件：

```text
$env:USERPROFILE\.vscode\extensions\anthropic.claude-code-2.1.233-win32-x64\webview\index.js
```

为 `redacted_thinking` 增加专门分支，逻辑等价于：

```html
<div
  data-content-type="redacted_thinking"
  aria-hidden="true"
  hidden
></div>
```

作用：

- 不再走 `Unsupported content type` 兜底分支；
- 不向用户展示隐藏思考内容；
- 保留可供布局规则识别的 DOM 标记；
- 不修改或删除 JSONL 中的原始数据。

### 5.2 布局层：只在故障回合取消 sticky 覆盖

修改文件：

```text
$env:USERPROFILE\.vscode\extensions\anthropic.claude-code-2.1.233-win32-x64\webview\index.css
```

加入规则：

```css
[class*="userMessageContainer_"][class*="stickyHeader_"]:has(
  ~ [data-testid="assistant-message"]
    [data-content-type="redacted_thinking"]
) {
  position: static !important;
}
```

实际压缩版本等价于：

```css
[class*="userMessageContainer_"][class*="stickyHeader_"]:has(~ [data-testid="assistant-message"] [data-content-type="redacted_thinking"]){position:static!important}
```

作用：

- 只匹配后续确实包含 `redacted_thinking` 的回合；
- 让超长用户提示词回到正常文档流；
- assistant 正文排列在用户提示词之后；
- 不再发生两个大型内容块重叠；
- 普通对话布局不受影响。

## 6. 完整修复链路

```text
API / OpenRouter 返回合法响应
        ↓
JSONL 完整保存 redacted_thinking、thinking 和 text
        ↓
Webview 识别 redacted_thinking
        ↓
UI 隐藏该块，不显示 Unsupported
        ↓
针对该回合取消超长提示词的 sticky 覆盖
        ↓
最终正文正常显示
```

这个方案同时解决：

1. 未知内容类型造成的 UI 噪音；
2. 超长 sticky 用户提示词覆盖最终正文的问题。

它不是简单地给错误文字加 CSS 隐藏，也没有修改会话协议数据。

## 7. 端到端验收

正式补丁写入后，使用全新隔离 VS Code 进程重新加载扩展，并执行：

```text
/model haiku
```

确认实际映射为：

```text
openai/gpt-5.6-luna[1M]
```

随后发送完整的 `/prompt-engineer` 超长测试提示词。

最终结果：

```text
会话状态：running → idle
实际模型：openai/gpt-5.6-luna
JSONL 内容：redacted_thinking → thinking → text
最终 text：stop_reason=end_turn
正文开头：优化后的 Prompt
Unsupported 错误数量：0
redacted_thinking DOM 标记：1
用户提示与正文重叠：false
用户提示容器 position：static
assistant 正文处于可见区域：true
自动验收：pass=true
```

同时验证：

- 实时生成完成后正文仍然显示；
- 重启后历史回放正文仍然显示；
- 原始 JSONL 中的思考块和正文没有被修改；
- OpenRouter、API Key、模型映射和 Subagent 配置均未变化。

## 8. 对模型性能的影响

补丁只修改 Webview 渲染和 CSS 布局，不影响：

- 模型推理质量和生成速度；
- Token 使用量和费用；
- 上下文窗口和思考预算；
- OpenRouter 路由；
- Tool Calling、MCP 和 Subagent；
- JSONL 会话数据。

唯一可见变化是：含 `redacted_thinking` 的故障回合中，超长用户提示词不再以 sticky 方式覆盖后续正文。

CSS `:has()` 只有极轻微的样式匹配开销，相比网络请求和模型推理耗时可以忽略。

## 9. 修复边界

本补丁修复的是本机实际复现的：

```text
错误文字出现
+
最终正文被超长提示词覆盖
```

它是 VS Code Webview 层的本地热修复，不能宣称修复 Claude Code 闭源核心中的所有潜在问题，例如：

- 自动 compaction 问题；
- Tool Calling 历史协议问题；
- 未来版本中的 thinking block 格式变化；
- OpenRouter 或模型供应商的其他兼容性问题。

## 10. 维护注意事项

### 扩展升级

Claude Code 扩展升级后，本地 `index.js` 和 `index.css` 通常会被新版本覆盖。

升级后应检查：

1. 官方版本是否已经原生支持 `redacted_thinking`；
2. 是否仍存在超长 sticky 用户提示覆盖正文的问题；
3. 补丁标记和 CSS 选择器是否仍适配新版本；
4. 重新执行真实 Luna 测试后再判断是否需要重新打补丁。

不要把旧版本的压缩代码片段盲目覆盖到新版本。

### 汉化扩展

如果使用 Claude Code 汉化扩展：

- 普通启动在已有备份存在时通常不会覆盖补丁；
- “重新加载汉化”“强制重新应用”或“还原原版”可能重新生成 Webview 文件并删除补丁；
- 执行这些操作后需要重新检查补丁状态。

### 生效方式

修改 Webview 文件后，需要执行：

```text
开发人员: 重新加载窗口
```

或者彻底退出并重新打开 VS Code。

## 11. 最重要的排障经验

> “数据存在”不等于“用户能在屏幕上看到”。

仅检查 JSONL 可以证明模型成功返回正文，但不能证明 Webview 正确展示了正文。

正确验证顺序是：

```text
API 是否返回
→ JSONL 是否完整
→ 消息映射是否保留
→ DOM 节点是否存在
→ 计算布局是否重叠
→ 屏幕截图是否真正显示独立正文
```

最终验收必须以用户实际可见的 assistant 正文为准，不能只以日志、JSONL 或 DOM 节点存在作为完成标准。
