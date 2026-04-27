# Narrative Silhouette Prompt Generator (强化出图版)

> 一键将简单概念转化为**双重曝光剪影叙事海报 (Double Exposure Silhouette)** 的工业级提示词生成引擎。

这是一个结构化的提示词工作流/Agent 模板，重点优化了**出图稳定性**、**构图清晰度**与**视觉层级控制**。可直接用于 ChatGPT、Claude，或在 Coze、Dify 等平台创建自动化出图 Agent。生成的提示词可无缝接入 Midjourney、Stable Diffusion 和 GPT-Image-2 等绘画模型。

## 🌟 核心原则
1. **构图绝对清晰**：主体剪影占画面 60%~80%。
2. **视觉主次明确**：严格区分主体剪影与内部世界。
3. **风格锁定**：禁止混合风格，确保画面统一。
4. **防崩盘约束**：内置防畸形与防混乱的英文负面约束。

## 🚀 如何使用 (How to use)

### 玩法一：直接对话
复制本仓库中的 `SYSTEM_PROMPT.txt`，将其作为 System Prompt (系统提示词) 喂给 ChatGPT 或 Claude。
然后直接对它说出一个概念，例如：
* `西游记`
* `一个孤独的宇航员`
* `2026年世界杯开幕式`

它会直接输出 2 套专业画图指令。

### 玩法二：搭建专属 AI 绘画助手
在 Coze / Dify / FastGPT 中创建一个 Bot：
1. 将 `SKILL.md` 的内容填入 Bot 的“人设与回复逻辑”中。
2. 连接画图插件（如 DALL-E 3 或 Midjourney）。
3. 用户输入词语，Bot 生成提示词后直接调用画图插件输出成品图片。

## 🛡️ 防崩盘特性
本系统在底层的英文 Prompt 中注入了强制约束：
`clean silhouette edges, sharp outline, distinct separation between silhouette and internal scene, no messy blending, no visual clutter, no duplicated faces, no distorted anatomy`
这能有效防止 AI 绘画模型出现边缘模糊、元素溢出或肢体畸形等常见问题。

## 📁 仓库结构
* `SKILL.md` - 强化出图版的技能定义文档（适合二次开发）。
* `SYSTEM_PROMPT.txt` - 纯净版的系统提示词（直接复制使用）。
* `examples/` - 包含生成案例。

## 📄 许可协议 (License)
本项目采用 [MIT License](LICENSE) 协议，欢迎自由探索与魔改！
