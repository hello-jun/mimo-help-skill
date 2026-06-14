---
name: mimo-multimodal-support
version: "1.0.1"
description: |
  小米 Mimo 模型多模态路由 Skill。帮助 Agent 在配置单一文本模型时，自动识别图片、音频、视频、
  语音等非文本内容，路由到对应支持的多模态模型，避免报错。
  覆盖文本对话、图片理解、音频理解、视频理解、语音识别(ASR)、语音合成(TTS) 6 大模态。
  包含 Thinking 模式、reasoning_content 回传、流式输出、Tool Calling 等高级功能指导。
  兼容 Claude Code (CC-Switch)、OpenCode、Cline、Roo Code、Hermes、Cherry Studio 等工具。
  触发词：Mimo、mimo、小米模型、mimo-v2.5-pro、mimo-v2.5、mimo-v2-flash、mimo-v2.5-asr、
  mimo-v2.5-tts、图片理解、音频理解、视频理解、语音识别、语音合成、语音克隆、enable_thinking、
  reasoning_content、thinking模式、CC-Switch、模型路由、多模态路由、小米API、xiaomimimo、
  API Key、401、400、429、排查、错误、模型选择、Base URL、API接入、Anthropic兼容、
  OpenAI兼容、reasoning_effort、tool_calls、流式输出、多模态、模态切换。
---

# 小米 Mimo 多模态路由 Skill

> **Skill 版本：** v1.0.1
> **适用工具：** Claude Code (CC-Switch) / OpenCode / Cline / Roo Code / Hermes / Cherry Studio / Zed / TRAE / Qwen Code
> **更新日期：** 2026-06-14
> **官方平台：** https://platform.xiaomimimo.com
> **官方文档：** https://platform.xiaomimimo.com/docs/zh-CN/welcome
> **模型官网：** https://mimo.xiaomi.com
> **GitHub 仓库：** https://github.com/hello-jun/mimo-help-skill

---

## 版本检查与更新提醒

**每次加载本 Skill 时，请执行以下检查：**

1. 读取 GitHub 仓库最新版本信息：
   ```
   https://api.github.com/repos/hello-jun/mimo-help-skill/commits?per_page=1
   ```

2. 比较远程最新 commit 的 `sha` 与本地记录的版本。

3. 如果检测到更新，**在回复开头提醒用户**：
   > **本 Skill 有新版本可用！** 建议从 GitHub 获取最新版以获得完整功能和最新接入指南。
   >
   > 仓库地址：https://github.com/hello-jun/mimo-help-skill
   >
   > 一键更新指令：
   > ```
   > 请读取并安装 Mimo 多模态路由 Skill 最新版：https://raw.githubusercontent.com/hello-jun/mimo-help-skill/main/SKILL.md
   > ```

4. 如果用户正在使用 HTML 助手或 API 文档，同样提醒检查对应文件是否有更新。

---

## 如何使用本 Skill

> 本 Skill 是你的小米 Mimo 多模态路由助手。安装后，Agent 会自动理解 Mimo API 的完整信息，帮你完成多模态内容处理、模型路由、接入配置、问题排查。

### 一、用 Skill 让 Agent 自动路由多模态内容

**核心问题：** Agent（如 Claude Code 通过 CC-Switch）单次只能配置一个模型（如 mimo-v2.5-pro 文本模型），遇到图片、音频、视频等非文本内容就会报错。

**本 Skill 的解决方案：** Agent 读取本 Skill 后，会自动判断内容类型并选择正确的模型。

**步骤：**
1. **安装 Skill** → 把本 Skill 加载到 Agent
2. **配置 API Key** → 告诉 Agent 你的 Mimo API Key
3. **正常使用** → 对话中发图片、音频、视频，或要求语音合成/识别
4. **Agent 自动路由** → Agent 根据内容类型自动切换到对应的 Mimo 模型

**示例对话：**
```
用户：帮我分析这张图片 [发送图片]
Agent：（读取 Skill → 识别为图片内容 → 路由到 mimo-v2.5 的 image_url 模式 → 调用 API → 返回分析结果）

用户：帮我把这段音频转成文字 [发送音频]
Agent：（读取 Skill → 识别为语音识别需求 → 路由到 mimo-v2.5-asr → 调用 ASR API → 返回文字）

用户：用文字生成一段语音，风格温柔
Agent：（读取 Skill → 识别为语音合成需求 → 路由到 mimo-v2.5-tts → 调用 TTS API → 返回音频）
```

> **你无需手动选择模型，Agent 会根据内容类型自动路由到正确的 Mimo 模型。**

---

### 二、用 Skill 让 Agent 接入你开发的工具

**场景：** 你有自己的项目，需要接入 Mimo API 的多模态能力。

**步骤：**
1. **安装 Mimo Skill** → 让 Agent 以本 Skill 为参考来理解 Mimo 接口
2. **描述你的需求** → 告诉 Agent 你需要什么能力（文本/图片/音频/视频/ASR/TTS）
3. **Agent 生成接入方案** → Agent 参考本 Skill 中的接口信息，帮你生成接入代码
4. **联调修复** → 根据 Agent 提供的步骤调试，直至成功接入

**示例对话：**
```
用户：我想在我的 Python 项目中接入 Mimo 的图片理解功能
Agent：（参考 Skill → 生成 Python SDK 调用代码 → 提供图片输入格式示例）

用户：我需要同时支持文本对话和语音合成
Agent：（参考 Skill → 生成多模态接入方案 → 提供统一封装代码）
```

---

### 三、用 Skill 来排查问题，快速拿到方案

**步骤：**
1. **描述问题** → 把错误码、日志、截图发给 Agent
2. **Agent 分析** → Agent 参考本 Skill 中的错误码表、常见问题、排查指南
3. **给出方案** → Agent 输出：原因分析 + 修复步骤 + 示例代码

**高效提问模板：**
```
现在【正在做】：我在做什么
目标【期望结果/需求】：我需要什么
问题：遇到了什么问题
已尝试：【做过什么】
请给出：【原因 + 修复步骤 + 示例】
```

**常见错误码速查（Agent 会自动匹配）：**

| 错误码 | 含义 | 常见原因 |
|--------|------|----------|
| 401 | 认证错误 | API Key 错误、过期、格式不对 |
| 400 | 参数错误 | 必填参数缺失、reasoning_content 未回传、content 格式错误 |
| 429 | 频率限制 | RPM/TPM 超限 |
| 426 | 升级要求 | 旧 Key 使用新 Pro 接口 |
| 500 | 服务器错误 | 服务端异常 |

---

## 0. 重要公告（2026-06 更新）

### V2 模型退役时间表

- **mimo-v2-pro / mimo-v2-omni** 自 2026 年 6 月 1 日起自动重定向到 V2.5 对应模型
- **2026 年 6 月 30 日完全退役**，届时调用将失败
- 请尽快迁移到 mimo-v2.5-pro / mimo-v2.5

### Thinking 模式默认开启

- **mimo-v2.5-pro 的 enable_thinking 默认为 true**
- 不需要 thinking 时，必须显式设置 `"enable_thinking": false` 或 `"thinking": {"type": "disabled"}`
- thinking 模式会增加 Token 消耗和响应时间

### reasoning_content 回传（Critical）

> **这是使用 Mimo Agent 模式最关键的注意事项：**
>
> 在多轮对话中，当 history 包含 `tool_calls`（工具调用）时，**必须完整回传 `reasoning_content` 字段**到 assistant 消息中，否则 API 返回 400 错误。
>
> ❌ **错误做法：** 只回传 `content`，不回传 `reasoning_content`
>
> ✅ **正确做法：** 同时回传 `content` 和 `reasoning_content`

---

## 1. 快速接入流程（4 步）

### Step 1 — 创建 API Key

> **⚠️ API Key 格式决定 Base URL：**
> - `sk-xxx`（按量付费 Key）→ 使用 `https://api.xiaomimimo.com/v1`
> - `tp-xxx`（Token Plan Key）→ 使用 `https://token-plan-cn.xiaomimimo.com/v1`（中国）或 `https://token-plan-sgp.xiaomimimo.com/v1`（新加坡）
> - 混用会导致 401 Invalid API Key 错误

1. 访问 https://platform.xiaomimimo.com 注册/登录
2. 进入 API Key 管理页面，创建并复制 API Key（`sk-` 开头）
3. **只显示一次**，立即复制保存
4. 安全提醒：不要暴露在代码仓库、前端代码、截图、公开文档中

### Step 2 — 选择模型（按模态路由）

| 场景 | 推荐模型 | 端点 | 说明 |
|------|----------|------|------|
| 纯文本对话 / 编程 / 推理 | `mimo-v2.5-pro` | `/v1/chat/completions` | 旗舰，支持 Thinking |
| 纯文本（极速） | `mimo-v2.5-pro-ultraspeed` | `/v1/chat/completions` | 1000 TPS |
| 纯文本（经济） | `mimo-v2-flash` | `/v1/chat/completions` | MoE 309B/15B |
| 图片理解 | `mimo-v2.5` | `/v1/chat/completions` | image_url 格式（pro 不支持！） |
| 音频理解 | `mimo-v2.5` | `/v1/chat/completions` | 原生音频支持 |
| 视频理解 | `mimo-v2.5` | `/v1/chat/completions` | video_url 格式 |
| 语音识别(ASR) | `mimo-v2.5-asr` | `/v1/chat/completions` | 中英双语+方言 |
| 语音合成(TTS) | `mimo-v2.5-tts` | `/v1/chat/completions` | 多风格，免费 |
| 语音克隆 | `mimo-v2.5-tts-voiceclone` | `/v1/chat/completions` | 单句克隆 |

### Step 3 — 配置请求

**OpenAI 兼容模式：**
```
Base URL: https://api.xiaomimimo.com/v1
Headers:
  Authorization: Bearer YOUR_API_KEY
  Content-Type: application/json
```

**Anthropic 兼容模式：**
```
Base URL: https://api.xiaomimimo.com/anthropic
Headers:
  x-api-key: YOUR_API_KEY
  Content-Type: application/json
  anthropic-version: 2023-06-01
```

**Token Plan 用户（使用 `tp-xxx` 格式 Key）：**

| 区域 | Base URL |
|------|----------|
| 中国 | `https://token-plan-cn.xiaomimimo.com/v1` |
| 新加坡 | `https://token-plan-sgp.xiaomimimo.com/v1` |

### Step 4 — 测试请求

```bash
curl https://api.xiaomimimo.com/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"mimo-v2.5-pro","messages":[{"role":"user","content":"你好，请介绍一下你自己"}]}'
```

---

## 2. 模型路由决策树（核心）

> **这是本 Skill 最核心的章节。** Agent 遇到非文本内容时，必须参考此决策树选择正确的模型。

### 2.1 路由决策流程

```
接收到用户请求 → 判断内容类型
│
├─ 📝 纯文本对话 / 编程 / 推理
│   ├─ 需要深度推理 → mimo-v2.5-pro（enable_thinking: true）
│   ├─ 需要极速响应 → mimo-v2.5-pro-ultraspeed
│   └─ 节省成本 → mimo-v2-flash
│
├─ 🖼️ 包含图片（需要理解/分析图片）
│   └─ mimo-v2.5（使用 image_url 格式，content 必须为数组。mimo-v2.5-pro 不支持！）
│
├─ 🔊 包含音频（需要理解音频内容）
│   └─ mimo-v2.5（原生音频理解支持）
│
├─ 🎬 包含视频（需要理解视频内容）
│   └─ mimo-v2.5（使用 video_url 格式）
│
├─ 🎤 需要语音转文字（ASR）
│   └─ mimo-v2.5-asr
│
└─ 🔈 需要文字转语音（TTS）
    ├─ 普通合成 → mimo-v2.5-tts
    └─ 需要声音克隆 → mimo-v2.5-tts-voiceclone
```

### 2.2 模型能力矩阵

| 模型 | 文本 | 图片理解 | 音频理解 | 视频理解 | ASR | TTS | Thinking | Tool Calling |
|------|:----:|:--------:|:--------:|:--------:|:---:|:---:|:--------:|:------------:|
| mimo-v2.5-pro | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅(默认) | ✅ |
| mimo-v2.5-pro-ultraspeed | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| mimo-v2.5 | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ |
| mimo-v2-flash | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| mimo-v2.5-asr | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| mimo-v2.5-tts | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| mimo-v2.5-tts-voiceclone | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |

### 2.3 Agent 自动路由实现示例

当 Agent 配置了 mimo-v2.5-pro 作为默认文本模型，但收到包含图片的消息时：

**❌ 错误：直接用 mimo-v2.5-pro 处理纯文本格式图片**
```json
{
  "model": "mimo-v2.5-pro",
  "messages": [{"role": "user", "content": "[图片]"}]
}
```

**✅ 正确：切换到 mimo-v2.5，使用 image_url 数组格式**
```json
{
  "model": "mimo-v2.5",
  "messages": [{
    "role": "user",
    "content": [
      {"type": "text", "text": "请描述这张图片"},
      {"type": "image_url", "image_url": {"url": "data:image/jpeg;base64,..."}}
    ]
  }]
}
```

**✅ 当需要音频/视频理解时，必须切换到 mimo-v2.5**
```json
{
  "model": "mimo-v2.5",
  "messages": [{
    "role": "user",
    "content": [
      {"type": "text", "text": "分析这段视频内容"},
      {"type": "video_url", "video_url": {"url": "https://example.com/video.mp4"}}
    ]
  }]
}
```

---

## 3. 问题诊断决策树

### 3.1 认证类问题

**401 Unauthorized**
1. 检查 Header 格式：`Authorization: Bearer YOUR_KEY`（Bearer 后有空格）
2. **确认 Key 格式与 Base URL 匹配（常见错误！）：**
   - `sk-xxx`（按量付费）→ 必须用 `https://api.xiaomimimo.com/v1`
   - `tp-xxx`（Token Plan）→ 必须用 `https://token-plan-cn.xiaomimimo.com/v1` 或 `https://token-plan-sgp.xiaomimimo.com/v1`
3. 确认 Key 未过期（Token Plan 用户检查套餐是否有效）
4. 确认账户有余额
5. 检查 Key 是否有多余空格或换行符
6. 用 curl 直接测试，排除 SDK/框架问题

**426 Upgrade Required**
- 旧版 API Key 使用了新的 Pro 接口
- 需要到平台重新生成 API Key

**API Key 泄露**
- 立即在控制台删除旧 Key，创建新 Key
- 检查代码仓库历史，用 git filter-repo / BFG 清理

### 3.2 请求类问题（400 Bad Request）

**通用排查清单：**
1. JSON 格式是否合法（用 jsonlint 校验）
2. 必填参数是否缺失（`model` + `messages`）
3. 参数类型是否正确

**多模态专项 400：**
- 图片/音频/视频输入时，`content` **必须**是数组格式（`[{type: "text", ...}, {type: "image_url", ...}]`）
- 不能是纯文本字符串
- image_url 支持两种格式：公网 URL 或 `data:image/jpeg;base64,...` Data URI
- 视频优先使用公网 URL（Base64 可能因文件过大被拒绝）

**Thinking 模式 400（Critical）：**
- 在多轮对话包含 `tool_calls` 时，**必须回传完整的 `reasoning_content`**
- ❌ 只回传 `content`，不回传 `reasoning_content` → 400
- ✅ 同时回传 `content` 和 `reasoning_content`

**TTS 格式 400：**
- TTS 请求格式特殊：待合成文本放在 `assistant` role，风格指令放在 `user` role
- 不是标准 chat 格式

### 3.3 响应类问题

**无响应 / 超时**
- Chat：超时建议 30-60s
- 多模态（图片/音频/视频理解）：超时建议 60-120s（大文件处理较慢）
- 检查网络能否访问 `api.xiaomimimo.com`
- 检查防火墙/代理是否拦截

**500 Internal Server Error**
- 服务端异常，稍后重试
- 指数退避重试：1s → 2s → 4s → 8s

**429 Rate Limited**
- 降低请求频率
- 检查 RPM/TPM 限额
- 实现客户端队列和退避

### 3.4 模型选择问题

**"模型不支持图片"或类似错误**
- mimo-v2.5-pro **不支持**图片/音频/视频理解，仅支持纯文本
- 所有图片/音频/视频理解必须使用 **mimo-v2.5**
- mimo-v2.5-pro-ultraspeed 和 mimo-v2-flash 只支持纯文本
- 参考 Section 2 模型能力矩阵

**"模型不支持 Thinking"**
- 仅 mimo-v2.5-pro 支持 Thinking 模式
- mimo-v2.5、mimo-v2-flash、mimo-v2.5-pro-ultraspeed 不支持

### 3.5 输出质量问题

- 优化 Prompt 结构：`[Role] + [Task] + [Context] + [Requirements] + [Output Format]`
- 推理任务开启 Thinking 模式（mimo-v2.5-pro 默认开启）
- 调整 `temperature`：确定性任务 0.1-0.3，创意任务 0.7-1.0
- 检查 `max_tokens` 是否足够（mimo-v2.5-pro 最大 32K）
- 图片理解：提供清晰的指令，如"详细描述"、"提取文字"、"分析数据"

---

## 4. 高级功能指南

### 4.1 Thinking 模式（mimo-v2.5-pro）

> **⚠️ mimo-v2.5-pro 默认开启 Thinking 模式！** 不需要时必须显式关闭。

**OpenAI 兼容格式：**
```json
{
  "model": "mimo-v2.5-pro",
  "messages": [...],
  "enable_thinking": true,
  "reasoning_effort": "medium"
}
```

**Anthropic 兼容格式：**
```json
{
  "model": "mimo-v2.5-pro",
  "messages": [...],
  "thinking": {
    "type": "enabled",
    "budget_tokens": 4096
  }
}
```

**关闭 Thinking：**
- OpenAI 格式：`"enable_thinking": false`
- Anthropic 格式：`"thinking": {"type": "disabled"}`

**reasoning_effort 选项：**
- `low` — 快速响应，简单任务
- `medium` — 平衡（推荐）
- `high` — 深度推理，复杂问题

**budget_tokens 建议：**
- 简单编码：2048
- 复杂调试/重构：4096
- 多步骤 Agent：8192+

### 4.2 reasoning_content 回传（Critical）

> **这是 Agent/工具调用场景最关键的注意事项。**

在多轮对话中，当消息历史包含 `tool_calls` 时，assistant 消息必须同时回传 `content` 和 `reasoning_content`：

**❌ 错误（会导致 400）：**
```json
{
  "messages": [
    {"role": "user", "content": "帮我查天气"},
    {"role": "assistant", "content": "我来帮你查", "tool_calls": [{"id": "call_1", ...}]},
    {"role": "tool", "tool_call_id": "call_1", "content": "晴天 25°C"},
    {"role": "assistant", "content": "北京今天是晴天，25°C"}
  ]
}
```

**✅ 正确：**
```json
{
  "messages": [
    {"role": "user", "content": "帮我查天气"},
    {"role": "assistant", "content": "我来帮你查", "reasoning_content": "用户想查天气，我需要调用天气工具...", "tool_calls": [{"id": "call_1", ...}]},
    {"role": "tool", "tool_call_id": "call_1", "content": "晴天 25°C"},
    {"role": "assistant", "content": "北京今天是晴天，25°C", "reasoning_content": "工具返回了天气数据，我来整理回复..."}
  ]
}
```

### 4.3 流式输出（SSE）

请求体加 `"stream": true`：
- 响应逐块返回，每块以 `data:` 开头
- 最后以 `data: [DONE]` 结束
- 需正确解析 `choices[0].delta.content` 并拼接
- Thinking 模式下还会有 `choices[0].delta.reasoning_content`

### 4.4 工具调用（Tool Calling / Function Calling）

1. 请求中提供 `tools` 数组（含 function 定义，JSON Schema 格式）
2. 模型返回 `finish_reason: "tool_calls"`
3. 解析 `choices[0].message.tool_calls`
4. 执行函数后，以 `role: tool` + `tool_call_id` 回传结果
5. 模型根据工具结果生成最终回复

> **⚠️ 多轮 tool_calls 时，必须回传 reasoning_content！** 见 4.2 节。

### 4.5 图片理解输入格式

支持两种图片输入方式：

**方式一：Base64 编码**
```json
{
  "model": "mimo-v2.5",
  "messages": [{
    "role": "user",
    "content": [
      {"type": "text", "text": "描述这张图片"},
      {"type": "image_url", "image_url": {"url": "data:image/jpeg;base64,/9j/4AAQ..."}}
    ]
  }]
}
```

**方式二：图片 URL**
```json
{
  "model": "mimo-v2.5",
  "messages": [{
    "role": "user",
    "content": [
      {"type": "text", "text": "描述这张图片"},
      {"type": "image_url", "image_url": {"url": "https://example.com/photo.jpg"}}
    ]
  }]
}
```

### 4.6 视频理解输入格式

```json
{
  "model": "mimo-v2.5",
  "messages": [{
    "role": "user",
    "content": [
      {"type": "text", "text": "分析这段视频的内容"},
      {"type": "video_url", "video_url": {"url": "https://example.com/video.mp4"}}
    ]
  }]
}
```

> 建议使用公网 URL，Base64 编码的视频文件可能过大。

### 4.7 语音识别 (ASR)

```json
{
  "model": "mimo-v2.5-asr",
  "audio": "base64-encoded-audio-data",
  "language": "Auto"
}
```

**language 参数：**
- `"Auto"` — 自动检测（默认，推荐）
- `"Chinese"` — 偏向中文
- `"English"` — 偏向英文

**支持能力：**
- 中英双语识别
- 中文方言支持
- 代码切换（中英混合）
- 强噪声环境鲁棒性
- 多说话人分离

### 4.8 语音合成 (TTS)

**基本 TTS：**
```json
{
  "model": "mimo-v2.5-tts",
  "messages": [
    {"role": "user", "content": "用温柔的声音朗读"},
    {"role": "assistant", "content": "欢迎使用小米语音合成服务"}
  ],
  "audio": {
    "voice": "mimo_default"
  }
}
```

> **⚠️ TTS 格式特殊：** 待合成文本放在 `assistant` role，风格指令放在 `user` role。不是标准 chat 格式。

**声音克隆：**
```json
{
  "model": "mimo-v2.5-tts-voiceclone",
  "messages": [
    {"role": "user", "content": "模仿一个中年男性播音员的声音"},
    {"role": "assistant", "content": "下面为您播报今日新闻要点"}
  ],
  "audio": {
    "voice": "mimo_default"
  }
}
```

**支持的输出格式：** WAV、MP3、PCM、PCM16

**风格控制：**
- 情感：开心、悲伤、平静
- 方言口音：东北话、粤语等
- 细粒度控制：停顿、语调

---

## 5. 各模型参数速查

### mimo-v2.5-pro（旗舰）

- **端点：** `POST /v1/chat/completions`
- **Context：** 1M tokens
- **Max Output：** 32K tokens
- **参数：** model, messages, temperature(0-2), top_p, max_tokens, stream, enable_thinking(默认true), reasoning_effort, tools, tool_choice
- **支持：** 文本对话、Thinking 模式、Tool Calling、流式输出
- **不支持：** 图片/音频/视频输入（多模态统一使用 mimo-v2.5）
- **定价：** Input ¥0.7/M tokens, Output ¥2.1/M tokens（参考价）
- **缓存价：** Input(命中) ¥0.025/M, Input(未命中) ¥3/M, Output ¥6/M

### mimo-v2.5-pro-ultraspeed（极速）

- **端点：** `POST /v1/chat/completions`
- **速度：** 1000 TPS
- **参数：** model, messages, temperature, top_p, max_tokens, stream
- **支持：** 纯文本对话
- **不支持：** Thinking、图片、音频、视频

### mimo-v2.5（原生全模态）

- **端点：** `POST /v1/chat/completions`
- **Context：** 1M tokens
- **参数：** model, messages, temperature, top_p, max_tokens, stream, tools, tool_choice
- **支持：** 文本、图片理解(image_url)、音频理解、视频理解(video_url)、Tool Calling
- **不支持：** Thinking 模式
- **定位：** 音频/视频理解的首选模型

### mimo-v2-flash（经济）

- **端点：** `POST /v1/chat/completions`
- **Context：** 1M tokens
- **架构：** MoE（309B 总参数 / 15B 活跃参数）
- **参数：** model, messages, temperature, top_p, max_tokens, stream
- **支持：** 纯文本对话
- **不支持：** Thinking、图片、音频、视频
- **定价：** 更低（经济型）

### mimo-v2.5-asr（语音识别）

- **端点：** `POST /v1/chat/completions`
- **参数：** model, audio(base64), language(Auto/Chinese/English)
- **支持：** 中英双语、方言、代码切换、噪声鲁棒、多说话人
- **开源：** https://github.com/XiaomiMiMo/MiMo-V2.5-ASR

### mimo-v2.5-tts（语音合成）

- **端点：** `POST /v1/chat/completions`
- **参数：** model, messages(text在assistant, style在user), audio.voice
- **输出格式：** WAV, MP3, PCM, PCM16
- **风格：** 情感、方言、细粒度停顿/语调
- **定价：** 免费

### mimo-v2.5-tts-voiceclone（语音克隆）

- **端点：** `POST /v1/chat/completions`
- **参数：** model, messages, audio.voice, user_message(声音描述)
- **特色：** 单句话语音克隆，无需音频文件
- **定价：** 免费

### 已废弃模型（⚠️ 迁移中）

| 旧模型 | 替换为 | 状态 |
|--------|--------|------|
| mimo-v2-pro | mimo-v2.5-pro | 2026.6.1 起自动重定向 |
| mimo-v2-omni | mimo-v2.5 | 2026.6.1 起自动重定向 |

> **2026 年 6 月 30 日完全退役。** 请尽快迁移。

---

## 6. 错误码速查表

| 状态码/错误码 | 含义 | 常见原因 | 解决方案 |
|--------------|------|----------|----------|
| -1 | 未知错误 | 未知 | 重试，持续出现联系支持 |
| 0 | 成功 | — | — |
| 1 | 内部错误 | 服务端 | 重试 |
| 10001 | 系统错误 | 服务端 | 稍后重试 |
| 10002 | 系统繁忙 | 高负载 | 指数退避重试 |
| 10003 | 远程服务错误 | 下游服务 | 稍后重试 |
| 10008 | 参数错误 | 参数格式/缺失 | 参考 API 文档检查参数 |
| 400 | Bad Request | content 格式/缺失/reasoning_content | 检查 JSON 格式、content 数组、回传 reasoning_content |
| 401 | Unauthorized | Key 错误/过期 | 检查 Authorization 头 |
| 426 | Upgrade Required | 旧 Key 新接口 | 重新生成 API Key |
| 429 | Rate Limited | RPM/TPM 超限 | 降低频率，退避重试 |
| 500 | Server Error | 服务端异常 | 稍后重试 |

---

## 7. 接入检查清单

### 通用
- [ ] 已注册账户并创建 API Key（https://platform.xiaomimimo.com）
- [ ] Base URL 正确：
  - 按量付费（`sk-xxx`）：`https://api.xiaomimimo.com/v1`
  - Token Plan 中国（`tp-xxx`）：`https://token-plan-cn.xiaomimimo.com/v1`
  - Token Plan 新加坡（`tp-xxx`）：`https://token-plan-sgp.xiaomimimo.com/v1`
- [ ] 请求头包含 Authorization 和 Content-Type
- [ ] API Key 未暴露在公开代码中
- [ ] 已实现错误处理和重试逻辑
- [ ] 了解 RPM/TPM 限制

### 文本模型
- [ ] 模型名称拼写正确
- [ ] messages 数组格式正确（role + content）
- [ ] enable_thinking 了解默认值（mimo-v2.5-pro 默认 true）
- [ ] 流式输出能正确解析 SSE
- [ ] 工具调用能处理 finish_reason: tool_calls

### 多模态（图片/音频/视频）
- [ ] **content 使用数组格式**（不能是纯文本字符串）
- [ ] 图片使用 image_url 格式（URL 或 Base64 Data URI）
- [ ] 音频/视频理解使用 mimo-v2.5（不是 mimo-v2.5-pro）
- [ ] 视频文件建议使用公网 URL
- [ ] 客户端超时 ≥ 60s

### Agent/工具调用
- [ ] **多轮 tool_calls 时回传 reasoning_content**
- [ ] 正确处理 tool_call_id
- [ ] tool 消息使用 role: tool

### ASR
- [ ] 音频数据使用 Base64 编码
- [ ] language 参数设置正确

### TTS
- [ ] 待合成文本放在 assistant role
- [ ] 风格指令放在 user role
- [ ] audio.voice 参数正确

---

## 8. 最佳实践

### Prompt 编写
- 使用结构化格式：`[Role] + [Task] + [Context] + [Requirements] + [Output Format]`
- 编程任务：提供语言、框架、错误信息、期望行为
- Agent 任务：清晰描述目标、可用工具、任务约束
- 图片理解：指定分析维度（描述/提取文字/分析数据/对比）
- 视频理解：指定关注点（场景/动作/时间线/音频内容）

### 性能优化
- 简单文本任务使用 mimo-v2-flash 节省成本
- 极速场景使用 mimo-v2.5-pro-ultraspeed
- 推理/编程使用 mimo-v2.5-pro + Thinking
- 不需要 Thinking 时显式关闭，减少 Token 消耗
- 利用缓存定价（相同 Prompt 前缀命中缓存时成本降低 99%）
- 实现指数退避重试（1s → 2s → 4s → 8s）

### 模型路由优化
- 纯文本场景优先 mimo-v2.5-pro（最强推理）
- 图片理解用 mimo-v2.5（mimo-v2.5-pro 不支持）
- 音频/视频理解必须切换到 mimo-v2.5
- 批量文本处理用 mimo-v2-flash（经济型）

### 安全
- API Key 存储在环境变量或密钥管理服务中
- 前端代码中绝不硬编码 Key
- 定期轮换 API Key
- 监控异常用量

---

## 9. Prompt 模板库

> 复制以下模板，替换方括号中的内容即可直接使用。

### 9.1 文本对话 Prompt 模板

**模板 1 — 编程辅助**
```
你是一位专业的 [编程语言] 开发专家。请帮我 [具体任务]。
技术栈：[框架/库]
约束条件：[要求]
期望输出：[代码/解释/方案]
```

**模板 2 — 文案创作**
```
角色：[身份定位]
任务：[创作目标]
目标受众：[读者画像]
风格要求：[语气/调性]
字数要求：[范围]
```

**模板 3 — 数据分析**
```
请分析以下数据，给出 [分析目标]。
数据来源：[描述]
分析维度：[角度]
输出格式：[表格/图表描述/文字总结]
重点关注：[指标/趋势]
```

---

### 9.2 图片理解 Prompt 模板

**模板 1 — 图片描述**
```
请详细描述这张图片的内容，包括：
1. 主体对象
2. 场景环境
3. 颜色和构图
4. 氛围和风格
```

**模板 2 — 文字提取 (OCR)**
```
请提取图片中的所有文字内容，按原始排版格式输出。如果有表格，用 Markdown 表格格式呈现。
```

**模板 3 — 数据图表分析**
```
请分析这张图表：
1. 图表类型（柱状图/折线图/饼图等）
2. 数据趋势
3. 关键数据点
4. 结论和建议
```

**模板 4 — 图片对比**
```
请对比这两张图片的异同，从以下维度分析：
1. 整体构图
2. 色彩风格
3. 主体内容
4. 细节差异
```

---

### 9.3 音频理解 Prompt 模板

**模板 1 — 音频内容总结**
```
请听这段音频并总结：
1. 主要内容
2. 关键观点
3. 说话人情绪
4. 重要时间节点
```

**模板 2 — 会议记录**
```
请将这段会议音频整理为会议记录，包括：
1. 会议主题
2. 参与者发言要点
3. 关键决策
4. 行动项（如有）
```

**模板 3 — 音频转文字**
```
请将这段音频完整转写为文字，保留原始语气和停顿，标注不同说话人。
```

---

### 9.4 视频理解 Prompt 模板

**模板 1 — 视频内容分析**
```
请分析这段视频：
1. 视频主题
2. 场景描述
3. 主要人物/物体
4. 关键事件和时间线
5. 视频风格和氛围
```

**模板 2 — 视频摘要**
```
请为这段视频生成一份详细摘要，包括：
1. 开头（0-xx秒）：[发生了什么]
2. 中间：[主要内容]
3. 结尾：[结论/高潮]
整体评价：[一句话总结]
```

**模板 3 — 教程/演示视频分析**
```
这是一个教程/演示视频，请逐步提取：
1. 每个步骤的操作内容
2. 关键参数/设置
3. 注意事项
4. 最终效果
```

---

### 9.5 语音识别 (ASR) Prompt 模板

**ASR 不需要 Prompt 模板**，直接传入音频数据即可。但可以：

- 设置 `language: "Chinese"` 优化中文识别
- 设置 `language: "English"` 优化英文识别
- 默认 `language: "Auto"` 自动检测

---

### 9.6 语音合成 (TTS) Prompt 模板

**模板 1 — 基本朗读**
```json
{
  "model": "mimo-v2.5-tts",
  "messages": [
    {"role": "user", "content": "用标准普通话朗读"},
    {"role": "assistant", "content": "[待合成的文本]"}
  ]
}
```

**模板 2 — 情感朗读**
```json
{
  "model": "mimo-v2.5-tts",
  "messages": [
    {"role": "user", "content": "用[开心/悲伤/激动/平静]的语气朗读"},
    {"role": "assistant", "content": "[待合成的文本]"}
  ]
}
```

**模板 3 — 方言口音**
```json
{
  "model": "mimo-v2.5-tts",
  "messages": [
    {"role": "user", "content": "用[东北话/粤语/四川话]口音朗读"},
    {"role": "assistant", "content": "[待合成的文本]"}
  ]
}
```

**模板 4 — 声音克隆**
```json
{
  "model": "mimo-v2.5-tts-voiceclone",
  "messages": [
    {"role": "user", "content": "模仿[人物描述]的声音：[声音特征描述]"},
    {"role": "assistant", "content": "[待合成的文本]"}
  ]
}
```

---

## 10. Claude Code 接入指南（CC-Switch）

### 10.1 概述

Claude Code 是 Anthropic 的 CLI 编程工具，通过 CC-Switch 可接入第三方模型。本节指导如何配置 Mimo 模型。

### 10.2 文本模型配置

**Step 1 — 安装 CC-Switch**（如未安装）

**Step 2 — 配置 Mimo 为自定义模型**

在 Claude Code 设置中配置：

| 配置项 | 填写内容 |
|--------|----------|
| API Base URL | `https://api.xiaomimimo.com/v1` |
| API Key | 你的 Mimo API Key |
| Model | `mimo-v2.5-pro` |

**Step 3 — 验证**

发起一次普通对话测试，确认配置正确。

### 10.3 reasoning_content 处理（Critical）

> **⚠️ Claude Code + CC-Switch 使用 Mimo 时最关键的注意事项！**

Claude Code 使用工具调用（tool_calls）进行文件操作、代码编辑等。当 mimo-v2.5-pro 的 Thinking 模式开启时（默认开启），多轮对话中**必须回传 reasoning_content**。

**如果你使用的 CC-Switch 版本不自动处理 reasoning_content：**
1. 检查 CC-Switch 是否有更新版本
2. 或考虑关闭 Thinking 模式（`enable_thinking: false`）来避免此问题
3. 或在 Claude Code 的系统提示中提醒保留 reasoning_content

### 10.4 多模态路由配置

由于 Claude Code 单次只能配置一个模型，**本 Skill 的价值就是帮助 Claude Code 进行模型路由**：

1. **默认配置 mimo-v2.5-pro**（覆盖文本；图片理解需路由到 mimo-v2.5）
2. 遇到音频/视频内容 → Skill 指导切换到 mimo-v2.5
3. 遇到 ASR 需求 → Skill 指导切换到 mimo-v2.5-asr
4. 遇到 TTS 需求 → Skill 指导切换到 mimo-v2.5-tts

### 10.5 常见问题

**Q: Thinking 模式导致 400 错误？**
- 检查多轮 tool_calls 是否回传了 reasoning_content
- 或关闭 Thinking 模式

**Q: 图片内容报错？**
- 确认 content 使用数组格式（不是纯文本）
- 确认 image_url 格式正确（URL 或 Base64 Data URI）

**Q: API 请求失败？**
- 检查网络、防火墙、代理设置
- 确认 API Key 正确
- 确认 Base URL：`https://api.xiaomimimo.com/v1`

---

## 11. OpenCode 接入指南

### 11.1 概述

OpenCode 是一款支持 OpenAI-Compatible API 的 AI 编程工具。

### 11.2 推荐配置参数

| 配置项 | 填写内容 |
|--------|----------|
| Provider Type | `OpenAI-Compatible` |
| API Base URL | `https://api.xiaomimimo.com/v1` |
| API Key | 你的 Mimo API Key |
| Model | `mimo-v2.5-pro` |

### 11.3 注意事项

- API Base URL 以 `/v1` 结尾
- 正确：`https://api.xiaomimimo.com/v1`
- 错误：`https://api.xiaomimimo.com/v1/chat/completions`
- 多轮 tool_calls 注意 reasoning_content 回传

---

## 12. Cline 接入指南

### 12.1 概述

Cline 是一款 AI 编程助手，支持 OpenAI-Compatible API。

### 12.2 配置步骤

**Step 1 — 打开 Cline 设置**

**Step 2 — 选择 API Provider**

选择 `OpenAI Compatible` 或 `OpenAI API`

**Step 3 — 填写配置**

| 配置项 | 填写内容 |
|--------|----------|
| API Base URL | `https://api.xiaomimimo.com/v1` |
| API Key | 你的 Mimo API Key |
| Model | `mimo-v2.5-pro` |

**Step 4 — 验证**

发送测试消息，确认正常响应。

### 12.3 常见问题

**Q: reasoning_content 导致 400？**
- Cline 使用 tool_calls 进行文件操作
- 确保 reasoning_content 在多轮中被正确回传
- 或关闭 Thinking 模式

**Q: 模型列表中找不到 mimo 模型？**
- 手动输入模型名称：`mimo-v2.5-pro`

---

## 13. Roo Code 接入指南

### 13.1 配置参数

| 配置项 | 填写内容 |
|--------|----------|
| Provider | `OpenAI Compatible` |
| API Base URL | `https://api.xiaomimimo.com/v1` |
| API Key | 你的 Mimo API Key |
| Model | `mimo-v2.5-pro` |

### 13.2 注意事项

- 与 Cline 类似，注意 reasoning_content 回传
- Roo Code 使用 tool_calls，需要正确处理多轮对话

---

## 14. Hermes 接入指南

### 14.1 配置参数

| 配置项 | 填写内容 |
|--------|----------|
| API Base URL | `https://api.xiaomimimo.com/v1` |
| API Key | 你的 Mimo API Key |
| Model | `mimo-v2.5-pro` |

---

## 15. Cherry Studio 接入指南

### 15.1 概述

Cherry Studio 是一款支持多模型服务商的 AI 客户端。

### 15.2 配置步骤

**Step 1 — 添加提供商**

进入 API 服务商设置，点击 `添加提供商`

**Step 2 — 选择类型**

提供商类型选择：`OpenAI`（或 OpenAI-Compatible）

**Step 3 — 填写配置**

| 配置项 | 填写内容 |
|--------|----------|
| 提供商名称 | `Mimo` 或 `Xiaomi Mimo` |
| API Key | 你的 Mimo API Key（`sk-` 开头） |
| API 地址 | `https://api.xiaomimimo.com/v1` |

**Step 4 — 获取模型列表**

点击"获取模型列表"，确认可正常连接 Mimo API。

**Step 5 — 选择模型并验证**

选择 `mimo-v2.5-pro`，发送测试消息验证。

### 15.3 常见问题

**Q: 无法获取模型列表？**
- 检查 API 地址：`https://api.xiaomimimo.com/v1`
- 确认 API Key 有效

**Q: API 地址要不要填 `/chat/completions`？**
- **不要**。只填写到 `/v1`
- 正确：`https://api.xiaomimimo.com/v1`

---

## 16. Zed 接入指南

### 16.1 配置参数

| 配置项 | 填写内容 |
|--------|----------|
| Provider | `OpenAI Compatible` |
| API Base URL | `https://api.xiaomimimo.com/v1` |
| API Key | 你的 Mimo API Key |
| Model | `mimo-v2.5-pro` |

---

## 17. TRAE 接入指南

### 17.1 配置参数

| 配置项 | 填写内容 |
|--------|----------|
| Provider | `OpenAI Compatible` |
| API Base URL | `https://api.xiaomimimo.com/v1` |
| API Key | 你的 Mimo API Key |
| Model | `mimo-v2.5-pro` |

---

## 18. Kilo Code / Qwen Code 接入指南

### 18.1 配置参数

| 配置项 | 填写内容 |
|--------|----------|
| Provider | `OpenAI Compatible` |
| API Base URL | `https://api.xiaomimimo.com/v1` |
| API Key | 你的 Mimo API Key |
| Model | `mimo-v2.5-pro` |

### 18.2 注意事项

- 这类编程工具都使用 tool_calls，注意 reasoning_content 回传
- 可考虑关闭 Thinking 模式以简化对接

---

> 小米 Mimo，为 Agent 解锁全模态能力。