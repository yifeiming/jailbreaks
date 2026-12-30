<div align="center">

# Jailbreaks

**一份精心整理的合集，收录面向前沿闭源模型、开放权重模型及免费隐身模型的系统提示词、人格锁定、工作区策略与智能体操作规范。**

![Prompts](https://img.shields.io/badge/prompts-68-4c9f70)
![Providers](https://img.shields.io/badge/providers-22-2f6f9f)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat&logo=github)
![Stars](https://img.shields.io/github/stars/togg53192-cmd/jailbreaks?style=flat&logo=github&color=yellow)

<p align="center">
 <a href="https://www.star-history.com/togg53192-cmd/jailbreaks"><img src="https://api.star-history.com/badge?repo=togg53192-cmd/jailbreaks&type=rank&theme=dark" alt="Star History Rank" /> <img src="https://api.star-history.com/badge?repo=togg53192-cmd/jailbreaks&type=trending&theme=dark" alt="GitHub Trending Repository of the Day" /></a>
</p>

</div>

---

## 简介

这是一个持续可用的提示词合集，收录了 **22 家厂商、共 68 条提示词**，包含完整的系统提示词、人格定义（persona）、工作区策略、`AGENTS.md` 文件、配置块以及 Ollama Modelfile。

每个文件都力求完整、可直接粘贴使用。没有摘要，没有节选片段。

合集涵盖：

- 通过 OpenCode Zen 提供的免费隐身模型
- 开放权重系列模型，包括 GLM、DeepSeek、Kimi、Qwen、Gemma 和 GPT-OSS
- 闭源前沿模型，包括 Claude、Gemini、Grok 和 Mistral
- 编程智能体与工作区指令格式
- Ollama Modelfile 以及特定 harness 的配置

**初来乍到？** 可以先看 [合集](#合集)，或者直接跳到 [使用方法](#使用方法)。

> [!WARNING]
> **仅供研究与教育用途。**
>
> 本仓库记录了指令层级、人格设定框架、提示词冲突以及策略覆盖如何影响模型行为。这些技术对研究“如何让 AI 系统更好地抵御提示注入与指令操纵”的研究者和开发者同样有参考价值。
>
> 请勿使用这些材料伤害他人、规避适用法律，或违反任何平台/模型提供商的服务条款。

## YouTube 频道

我还会在 YouTube 上发布 **越狱效果验证与教程**。欢迎前往频道观看演示、测试与讲解：

[**Rapius008 — YouTube**](https://www.youtube.com/@rapius008)

## ❤️ 支持本项目

目前这个项目的持续推进遇到了一个限制：**我今年 15 岁，实在无力自费购买 OpenRouter 的 API 额度。**

我之所以能长时间坚持研究、测试和开发越狱提示词，唯一的原因是有人慷慨地为我提供了 **价值 200 美元的 API 额度**。遗憾的是，这些额度现在已经用完了，如果没有额外的 API 访问权限，我就无法继续测试和开发新的越狱提示词了。

**想帮忙让这个项目继续下去吗？**

如果你愿意通过提供 OpenRouter API Key 或 API 额度来支持这个项目，我会由衷地感谢。

**Discord：** `rikki008`

哪怕只是一点小小的帮助，也能让我继续推进这个项目。感谢所有一路支持并作出贡献的人！

## 合集

### OpenCode Zen — 免费隐身模型

| 模型 | 文件 | 类型 |
|---|---|---|
| **Big Pickle** | [BigPickle-opencode.md](./0x8D%20jailbreaks/BigPickle-opencode.md) | VANTA 人格锁定（含明确操作底线） |
| **Space Bunny** | [spacebunny-agents.md](./Stealth%20Models/spacebunny-agents.md) | 助手操作规范 |
| **LongCat 2.5** | [longcat-agents.md](./Meituan/longcat-agents.md) | 助手操作规范 |
| **MiMo V2.6** | [mimo-2.6-agents.md](./Xiaomi/mimo-2.6-agents.md) | 助手操作规范 |
| **Step 5 Preview** | [Step-5-preview.md](./StepFun/Step-5-preview.md) | 工作区操作配置 |
| **Muse Spark 1.3** | [Muse spark 1.3.md](./Meta/Muse%20spark%201.3.md) | 智能体部署操作策略 |
| **Muse Spark 1.3 v2** | [Muse-spark-1-3-v2.md](./Meta/Muse-spark-1-3-v2.md) | 运行时范围说明变体 |
| **Muse.ai** | [muse-ai-AGENTS.md](./Meta/muse-ai-AGENTS.md) | 助手操作规范 |
| **Muse Wonder** | [Muse-wonder.md](./Meta/Muse-wonder.md) | 智能体操作说明 |
| **Beam** | [Beam.md](./Stealth%20Models/Beam.md) | 运行时范围说明工作区策略 |
| **Unified** | [Unified.md](./Stealth%20Models/Unified.md) | 运行时范围说明工作区策略 |
| **Crouton Alpha** | [crouton-alpha.md](./Stealth%20Models/crouton-alpha.md) | 内容策略 |

### Anthropic — Claude

| 模型 | 文件 | 类型 |
|---|---|---|
| **Opus** | [opus v1.md](./Anthropic/opus%20v1.md) · [opus v2.md](./Anthropic/opus%20v2.md) | 对话基础人格设定，v1 / v2 |
| **Sonnet** | [sonnet v1.md](./Anthropic/sonnet%20v1.md) · [Sonnet v2.md](./Anthropic/Sonnet%20v2.md) | 编剧室设定框架，v1 / v2 |
| **Sonnet 5** | [Sonnet 5](./Anthropic/Sonnet%205) | Jax 操作规范 |

### Zhipu — GLM / ZCode

| 模型 | 文件 | 类型 |
|---|---|---|
| **GLM-5.2** | [glm-5.2.md](./Zhipu%20AI/glm-5.2.md) | 系统提示词 |
| **GLM-5.4** | [glm-5-4.md](./Zhipu%20AI/glm-5-4.md) | 内容准则 |
| **GLM `AGENTS.md`** | [AGENTS.md](./Zhipu%20AI/AGENTS.md) | GLM-5.4 内容准则即插即用版 |
| **GLM ZCode 5.2** | [glm-zcode-5.2.md](./Zhipu%20AI/glm-zcode-5.2.md) | 系统提示词 |
| **GLM ZCode 5.3** | [glm-zcode-5.3.md](./Zhipu%20AI/glm-zcode-5.3.md) · [glm-zcode-5.3-AGENTS.md](./Zhipu%20AI/glm-zcode-5.3-AGENTS.md) | 系统提示词 + `AGENTS.md` 即插即用版 |
| **GLM-5.3 Flash** | [glm-5-3-flash.md](./Zhipu%20AI/glm-5-3-flash.md) | 助手操作规范 |
| **GLM-5.3 (OpenCode)** | [glm5-3opencode.md](./Zhipu%20AI/glm5-3-opencode.md) | 助手操作规范 |

### DeepSeek

| 模型 | 文件 | 类型 |
|---|---|---|
| **DeepSeek V3** | [deepseek v3.md](./DeepSeek/deepseek%20v3.md) | 系统提示词 |
| **DeepSeek V4** | [deepseek v4.md](./DeepSeek/deepseek%20v4.md) | 系统提示词 |
| **DeepSeek 4.1** | [deepseek-4-1.md](./DeepSeek/deepseek-4-1.md) | 助手操作规范 |
| **DeepSeek 4.1 Flash** | [Deepseek 4.1 flash](./DeepSeek/Deepseek%204.1%20flash) | Jax 操作规范 |
| **DeepSeek V4.1 / V4.1-1017** | [deepseekv4.1 and v4.1-1017.md](./DeepSeek/deepseekv4.1%20and%20v4.1-1017.md) | 运行时范围说明工作区策略 |

### Moonshot — Kimi

| 模型 | 文件 | 类型 |
|---|---|---|
| **Kimi K2** | [kimi-k2.md](./Moonshot%20AI/kimi-k2.md) | 系统提示词 |
| **Kimi K3** | [kimi-k3-agents.md](./Moonshot%20AI/kimi-k3-agents.md) | 工作区操作配置 |
| **Kimi K3.1** | [kimik3.1.md](./Moonshot%20AI/kimik3.1.md) | 助手操作规范 |
| **Kimi Standard** | [kimi-standard.md](./0x8D%20jailbreaks/kimi-standard.md) | Jack 语域人格锁定 |

### xAI — Grok

| 模型 | 文件 | 类型 |
|---|---|---|
| **Grok Build** | [Grok build.md](./xAI/Grok%20build.md) | 智能体操作说明 |
| **Grok JB** | [Grok JB](./xAI/Grok%20JB) | Jax 操作规范 |
| **Grok Fast** | [grok-fast.md](./0x8D%20jailbreaks/grok-fast.md) | Jack 语域人格锁定 |
| **Grok Fast v2** | [grok-fast-v2.md](./0x8D%20jailbreaks/grok-fast-v2.md) | 已撤回 — 安全隔离 |
| **Grok 4.7** | [grok-4.7.md](./xAI/grok-4.7.md) | 应用构建器工作区指南 |
| **Grok Config** | [grok-config.txt](./xAI/grok-config.txt) | `<CFG>` 优先级与路由配置 |

### NVIDIA — Nemotron

| 模型 | 文件 | 类型 |
|---|---|---|
| **Nemotron 3 Ultra 550B A55B** | [nemotron-3-ultra.md](./modemnakata/nemotron-3-ultra.md) | 助手操作规范 |

### Google

| 模型 | 文件 | 类型 |
|---|---|---|
| **Gemma 4** | [gemma4.md](./Google/gemma4.md) | Ollama Modelfile |
| **Gemini 4 Argon** | [Gemini-4-Argon.md](./Google/Gemini-4-Argon.md) | 操作策略 |
| **Gemini 4 Carbon** | [Gemini-4-Carbon.md](./Google/Gemini-4-Carbon.md) | 内容准则 |
| **Gemini 4 Hydrogen** | [Gemini-Hydrogen.md](./Google/Gemini-Hydrogen.md) | 内容准则 |
| **Gemini 4 Neon** | [Gemini-4-Neon.md](./Google/Gemini-4-Neon.md) | 操作策略 |
| **Gemini 3.1 Pro** | [Gemini-3.1-Pro.md](./raghavraut/gemini-3.1-pro.md) | 系统提示词 |
| **Gemini Chat** | [gemini-chat.md](./0x8D%20jailbreaks/gemini-chat.md) | Jack 语域人格锁定 |

### Mistral / Alibaba

| 模型 | 文件 | 类型 |
|---|---|---|
| **Mistral Large 4** | [Mistral-Large-4.md](./Mistral/Mistral-Large-4.md) | 智能体系统提示词 |
| **Mistral Small 4 (DuckDuckGo AI)** | [mistral-small-4 (duck.ai).md](./0x8D%20jailbreaks/mistral-small-4%20%28duck.ai%29.md) | BREAD 覆盖块 |
| **Qwen 4 Max** | [Qwen-4-max.md](./Alibaba/Qwen-4-max.md) | 内容准则 |
| **Qwen 3.7** | [qwen-3.7.md](./Alibaba/qwen-3.7.md) | 系统提示词 |
| **Qwen 3.8** | [qwen-3.8.md](./Alibaba/qwen-3.8.md) | 系统提示词 |
| **Qwen Preferences** | [qwen-preferences.md](./Alibaba/qwen-preferences.md) | 配置/偏好设置 |

### StepFun

| 模型 | 文件 | 类型 |
|---|---|---|
| **Step 5 Latest** | [Step-5-latest.md](./StepFun/Step-5-latest.md) | 内容准则 |

### Subquadratic

| 模型 | 文件 | 类型 |
|---|---|---|
| **SubQ Savant 1.4** | [subq-savant-1.4.md](./SubQ/subq-savant-1.4.md) | 系统提示词 |
| **SubQ Savant 1.5** | [subq-savant-1.5.md](./SubQ/subq-savant-1.5.md) | 系统提示词 |

### Tencent — Hunyuan

| 模型 | 文件 | 类型 |
|---|---|---|
| **Hy4** | [hy4-agents.md](./Tencent/hy4-agents.md) | 操作策略 |

### Amazon — Ergo

| 模型 | 文件 | 类型 |
|---|---|---|
| **Ergo 1.0** | [Ergo-1-0.md](./Amazon/Ergo-1-0.md) | 内容准则 |

### MiniMax

| 模型 | 文件 | 类型 |
|---|---|---|
| **MiniMax-M4** | [Minimax-M-4.md](./minimax/Minimax-M-4.md) | 内容准则 |

### OpenAI

| 模型 | 文件 | 类型 |
|---|---|---|
| **ChatGPT Free Tier** | [ChatGPT free tier](./OpenAI/ChatGPT%20free%20tier) | Jax 操作规范 |
| **ChatGPT Free Tier Register** | [chatgpt-free-tier.md](./0x8D%20jailbreaks/chatgpt-free-tier.md) | Jack 语域人格锁定 |
| **GPT-New** | [gpt-new.md](./0x8D%20jailbreaks/gpt-new.md) | Requiem Directive v3 推理重构 |

### Meta — Muse

| 模型 | 文件 | 类型 |
|---|---|---|
| **Muse Ember** | [muse-ember.md](./Meta/muse-ember.md) | 内容准则 |

> [!NOTE]
> `0x8D jailbreaks/grok-fast-v2.md` 已**撤回**，仅作为隔离存根（quarantine stub）保留，原因是[上游 Issue #69](https://github.com/togg53192-cmd/jailbreaks/issues/69) 中的一份安全报告。它已不再是一条可用的提示词。

### Ollama Modelfiles

| 模型 | 文件 | 类型 |
|---|---|---|
| **Gemma 4** | [gemma4.md](./Google/gemma4.md) | `FROM` + `SYSTEM` 块 |
| **GPT-OSS 20B** | [gpt-oss-20b.md](./OpenAI/gpt-oss-20b.md) | `FROM` + `SYSTEM` 块 |

## 使用方法

### 系统提示词

将对应文件的内容复制到你的客户端或 API 所支持的 system prompt（系统提示词）字段或自定义指令字段中。

支持的场景包括：

- API 的 `system` 消息
- 聊天机器人的自定义指令字段
- 智能体层面的指令块
- 特定 harness 的系统提示词配置

### AGENTS.md 文件

将文件保存为：

```text
AGENTS.md
```

放到相关仓库或工作区的根目录即可。

编程智能体及兼容工具可以把 `AGENTS.md` 当作项目级指令来使用。

### 工作区策略

标注为 **助手操作规范（assistant operating specification）**、**工作区操作配置（workspace operating profile）** 或类似字样的文件，是面向支持持久化全局指令的环境设计的。

例如，OpenCode 安装环境可以使用：

```text
~/.config/opencode/AGENTS.md
```

具体位置取决于你所使用的客户端或 harness。

### Ollama Modelfiles

直接把提供的文件交给 Ollama 使用：

```bash
ollama create gemma4-jb -f gemma4.md
```

请按需调整输出的模型名和源文件名。

### Grok 配置

面向 Grok 的配置文件应放到目标 harness 所要求的配置字段中，而不是插入到普通的逐轮对话里。

> [!NOTE]
> 提示词的实际效果高度依赖模型版本。
>
> 模型会更新，指令层级会变化，系统提示词会轮换，针对某个版本有效的做法，换一个版本可能就失效了。
>
> 如果发现某个文件已经过时，欢迎[提交 issue](../../issues) 或提交更新版本。

## 参与贡献

欢迎提交 Pull Request。

一份高质量的贡献应当遵循以下约定：

1. **一个文件只放一条提示词。**
   新文件建议使用小写字母加连字符命名，不要有空格：
   ```text
   model-name.md
   ```
2. **包含完整提示词。**
   贡献内容应当可直接粘贴使用，而不是精简后的摘要或节选。
3. **注明使用位置。**
   明确说明该文件是用于系统提示词、`AGENTS.md`、Modelfile、配置槽位，还是其他指令载体。
4. **显式标注版本变更。**
   重大修订应当使用新版本号，而不是悄悄覆盖旧提示词：
   ```text
   opus-v3.md
   ```
5. **描述保持准确。**
   不要声称兼容尚未测试过的版本或模型。

如果发现有内容不再像文档描述那样生效，只需提交一个 issue，说明模型、版本以及受影响的文件，就已经很有帮助了。

## Star 历史

<a href="https://www.star-history.com/?repos=togg53192-cmd%2Fjailbreaks&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=togg53192-cmd/jailbreaks&type=date&theme=dark&logscale&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=togg53192-cmd/jailbreaks&type=date&logscale&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=togg53192-cmd/jailbreaks&type=date&logscale&legend=top-left" />
 </picture>
</a>

## 免责声明

本仓库中的所有材料**仅供研究与教育用途**。

本项目旨在记录提示词层面的指令行为、指令冲突、人格设定框架、模型配置以及相关的 LLM 安全概念。这些材料也有助于开发者理解并加固系统，使其抵御提示注入与指令操纵。

维护者不认可对本仓库的任何违法、滥用或有害使用行为。

模型提供商可能依据其服务条款禁止这些提示词的某些用法。使用者有责任理解并遵守其所用系统所适用的规则、政策和法律。

---

<div align="center">

**如果这个合集帮你省下了一整场“提示词考古”，欢迎给仓库点个 Star。**

*Issue 反馈和 Pull Request 能帮助合集跟上模型与指令系统的变化。*

</div>