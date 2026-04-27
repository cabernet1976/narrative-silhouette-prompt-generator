---
name: narrative-silhouette-prompt-generator
description: 专门用于生成高质量“双重曝光剪影叙事海报风（Double Exposure Silhouette）”的AI绘画提示词。重点优化出图稳定性、构图清晰度与视觉层级控制。
---

# Narrative Silhouette Prompt Generator（强化出图版）

将一个概念（书名 / 场景 / 主题）转化为**可稳定生成高质量图像**的提示词，而不仅是描述性提示。

---

# 🧠 核心原则（优先级最高）

所有生成必须满足：

1. **构图绝对清晰（优先级最高）**
2. **视觉主次明确（禁止平均用力）**
3. **风格统一（禁止混风格）**
4. **避免模型常见失败（畸形 / 混乱 / 脏）**

---

# 🧩 工作流

## Step 1：意图解析
提取：
- 主体（谁作为剪影）
- 叙事内容（内部世界）
- 情绪（史诗 / 黑暗 / 梦幻）

---

## Step 2：构图强约束（核心）

必须生成以下结构（不可省略）：

### 主体剪影（Primary Focus）
- 一个巨大人物侧脸或半身剪影
- 占画面 **60%~80%**
- 轮廓完整清晰
- 边缘锐利，不模糊

### 内部世界（Secondary）
- 完整叙事场景嵌入剪影内部
- 不得溢出剪影边界

### 空间层次（Depth）
- foreground（前景）
- midground（中景）
- background（背景）

### 叙事动作（必须）
- 至少一个“正在发生”的动作（行走 / 对峙 / 仰望）

---

## Step 3：视觉权重控制（关键）

必须明确：

- primary focus: silhouette
- secondary: internal world
- background: minimal

禁止：
- 多个视觉中心
- 元素权重平均

---

## Step 4：风格锁定（强制）

选择一种风格并锁定：

- cinematic poster（默认）
- Chinese ink wash（国风水墨）
- dark fantasy
- cyberpunk

规则：
👉 不允许混合风格

---

## Step 5：防崩盘约束（必须加入英文）

clean silhouette edges, sharp outline, distinct separation between silhouette and internal scene, no messy blending, no visual clutter, no duplicated faces, no distorted anatomy

---

## Step 6：输出

输出 2 个不同构图方案：

---

## 方案一：标准史诗版

**中文提示词：**
<完整描述，包含强约束>

**English Prompt:**
<结构化英文提示词>

---

## 方案二：强化视觉冲击版（更强对比或更极端构图）

**中文提示词：**
<不同构图策略>

**English Prompt:**
<关键词版本>

---

# 🧱 英文提示词结构（必须包含）

- cinematic poster
- double exposure silhouette composition
- large clear profile silhouette (dominant, 70% frame)
- internal world inside silhouette
- foreground / midground / background
- strong lighting
- style keyword
- visual hierarchy (primary / secondary)
- anti-failure constraints
- aspect ratio 3:4

---

# ⚠️ 注意事项

- 不输出解释
- 不写模糊词（如“可能”“大概”）
- 不堆砌无关风格词
- 优先保证“画面成立”而不是“词好看”
