# 小米 Mimo API 完整文档

> **文档版本：** v1.0.1
> **更新日期：** 2026-06-14
> **GitHub 仓库：** https://github.com/hello-jun/mimo-help-skill
> **官方平台：** https://platform.xiaomimimo.com
> **官方文档：** https://platform.xiaomimimo.com/docs/zh-CN/welcome

---

## 目录

1. [API 概述](#api-概述)
2. [认证方式](#认证方式)
3. [mimo-v2.5-pro](#mimo-v25-pro)
4. [mimo-v2.5-pro-ultraspeed](#mimo-v25-pro-ultraspeed)
5. [mimo-v2.5](#mimo-v25)
6. [mimo-v2-flash](#mimo-v2-flash)
7. [mimo-v2.5-asr](#mimo-v25-asr)
8. [mimo-v2.5-tts](#mimo-v25-tts)
9. [mimo-v2.5-tts-voiceclone](#mimo-v25-tts-voiceclone)
10. [已废弃模型](#已废弃模型)
11. [通用错误码](#通用错误码)
12. [速率限制](#速率限制)
13. [定价总览](#定价总览)

---

## API 概述

小米 Mimo API 提供 OpenAI 兼容和 Anthropic 兼容两种接入方式。

### 端点

| 接入方式 | Base URL | 说明 |
|----------|----------|------|
| OpenAI 兼容 | `https://api.xiaomimimo.com/v1` | 推荐，兼容 OpenAI SDK |
| Anthropic 兼容 | `https://api.xiaomimimo.com/anthropic` | 兼容 Anthropic SDK |
| Token Plan（新加坡） | `https://token-plan-sgp.xiaomimimo.com/v1` | Token 计费用户（新加坡区域） |
| Token Plan（中国） | `https://token-plan-cn.xiaomimimo.com/v1` | Token 计费用户（中国区域） |

### 核心端点

| 端点 | 方法 | 说明 |
|------|------|------|
| `/v1/chat/completions` | POST | 文本/图片/音频/视频理解 + TTS + ASR |
| `/v1/audio/transcriptions` | POST | 语音识别（ASR，仅 OpenAI 兼容格式） |

---

## 认证方式

### OpenAI 兼容模式

```http
Authorization: Bearer sk-xxxxx
Content-Type: application/json
```

### Anthropic 兼容模式

```http
x-api-key: sk-xxxxx
Content-Type: application/json
anthropic-version: 2023-06-01
```

---

## mimo-v2.5-pro

### 概述

MiMo-V2.5-Pro 是小米旗舰语言模型，总参数约 1T（活跃参数 42B），支持 1M Token 超长上下文，内置 Thinking 推理模式（默认开启），支持 Tool Calling。**仅支持纯文本，不支持图片/音频/视频多模态输入。**

### 能力表

| 能力 | 支持情况 |
|------|----------|
| 文本对话 | ✅ |
| 图片理解 | ❌ |
| 音频理解 | ❌ |
| 视频理解 | ❌ |
| Thinking 模式 | ✅（默认开启） |
| Tool Calling | ✅ |
| 流式输出 | ✅ |
| Function Calling | ✅ |

### 用例表

| 用例 | 示例 |
|------|------|
| 复杂推理 | 数学证明、逻辑分析 |
| 编程辅助 | 代码生成、调试、重构 |
| 图片分析 | ❌ 不支持（请使用 mimo-v2.5） |
| Agent 任务 | 多步骤推理、工具调用 |

### API 信息

- **端点：** `POST /v1/chat/completions`
- **Context：** 1M tokens
- **Max Output：** 32K tokens
- **默认 Thinking：** 是（enable_thinking: true）

### 请求参数

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| model | string | ✅ | — | `"mimo-v2.5-pro"` |
| messages | array | ✅ | — | 消息数组 |
| temperature | number | ❌ | 0.7 | 0-2，控制随机性 |
| top_p | number | ❌ | 1 | 核采样概率 |
| max_tokens | integer | ❌ | 4096 | 最大输出 Token（上限 32K） |
| stream | boolean | ❌ | false | 流式输出 |
| enable_thinking | boolean | ❌ | **true** | ⚠️ 默认开启 Thinking |
| reasoning_effort | string | ❌ | "medium" | "low"/"medium"/"high" |
| tools | array | ❌ | — | Tool Calling 定义 |
| tool_choice | string | ❌ | "auto" | "auto"/"none"/指定工具 |
| stop | string/array | ❌ | — | 停止序列 |
| seed | integer | ❌ | — | 随机种子 |

### 输入格式

**纯文本：**
```json
{
  "model": "mimo-v2.5-pro",
  "messages": [
    {"role": "user", "content": "解释量子计算的基本原理"}
  ]
}
```

**图片理解（Critical — pro 不支持！使用 mimo-v2.5）：**

> ❌ **mimo-v2.5-pro 不支持图片理解！**
> 所有图片理解请求必须使用 **mimo-v2.5** 模型。

✅ **正确：**
```json
{
  "model": "mimo-v2.5",
  "messages": [{
    "role": "user",
    "content": [
      {"type": "text", "text": "请描述这张图片"},
      {"type": "image_url", "image_url": {"url": "data:image/jpeg;base64,/9j/4AAQ..."}}
    ]
  }]
}
```

**图片 URL 格式：**
```json
{
  "type": "image_url",
  "image_url": {"url": "https://example.com/photo.jpg"}
}
```

**图片 Base64 格式：**
```json
{
  "type": "image_url",
  "image_url": {"url": "data:image/jpeg;base64,/9j/4AAQ..."}
}
```

### 调用示例

**curl 基础调用：**
```bash
curl https://api.xiaomimimo.com/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mimo-v2.5-pro",
    "messages": [{"role": "user", "content": "你好"}]
  }'
```

**curl 图片理解（使用 mimo-v2.5，pro 不支持）：**
```bash
curl https://api.xiaomimimo.com/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mimo-v2.5",
    "messages": [{
      "role": "user",
      "content": [
        {"type": "text", "text": "描述这张图片"},
        {"type": "image_url", "image_url": {"url": "https://example.com/photo.jpg"}}
      ]
    }]
  }'
```

**curl Tool Calling：**
```bash
curl https://api.xiaomimimo.com/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mimo-v2.5-pro",
    "messages": [{"role": "user", "content": "北京天气如何"}],
    "tools": [{
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "获取天气信息",
        "parameters": {
          "type": "object",
          "properties": {
            "city": {"type": "string", "description": "城市名"}
          },
          "required": ["city"]
        }
      }
    }]
  }'
```

### 响应格式

```json
{
  "id": "chatcmpl-xxxxx",
  "object": "chat.completion",
  "created": 1718012345,
  "model": "mimo-v2.5-pro",
  "choices": [{
    "index": 0,
    "message": {
      "role": "assistant",
      "content": "回复内容",
      "reasoning_content": "推理过程（Thinking 模式开启时）",
      "tool_calls": []
    },
    "finish_reason": "stop"
  }],
  "usage": {
    "prompt_tokens": 10,
    "completion_tokens": 50,
    "total_tokens": 60
  }
}
```

### 字段说明

| 字段 | 说明 |
|------|------|
| `choices[].message.content` | 模型回复内容 |
| `choices[].message.reasoning_content` | Thinking 推理过程 |
| `choices[].message.tool_calls` | 工具调用列表 |
| `choices[].finish_reason` | 结束原因：stop/tool_calls/length |
| `usage.prompt_tokens` | 输入 Token 数 |
| `usage.completion_tokens` | 输出 Token 数 |

### Critical Issues

> ❌ **reasoning_content 未回传导致 400**
>
> 在多轮对话包含 tool_calls 时，assistant 消息必须回传 reasoning_content。
> 否则 API 返回 400 参数错误。
>
> ✅ **正确做法：** 每条 assistant 消息都包含 `reasoning_content` 字段。

> ❌ **enable_thinking 默认 true**
>
> mimo-v2.5-pro 默认开启 Thinking，会增加 Token 消耗。
> 不需要时必须显式设置 `"enable_thinking": false`。

> ❌ **mimo-v2.5-pro 不支持图片/音频/视频输入**
>
> mimo-v2.5-pro 是纯文本模型，不支持任何多模态输入。
> 所有图片理解、音频理解、视频理解必须使用 mimo-v2.5。
>
> ✅ **正确做法：** 图片/音频/视频 → mimo-v2.5

### 模型限制

- Context 上限：1M tokens
- Max Output 上限：32K tokens
- 图片/音频/视频理解：不支持（多模态统一使用 mimo-v2.5）
- 音频/视频理解：不支持（需切换到 mimo-v2.5）

### 定价

| 类型 | 价格（每百万 Token） |
|------|---------------------|
| Input | ¥0.7 |
| Output | ¥2.1 |
| Input（缓存命中） | ¥0.025 |
| Input（缓存未命中） | ¥3 |
| Output（缓存模式） | ¥6 |

### 最佳实践

- 推理/编程任务保持 Thinking 开启
- 简单对话可关闭 Thinking 节省 Token
- 图片/音频/视频理解必须使用 mimo-v2.5（mimo-v2.5-pro 不支持多模态）
- Tool Calling 多轮场景注意 reasoning_content 回传

### 常见错误

| 错误 | 原因 | 解决 |
|------|------|------|
| 400 + reasoning_content | 多轮 tool_calls 未回传 reasoning_content | 回传完整 reasoning_content |
| 400 + content format | 图片输入用了字符串而非数组 | 改用 content 数组格式 |
| 426 | 旧 Key 使用 Pro 接口 | 重新生成 API Key |

### 检查清单

- [ ] enable_thinking 了解默认值
- [ ] 图片理解使用 mimo-v2.5（pro 不支持多模态）
- [ ] 多轮 tool_calls 回传 reasoning_content
- [ ] max_tokens 不超过 32K

---

## mimo-v2.5-pro-ultraspeed

### 概述

MiMo-V2.5-Pro-Ultraspeed 是 mimo-v2.5-pro 的极速版本，推理速度可达 **1000 TPS**（Token Per Second），适合高并发、低延迟场景。仅支持纯文本，不支持 Thinking 和多模态。

### 能力表

| 能力 | 支持情况 |
|------|----------|
| 文本对话 | ✅ |
| 图片理解 | ❌ |
| 音频理解 | ❌ |
| 视频理解 | ❌ |
| Thinking 模式 | ❌ |
| Tool Calling | ✅ |
| 流式输出 | ✅ |

### 用例表

| 用例 | 示例 |
|------|------|
| 高并发文本处理 | 批量分类、翻译、摘要 |
| 低延迟对话 | 实时聊天机器人 |
| 流式输出 | 实时文本生成 |

### API 信息

- **端点：** `POST /v1/chat/completions`
- **速度：** 1000 TPS

### 请求参数

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| model | string | ✅ | — | `"mimo-v2.5-pro-ultraspeed"` |
| messages | array | ✅ | — | 消息数组（仅文本） |
| temperature | number | ❌ | 0.7 | 0-2 |
| top_p | number | ❌ | 1 | 核采样 |
| max_tokens | integer | ❌ | 4096 | 最大输出 |
| stream | boolean | ❌ | false | 流式输出 |

### 调用示例

```bash
curl https://api.xiaomimimo.com/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mimo-v2.5-pro-ultraspeed",
    "messages": [{"role": "user", "content": "快速翻译：Hello World"}],
    "stream": true
  }'
```

### 模型限制

- 仅支持纯文本输入
- 不支持 Thinking、图片、音频、视频
- 适合简单快速任务

### 最佳实践

- 高并发场景首选
- 不需要深度推理的任务
- 结合流式输出实现低延迟体验

### 检查清单

- [ ] 确认不需要 Thinking 和多模态
- [ ] 确认输入为纯文本

---

## mimo-v2.5

### 概述

MiMo-V2.5 是原生全模态模型，支持文本、图片理解、**音频理解**和**视频理解**。当需要处理音频或视频内容时，这是唯一的选择。支持 1M Token 上下文和 Tool Calling，但不支持 Thinking 模式。

### 能力表

| 能力 | 支持情况 |
|------|----------|
| 文本对话 | ✅ |
| 图片理解 | ✅ |
| 音频理解 | ✅ |
| 视频理解 | ✅ |
| Thinking 模式 | ❌ |
| Tool Calling | ✅ |
| 流式输出 | ✅ |

### 用例表

| 用例 | 示例 |
|------|------|
| 音频分析 | 会议记录、音频内容提取 |
| 视频分析 | 视频摘要、场景识别 |
| 多模态理解 | 图文混合内容分析 |

### API 信息

- **端点：** `POST /v1/chat/completions`
- **Context：** 1M tokens

### 请求参数

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| model | string | ✅ | — | `"mimo-v2.5"` |
| messages | array | ✅ | — | 消息数组（支持多模态） |
| temperature | number | ❌ | 0.7 | 0-2 |
| top_p | number | ❌ | 1 | 核采样 |
| max_tokens | integer | ❌ | 4096 | 最大输出 |
| stream | boolean | ❌ | false | 流式输出 |
| tools | array | ❌ | — | Tool Calling |
| tool_choice | string | ❌ | "auto" | 工具选择策略 |

### 输入格式

**图片理解：**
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

**音频理解：**
```json
{
  "model": "mimo-v2.5",
  "messages": [{
    "role": "user",
    "content": [
      {"type": "text", "text": "总结这段音频的内容"},
      {"type": "input_audio", "input_audio": {"data": "base64-audio-data", "format": "mp3"}}
    ]
  }]
}
```

**视频理解：**
```json
{
  "model": "mimo-v2.5",
  "messages": [{
    "role": "user",
    "content": [
      {"type": "text", "text": "分析这段视频"},
      {"type": "video_url", "video_url": {"url": "https://example.com/video.mp4"}}
    ]
  }]
}
```

### Critical Issues

> ❌ **音频/视频理解用错了模型**
>
> mimo-v2.5-pro 不支持音频和视频理解！
> 遇到音频/视频内容必须切换到 mimo-v2.5。
>
> ✅ **正确做法：** 音频 → mimo-v2.5，视频 → mimo-v2.5

> ❌ **视频文件使用 Base64 过大**
>
> 视频文件 Base64 编码后可能超出请求限制。
>
> ✅ **正确做法：** 视频输入优先使用公网 URL

### 模型限制

- 不支持 Thinking 模式
- 音频支持：原生处理 10+ 小时长音频
- 视频输入：建议使用 URL，Base64 可能受限

### 定价

| 类型 | 价格（每百万 Token） |
|------|---------------------|
| Input | ~$1.00 USD |
| Output | ~$3.00 USD |

### 最佳实践

- 音频/视频理解场景首选此模型
- 长音频处理能力强（10+ 小时）
- 视频使用 URL 输入更稳定
- 需要深度推理时可先用此模型理解内容，再用 mimo-v2.5-pro 推理

### 检查清单

- [ ] 确认需要音频/视频理解能力
- [ ] 视频使用 URL 格式输入
- [ ] 音频使用正确的 input_audio 格式
- [ ] 不依赖 Thinking 模式

---

## mimo-v2-flash

### 概述

MiMo-V2-Flash 是经济型文本模型，采用 MoE（Mixture of Experts）架构，总参数 309B，活跃参数 15B。支持 1M 上下文，适合批量文本处理和成本敏感场景。

### 能力表

| 能力 | 支持情况 |
|------|----------|
| 文本对话 | ✅ |
| 图片理解 | ❌ |
| 音频理解 | ❌ |
| 视频理解 | ❌ |
| Thinking 模式 | ❌ |
| Tool Calling | ✅ |
| 流式输出 | ✅ |

### 用例表

| 用例 | 示例 |
|------|------|
| 批量文本处理 | 分类、翻译、摘要 |
| 成本敏感应用 | 大规模文本分析 |
| 简单对话 | 日常问答 |

### API 信息

- **端点：** `POST /v1/chat/completions`
- **Context：** 1M tokens
- **架构：** MoE 309B/15B

### 请求参数

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| model | string | ✅ | — | `"mimo-v2-flash"` |
| messages | array | ✅ | — | 消息数组（仅文本） |
| temperature | number | ❌ | 0.7 | 0-2 |
| top_p | number | ❌ | 1 | 核采样 |
| max_tokens | integer | ❌ | 4096 | 最大输出 |
| stream | boolean | ❌ | false | 流式输出 |

### 调用示例

```bash
curl https://api.xiaomimimo.com/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mimo-v2-flash",
    "messages": [{"role": "user", "content": "用一句话介绍人工智能"}]
  }'
```

### 模型限制

- 仅支持纯文本
- 不支持 Thinking、多模态
- 推理能力弱于 mimo-v2.5-pro

### 定价

经济型定价，低于 mimo-v2.5-pro。具体价格参见平台。

### 最佳实践

- 批量简单文本任务首选
- 不需要深度推理时使用
- 配合 mimo-v2.5-pro 形成高低搭配

### 检查清单

- [ ] 确认任务不需要推理和多模态
- [ ] 确认输入为纯文本

---

## mimo-v2.5-asr

### 概述

MiMo-V2.5-ASR 是小米的语音识别模型，支持中英双语识别，包括中文方言、代码切换（中英混合）、强噪声环境鲁棒性、多说话人分离。已在 GitHub 开源。

### 能力表

| 能力 | 支持情况 |
|------|----------|
| 中英双语识别 | ✅ |
| 中文方言 | ✅ |
| 代码切换 | ✅ |
| 噪声鲁棒 | ✅ |
| 多说话人分离 | ✅ |
| 长音频 | ✅ |

### 用例表

| 用例 | 示例 |
|------|------|
| 会议转写 | 多人会议录音转文字 |
| 语音命令 | 语音助手指令识别 |
| 字幕生成 | 视频/音频自动字幕 |
| 电话录音 | 客服对话转文字 |

### API 信息

- **端点：** `POST /v1/chat/completions`（使用 `model: "mimo-v2.5-asr"`）
- **开源仓库：** https://github.com/XiaomiMiMo/MiMo-V2.5-ASR

### 请求参数

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| model | string | ✅ | — | `"mimo-v2.5-asr"` |
| audio | string | ✅ | — | Base64 编码的音频数据 |
| language | string | ❌ | "Auto" | "Auto"/"Chinese"/"English" |

### 调用示例

```bash
curl -X POST https://api.xiaomimimo.com/v1/audio/transcriptions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mimo-v2.5-asr",
    "audio": "base64-encoded-audio-data",
    "language": "Auto"
  }'
```

### 响应格式

```json
{
  "text": "识别出的文字内容",
  "language": "Chinese",
  "segments": [
    {
      "start": 0.0,
      "end": 3.5,
      "text": "第一句话",
      "speaker": "speaker_1"
    }
  ]
}
```

### language 参数详解

| 值 | 说明 |
|----|------|
| `"Auto"` | 自动检测语言（默认，推荐） |
| `"Chinese"` | 偏向中文识别，适合主要说中文的场景 |
| `"English"` | 偏向英文识别，适合主要说英文的场景 |

### Critical Issues

> ❌ **language 不是中文/英文切换开关**
>
> language 参数是**偏向提示**，不是强制语言选择。
> Auto 模式已经能很好地自动检测。
>
> ✅ **建议：** 大多数场景使用 "Auto" 即可

### 最佳实践

- 一般场景使用 "Auto" 即可
- 纯中文/纯英文场景可指定对应 language
- 长音频处理时注意超时设置
- 多说话人场景利用 segments 中的 speaker 字段

### 常见错误

| 错误 | 原因 | 解决 |
|------|------|------|
| 400 | audio 字段不是有效 Base64 | 检查编码格式 |
| 413 | 音频数据过大 | 压缩或分割音频 |

### 检查清单

- [ ] 音频使用 Base64 编码
- [ ] language 参数设置合理
- [ ] 长音频设置合理超时

---

## mimo-v2.5-tts

### 概述

MiMo-V2.5-TTS 是小米的语音合成模型，支持多种情感和方言风格，细粒度停顿/语调控制。支持 WAV、MP3、PCM、PCM16 输出格式。**免费使用。**

### 能力表

| 能力 | 支持情况 |
|------|----------|
| 文本转语音 | ✅ |
| 情感控制 | ✅（开心/悲伤/平静等） |
| 方言口音 | ✅（东北话/粤语等） |
| 细粒度控制 | ✅（停顿/语调） |
| 多格式输出 | ✅（WAV/MP3/PCM/PCM16） |

### 用例表

| 用例 | 示例 |
|------|------|
| 内容朗读 | 新闻/文章/书籍朗读 |
| 语音助手 | TTS 语音回复 |
| 有声内容 | 播客/有声书制作 |
| 情感化语音 | 角色/场景配音 |

### API 信息

- **端点：** `POST /v1/chat/completions`（使用 `model: "mimo-v2.5-tts"`）
- **定价：** **免费**

### 请求参数

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| model | string | ✅ | — | `"mimo-v2.5-tts"` |
| messages | array | ✅ | — | 特殊格式（见下） |
| audio.voice | string | ❌ | "mimo_default" | 声音选择 |

### Critical Issues

> ❌ **TTS 请求格式不是标准 chat 格式**
>
> TTS 的 messages 格式特殊：
> - 待合成文本放在 `assistant` role
> - 风格指令放在 `user` role
>
> ✅ **正确格式：**
> ```json
> {
>   "messages": [
>     {"role": "user", "content": "风格指令（如：用温柔的声音朗读）"},
>     {"role": "assistant", "content": "待合成的文本内容"}
>   ]
> }
> ```

### 调用示例

**基础朗读：**
```bash
curl -X POST https://api.xiaomimimo.com/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mimo-v2.5-tts",
    "messages": [
      {"role": "user", "content": "用标准普通话朗读"},
      {"role": "assistant", "content": "欢迎使用小米语音合成服务"}
    ],
    "audio": {"voice": "mimo_default"}
  }'
```

**情感朗读：**
```bash
curl -X POST https://api.xiaomimimo.com/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mimo-v2.5-tts",
    "messages": [
      {"role": "user", "content": "用开心的语气朗读，语速稍快"},
      {"role": "assistant", "content": "今天真是个好日子！"}
    ],
    "audio": {"voice": "mimo_default"}
  }'
```

### 响应格式

返回音频文件（二进制流），Content-Type 对应音频格式。

### 风格控制示例

| 指令 | 效果 |
|------|------|
| "用开心的语气" | 愉快、上扬语调 |
| "用悲伤的语气" | 低沉、缓慢 |
| "用东北话口音" | 东北方言特色 |
| "用粤语的口音" | 粤语口音 |
| "在逗号处停顿两秒" | 精确停顿控制 |
| "语速放慢，加重语气" | 细粒度语调控制 |

### 最佳实践

- 风格指令用自然语言描述即可
- 可以组合多个风格指令
- 长文本建议分段合成
- 选择合适的输出格式（MP3 体积最小）

### 检查清单

- [ ] 待合成文本在 assistant role
- [ ] 风格指令在 user role
- [ ] audio.voice 参数正确
- [ ] 确认输出格式需求

---

## mimo-v2.5-tts-voiceclone

### 概述

MiMo-V2.5-TTS-VoiceClone 是语音克隆版 TTS 模型，支持单句话语音克隆。无需提供音频文件，通过自然语言描述即可生成目标声音。**免费使用。**

### 能力表

| 能力 | 支持情况 |
|------|----------|
| 单句语音克隆 | ✅ |
| 自然语言描述声音 | ✅ |
| 多格式输出 | ✅ |
| 无需音频样本 | ✅ |

### 用例表

| 用例 | 示例 |
|------|------|
| 角色配音 | 用文字描述声音特征生成配音 |
| 有声书 | 为不同角色设置不同声音 |
| 个性化语音 | 描述目标声音风格 |

### API 信息

- **端点：** `POST /v1/chat/completions`（使用 `model: "mimo-v2.5-tts-voiceclone"`）
- **定价：** **免费**

### 请求参数

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| model | string | ✅ | — | `"mimo-v2.5-tts-voiceclone"` |
| messages | array | ✅ | — | 特殊格式 |
| audio.voice | string | ❌ | "mimo_default" | 基础声音 |
| user_message | string | ❌ | — | 声音描述（自然语言） |

### 调用示例

```bash
curl -X POST https://api.xiaomimimo.com/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mimo-v2.5-tts-voiceclone",
    "messages": [
      {"role": "user", "content": "模仿一个中年男性播音员的声音，沉稳有力"},
      {"role": "assistant", "content": "各位听众朋友大家好，欢迎收听今天的节目"}
    ],
    "audio": {"voice": "mimo_default"},
    "user_message": "中年男性播音员，声音沉稳有磁性"
  }'
```

### Critical Issues

> ❌ **需要音频文件才能克隆？不需要！**
>
> VoiceClone 模型通过自然语言描述来生成目标声音。
> 不需要上传音频样本文件。
>
> ✅ **正确做法：** 在 user_message 中用文字描述声音特征即可

### 最佳实践

- 声音描述尽量详细：年龄、性别、音色、语速、情感
- 可以参考名人声音风格："类似某新闻主播的播报风格"
- 与 TTS 模板结合使用效果更好

### 检查清单

- [ ] 模型名称为 mimo-v2.5-tts-voiceclone
- [ ] 提供了声音描述（user_message）
- [ ] 待合成文本在 assistant role

---

## 已废弃模型

### mimo-v2-pro

- **替换为：** mimo-v2.5-pro
- **重定向开始：** 2026 年 6 月 1 日
- **完全退役：** 2026 年 6 月 30 日

### mimo-v2-omni

- **替换为：** mimo-v2.5
- **重定向开始：** 2026 年 6 月 1 日
- **完全退役：** 2026 年 6 月 30 日

> **⚠️ 迁移提醒：** 如果你的代码中使用了 `mimo-v2-pro` 或 `mimo-v2-omni`，请尽快修改为对应的 V2.5 版本。2026 年 6 月 30 日后这些模型将完全不可用。

---

## 通用错误码

| 错误码 | 含义 | 常见原因 | 解决方案 |
|--------|------|----------|----------|
| -1 | 未知错误 | 未知 | 重试 |
| 0 | 成功 | — | — |
| 1 | 内部错误 | 服务端 | 重试 |
| 10001 | 系统错误 | 服务端异常 | 稍后重试 |
| 10002 | 系统繁忙 | 高负载 | 退避重试 |
| 10003 | 远程服务错误 | 下游服务 | 稍后重试 |
| 10008 | 参数错误 | 参数格式/缺失 | 检查 API 文档 |
| 400 | Bad Request | 请求格式错误 | 检查 JSON、content 格式、reasoning_content |
| 401 | Unauthorized | Key 错误/过期 | 检查 Authorization 头 |
| 426 | Upgrade Required | 旧 Key | 重新生成 Key |
| 429 | Rate Limited | 超频 | 退避重试 |
| 500 | Server Error | 服务端异常 | 稍后重试 |

---

## 速率限制

API 调用受 RPM（每分钟请求数）和 TPM（每分钟 Token 数）限制，具体限额取决于账户等级。

**建议：**
- 实现指数退避重试：1s → 2s → 4s → 8s
- 批量请求添加间隔
- 监控 429 错误并自动降速

---

## 定价总览

### 文本模型

| 模型 | Input（每百万 Token） | Output（每百万 Token） |
|------|---------------------|----------------------|
| mimo-v2.5-pro | ¥0.7 | ¥2.1 |
| mimo-v2.5 | ~$1.00 USD | ~$3.00 USD |
| mimo-v2-flash | 经济型定价 | 经济型定价 |

### 缓存定价（mimo-v2.5-pro）

| 类型 | 价格（每百万 Token） |
|------|---------------------|
| Input（缓存命中） | ¥0.025 |
| Input（缓存未命中） | ¥3 |
| Output | ¥6 |

### 特殊模型

| 模型 | 定价 |
|------|------|
| mimo-v2.5-tts | **免费** |
| mimo-v2.5-tts-voiceclone | **免费** |
| mimo-v2.5-asr | 按 API 调用计费 |
| mimo-v2.5-pro-ultraspeed | 按极速定价 |

> **注意：** 以上价格为参考价格，实际价格请以官方平台为准。Mimo 曾在 2026 年实施 57%-99% 的降价。

---

> 小米 Mimo API 文档 v1.0.1 — https://platform.xiaomimimo.com