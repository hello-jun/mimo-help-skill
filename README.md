# 小米 Mimo 多模态路由 Skill

> Mimo 多模态 Skill，让 Agent 智能路由图片、音频、视频到正确的模型。

本仓库是小米 Mimo API 的**非官方帮助资源集合**，包含交互式接入助手、完整 API 文档、以及多模态路由 Skill，帮助开发者和 Agent 快速接入 Mimo 全模态 API（文本、图片理解、音频理解、视频理解、语音识别、语音合成）。

---

## 核心价值：解决 Agent 单模型限制

小米 Mimo 虽然支持 6 大模态，但分属不同模型。当 Agent（如 Claude Code 通过 CC-Switch、OpenCode 等）单次只能配置一个模型时，遇到非文本内容就会报错。

**本 Skill 的解决方案：**
- Agent 安装本 Skill 后，自动理解每种内容应使用哪个模型
- 遇到图片 → mimo-v2.5 (image_url，pro 不支持)
- 遇到音频/视频 → mimo-v2.5
- 遇到语音识别需求 → mimo-v2.5-asr
- 遇到语音合成需求 → mimo-v2.5-tts

---

## 📦 仓库内容

| 文件 | 说明 | 用途 |
|------|------|------|
| `SKILL.md` | 多模态路由 Skill | Agent 加载后自动理解 Mimo API，智能路由多模态内容 |
| `mimo-api-documentation.md` | 完整 API 文档 | 整合 Mimo API 全部接口信息，供 Agent 读取 |
| `mimo-ai-assistant.html` | 交互式接入助手 | 浏览器打开，自助完成接入、模型路由、排查问题 |

---

## 🚀 快速开始

### 方式一：Skill（推荐，AI 工具链集成）

将 `SKILL.md` 放入你的 AI 工具 Skill 目录，即可让 Agent 自动：

- 根据内容类型路由到正确的 Mimo 模型
- 指导完成 Mimo API 接入配置
- 诊断 401/400/429 等错误
- 处理 Thinking 模式、reasoning_content 回传
- 指导 Claude Code (CC-Switch)、OpenCode、Cline 等工具集成

**兼容工具：** Claude Code (CC-Switch)、OpenCode、Cline、Roo Code、Hermes、Cherry Studio、Zed、TRAE、Qwen Code

**📋 一键安装（复制发给 Agent）：**
```
请读取并安装 Mimo 多模态路由 Skill：https://github.com/hello-jun/mimo-help-skill
```

### 方式二：交互式 HTML 助手（推荐新手）

1. 下载 `mimo-ai-assistant.html`
2. 用浏览器直接打开（无需服务器）
3. 跟随 4 步向导完成接入
4. 使用「模型路由图」选择正确的模型

**HTML 助手包含：**
- ⚡ 快速接入向导（4 步）
- 🧭 可视化模型路由图
- 🤖 模型速查与能力矩阵
- 🛠️ 交互式代码生成器（6 种模态）
- 💡 Thinking 模式详解
- 🎭 多模态输入格式指南
- ❓ 可搜索 FAQ
- 🚨 错误码速查表
- 🔍 8 类问题智能诊断
- ✅ 接入检查清单

### 方式三：API 文档（推荐 Agent / 开发者）

`mimo-api-documentation.md` 整合了 Mimo API 的完整接口信息：

- 8+ 模型的完整参数与调用示例
- 每模型的 Critical Issue 告警（❌/✅ 标记）
- 错误码、定价、速率限制参考

---

## 🔑 接入要点速记

```
OpenAI 兼容 Base URL: https://api.xiaomimimo.com/v1（Key `sk-xxx`）
Anthropic 兼容 Base URL: https://api.xiaomimimo.com/anthropic（Key `sk-xxx`）
Token Plan 中国 Base URL: https://token-plan-cn.xiaomimimo.com/v1（Key `tp-xxx`）
Token Plan 新加坡 Base URL: https://token-plan-sgp.xiaomimimo.com/v1（Key `tp-xxx`）
Headers:
  Authorization: Bearer YOUR_API_KEY
  Content-Type: application/json
```

**模型路由速查：**
| 内容类型 | 模型 | 说明 |
|----------|------|------|
| 纯文本 | `mimo-v2.5-pro` | 旗舰，Thinking 默认开 |
| 图片理解 | `mimo-v2.5` | image_url 格式，pro 不支持！ |
| 音频理解 | `mimo-v2.5` | pro 不支持！ |
| 视频理解 | `mimo-v2.5` | pro 不支持！ |
| 语音识别 | `mimo-v2.5-asr` | 中英双语 |
| 语音合成 | `mimo-v2.5-tts` | 免费 |

**⚠️ Critical 注意事项：**
- mimo-v2.5-pro 的 `enable_thinking` 默认为 `true`
- 多轮 `tool_calls` 必须回传 `reasoning_content`，否则 400
- TTS 格式特殊：文本在 assistant role，风格指令在 user role
- mimo-v2-pro / mimo-v2-omni 于 2026.6.30 完全退役

---

### 手动检查更新方式
1. 访问 GitHub 仓库查看最新 commit：https://github.com/hello-jun/mimo-help-skill
2. 或直接让 Agent 执行：`请检查 Mimo 多模态路由 Skill 是否有更新`

---

## 📚 官方资源

| 资源 | 链接 |
|------|------|
| 官方平台 | https://platform.xiaomimimo.com |
| 官方文档 | https://platform.xiaomimimo.com/docs/zh-CN/welcome |
| 模型官网 | https://mimo.xiaomi.com |
| MiMo-V2.5-ASR (开源) | https://github.com/XiaomiMiMo/MiMo-V2.5-ASR |

---

## 🔄 更新记录

| 日期 | 版本 | 更新内容 |
|------|------|----------|
| 2026-06-10 | v1.0.0 | 初始版本：创建 SKILL.md、API 文档、HTML 助手 |
| 2026-06-14 | v1.0.1 | 修复 TTS 端点（/v1/audio/speech → /v1/chat/completions）、新增 Token Plan 中国区域端点、澄清 API Key 格式与 Base URL 匹配规则 |

---

## ⚠️ 免责声明

本仓库为社区整理的非官方资源，内容基于小米 Mimo 官方公开文档和公开信息。如有与官方文档冲突之处，请以官方文档为准。

> 小米 Mimo — 为 Agent 解锁全模态能力。