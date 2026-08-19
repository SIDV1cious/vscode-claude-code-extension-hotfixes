# Claude Code VS Code「Fork conversation」本地补丁说明

## 1. 文档目的

本文记录 Windows 本机 Claude Code VS Code 扩展 `2.1.235` 的「Fork conversation from here 点击后没有反应」本地补丁，说明：

- 故障的实际表现和触发条件；
- 为什么分支文件已经生成，界面却没有切换；
- 补丁修改了什么；
- 如何验证、回滚及应对扩展升级；
- 补丁为何不会改变模型、路由和推理性能。

适用扩展目录：

```text
$env:USERPROFILE\.vscode\extensions\anthropic.claude-code-2.1.235-win32-x64
```

实际修改文件：

```text
$env:USERPROFILE\.vscode\extensions\anthropic.claude-code-2.1.235-win32-x64\extension.js
```

> 这是版本专用补丁。扩展升级后必须重新检查代码结构和锚点，不能把 `2.1.235` 的补丁盲目应用到其他版本。

---

## 2. 原问题

在部分图片较多、首条用户消息特别大的 Claude Code 会话中，点击：

```text
Fork conversation from here
```

界面看起来没有任何反应。

实际取证显示，故障并不是 Fork 完全没有执行：

```text
用户点击 Fork
    ↓
扩展创建新的分支 JSONL 文件
    ↓
Webview 立即重新请求会话列表
    ↓
新分支没有进入列表
    ↓
Webview 无法激活新分支
    ↓
用户看到“点击后没反应”
```

因此原始状态是：

```text
Fork 数据创建：✅
分支内容保存：✅
分支进入会话列表：❌
界面自动切换到分支：❌
```

重复点击还会生成多个几乎相同、但仍不可见的分支文件。

---

## 3. 根因

### 3.1 会话列表使用有限的头尾扫描

Claude Code VS Code 扩展为了避免每次列出会话时完整读取大型 JSONL，会只读取文件开头和结尾的有限字节。

普通文本会话通常能在扫描范围内找到以下索引信息之一：

- `summary`；
- `aiTitle`；
- `customTitle`；
- `last-prompt`。

### 3.2 图片会让首条 JSONL 记录变得很大

图片附件可能以内嵌数据形式进入首条用户记录，使单行 JSON 达到数 MB。扫描器读取文件开头的一小段时，得到的是一条被截断的 JSON：

```text
文件头：超大的用户记录，只读取到中间位置，无法解析
文件尾：工具、消息等记录，但没有可用于索引的标题元数据
```

如果 Fork 输出同时没有 `summary`、`aiTitle`、`customTitle` 或 `last-prompt`，扫描器便无法为它建立会话列表条目。

### 3.3 前端只激活已经进入列表的分支

Fork 完成后，Webview 的行为是：

1. 请求创建分支；
2. 重新获取会话列表；
3. 在列表中寻找新 `sessionId`；
4. 找到后加载新会话。

因为步骤 2 的列表没有新分支，步骤 3 失败，所以界面保持不动。

这不是模型、OpenRouter、网络或登录问题，也不需要发送模型请求即可复现。

---

## 4. 修复目标

补丁必须满足：

1. 保留 Fork 原有的消息复制逻辑；
2. 不修改图片、文本、工具调用和 thinking block；
3. 不改原始会话；
4. 新分支缺少标题/摘要时，为其追加可扫描的尾部元数据；
5. 已经带有摘要的正常分支不重复写入；
6. 新分支能进入会话列表；
7. Webview 能继续执行自动加载；
8. 不发模型请求；
9. 不修改 CC Switch、OpenRouter、API Key 或模型映射；
10. 能精确回滚到扩展原版。

---

## 5. 补丁实现

### 5.1 修复位置

补丁位于扩展后台的 Fork 写入流程，而不是 Webview 的按钮或 CSS。

原流程等价于：

```text
读取源会话
→ 截取到目标消息
→ 写入新分支 JSONL
→ 返回新 sessionId
```

修复后的流程等价于：

```text
读取源会话
→ 截取到目标消息
→ 写入新分支 JSONL
→ 如果新分支没有 summary
   → 从分支记录提取最后一条用户提示
   → 在文件尾部追加 last-prompt 索引记录
→ 返回新 sessionId
```

### 5.2 追加的索引记录

补丁逻辑可以用下面的可读伪代码表示：

```javascript
if (!summary) {
  const lastPrompt = extractLastPrompt(forkedRecords);

  if (lastPrompt && leafUuid) {
    await appendJsonLine(forkPath, {
      type: "last-prompt",
      sessionId: newSessionId,
      lastPrompt,
      leafUuid,
    });
  }
}
```

该记录被追加到文件尾部，因此即使文件开头是一条数 MB 的图片消息，有限尾部扫描仍能完整读取并解析它。

### 5.3 为什么只在没有 summary 时追加

已经带有摘要的分支本来就能被会话扫描器识别。补丁仅处理缺少摘要的分支，避免：

- 改变正常分支行为；
- 重复写入索引元数据；
- 对现有标题生成流程产生额外影响。

### 5.4 数据边界

补丁只新增一条索引元数据，不修改或删除：

- 原始用户提示；
- 图片附件；
- assistant 回复；
- thinking / `redacted_thinking`；
- tool use / tool result；
- 文件备份或 rewind 数据。

---

## 6. 验证方法和结果

### 6.1 JavaScript 语法检查

```powershell
node --check "$env:USERPROFILE\.vscode\extensions\anthropic.claude-code-2.1.235-win32-x64\extension.js"
```

结果：

```text
exit code 0
```

### 6.2 Red / Green 回归验证

测试器只读取 JSONL 末尾有限字节，并检查是否存在有效的 `last-prompt` 记录。

补丁前产生的故障分支：

```text
FAIL: fork transcript is missing tail index metadata
exit code 1
```

补丁后实际产生的新分支：

```text
PASS: fork transcript contains valid tail index metadata
exit code 0
```

有效性检查还包括：

- `type === "last-prompt"`；
- `sessionId` 与分支文件名一致；
- `lastPrompt` 非空；
- `leafUuid` 非空。

### 6.3 真实界面链路

在真实 VS Code Claude Code 面板中点击一次 Fork 后，扩展日志按顺序出现：

```text
fork_conversation
→ list_sessions_request
→ get_session_request（新 sessionId）
```

这证明：

1. 分支创建成功；
2. 新分支已经进入会话列表；
3. Webview 随后请求加载新分支。

测试时间窗内模型 API 请求数为 `0`，所以该验证不会产生模型费用。

### 6.4 精确性与可逆性

验证时补丁具有以下属性：

```text
补丁标记出现次数：1
extension.js 语法：合法
反向移除补丁后的 SHA-256：与原版备份完全一致
```

验证使用的 `2.1.235` 哈希：

```text
原版备份：EF6EDD5FFE64CF5D6313685C90BC2694B150C561B0AEE8EE27A71E3140423CD8
补丁版本：1BA8E3A073B568C6184302DECAA2DFF2731234EBEF37D2D1B37D89C04C456727
```

这些哈希只适用于本文验证过的 Windows x64 扩展包。其他平台或重新发布的同版本包可能不同。

---

## 7. 备份与回滚

补丁前创建的备份：

```text
extension.js.fork-hotfix.bak
```

回滚前必须完全退出相关 VS Code 窗口，并先核对目标扩展版本。回滚逻辑为：

```powershell
$extensionDir = "$env:USERPROFILE\.vscode\extensions\anthropic.claude-code-2.1.235-win32-x64"

Copy-Item -LiteralPath "$extensionDir\extension.js.fork-hotfix.bak" `
  -Destination "$extensionDir\extension.js"
```

回滚后运行：

```powershell
node --check "$extensionDir\extension.js"
```

然后重新加载 VS Code 窗口。

> 不要在未核对版本和哈希的情况下，把旧备份覆盖到新版本扩展目录。

---

## 8. 重新加载与扩展升级

点击 VS Code 的「重新加载窗口」不会删除补丁。它只会重启扩展宿主，并重新读取磁盘上的已修改文件。

会覆盖补丁的操作主要是：

- Claude Code 扩展自动升级；
- 手动升级或切换版本；
- 重新安装扩展；
- 扩展管理器重新写入安装目录。

因此建议对该扩展关闭自动更新。扩展升级后应按以下顺序处理：

1. 先检查官方版本是否已经修复该问题；
2. 检查新版本是否仍会生成不可索引的 Fork；
3. 如果问题仍在，重新定位新版本代码和唯一锚点；
4. 为新版本重新执行 Red / Green 测试；
5. 不要直接复制旧版 `extension.js` 覆盖新版。

---

## 9. 对模型和配置的影响

该补丁只影响本地扩展创建 Fork 后写入会话索引元数据的步骤。

它不会改变：

- 模型请求内容；
- 模型 ID；
- 上下文窗口；
- thinking 强度；
- 工具调用能力；
- OpenRouter 路由；
- CC Switch 供应商配置；
- API Key / Token；
- Haiku、Sonnet、Opus、Fable 或 Subagent 映射。

它也不会增加模型调用或 token 消耗。新增成本仅为本地追加一条很小的 JSONL 元数据记录。

---

## 10. 修复边界

本补丁修复的是：

```text
分支文件已经创建
但由于缺少可扫描索引
没有进入 VS Code 会话列表
导致界面看起来没有反应
```

它不试图修复以下其他问题：

- 源会话文件本身损坏；
- `hiddenSessionIds` 造成的隐藏会话；
- 会话 URL 或缓存残留；
- OpenRouter 网络或认证错误；
- 模型生成失败；
- rewind code 的项目文件恢复逻辑。

如果点击 Fork 后连新 JSONL 文件都没有产生，就属于另一条故障路径，需要重新检查日志，而不是继续套用本补丁。

---

## 11. 最终结论

本机验证结果为：

```text
Fork 数据创建：✅
分支内容保留：✅
尾部索引元数据：✅
分支进入会话列表：✅
Webview 请求加载分支：✅
模型 API 调用：0
OpenRouter / 模型配置修改：0
```

修复的关键不是让按钮“看起来有反馈”，而是让 Fork 输出的新会话具备会话扫描器能够稳定读取的尾部索引，从而完成真正的：

```text
创建分支
→ 出现在列表
→ 自动加载
```
