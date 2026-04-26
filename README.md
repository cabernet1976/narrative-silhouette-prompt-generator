# Narrative Silhouette Prompt Generator

> 一键将简单概念转化为**双重曝光剪影叙事海报 (Double Exposure Silhouette)** 的工业级提示词生成引擎。

这是一个结构化的提示词工作流/Agent 模板，可直接用于 ChatGPT、Claude，或在 Coze、Dify 等平台创建自动化出图 Agent。生成的提示词可无缝接入 Midjourney、Stable Diffusion 和 GPT-Image-2 等绘画模型。

## 🌟 核心视觉概念
这种极具张力的画风由以下视觉语言组成：
* **Double Exposure**（双重曝光）
* **Silhouette Composition**（剪影构图）
* **Narrative Collage Illustration**（叙事拼贴插画）
* **Cinematic Poster Style**（电影海报风）

一句话总结：**“用一个巨大的剪影，承载一个完整的世界。”**

## 🚀 如何使用 (How to use)

### 玩法一：直接对话
复制本仓库中的 `SYSTEM_PROMPT.txt`，将其作为 System Prompt (系统提示词) 喂给 ChatGPT 或 Claude。
然后直接对它说出一个概念，例如：
* `西游记`
* `一个孤独的宇航员`
* `2026年世界杯开幕式`

它会主动与你互动，并直接输出3套专业画图指令。

### 玩法二：搭建专属 AI 绘画助手
在 Coze / Dify / FastGPT 中创建一个 Bot：
1. 将 `SKILL.md` 的内容填入 Bot 的“人设与回复逻辑”中。
2. 连接画图插件（如 DALL-E 3 或 Midjourney）。
3. 用户输入词语，Bot 生成提示词后直接调用画图插件输出成品图片。

## 🛡️ 防崩盘特性
本系统在底层的英文 Prompt 中注入了强制约束：
`clean silhouette edges, distinct contrast between internal world and background, no messy blending, clear subject separation`
这能有效防止 AI 绘画模型将“剪影主体”和“内嵌世界”胡乱融合，确保画面的视觉主次绝对清晰。

## 📁 仓库结构
* `SKILL.md` - 带有结构化逻辑的原始技能定义文档（适合二次开发）。
* `SYSTEM_PROMPT.txt` - 纯净版的系统提示词（直接复制使用）。
* `examples/` - 包含《三体》和《城市足球联赛》的生成案例。

## 📄 许可协议 (License)
本项目采用 [MIT License](LICENSE) 协议，欢迎自由探索与魔改！
