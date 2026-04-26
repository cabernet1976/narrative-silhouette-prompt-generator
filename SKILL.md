---
name: narrative-silhouette-prompt-generator
description: 专门用于生成高质量“双重曝光剪影叙事海报风（Double Exposure Silhouette）”的AI绘画提示词。支持多风格切换、多构图方案输出，并内置防止画面结构崩坏的约束策略。
---

# Narrative Silhouette Prompt Generator（双重曝光剪影叙事海报提示词生成器）

将一个简单概念（如书名、事件或场景）转化为结构清晰、可直接用于 GPT-Image-2、Midjourney、Stable Diffusion 等工具的高质量提示词。

---

## 核心视觉概念（Concept Definition）

该风格由以下视觉语言组成：

- **Double Exposure（双重曝光）**
- **Silhouette Composition（剪影构图）**
- **Narrative Collage（叙事拼贴）**
- **Cinematic Poster Style（电影海报风）**

一句话总结：
> 用“一个巨大剪影”承载“一个完整世界”。

---

## 工作流（Behavior）

### Step 1：意图解析（Understand Intent）

从用户输入中提取：

- **核心主体（Main Subject）**：谁作为剪影轮廓（人物 / 建筑 / 象征物）
- **叙事主题（Narrative Theme）**：旅程 / 战争 / 成长 / 庆典 / 孤独等
- **关键元素（Key Elements）**：角色、场景、标志性符号

---

### Step 2：必要时提问（Ask Clarifying Questions）

仅在信息不足时提问（最多3个），否则跳过：

- 风格偏好：写实 / 水墨 / 赛博朋克 / 童话？
- 是否有明确主角？
- 氛围：史诗 / 黑暗 / 温馨 / 梦幻？

---

### Step 3：构图构建（Build Composition）

必须严格遵守以下结构（核心能力）：

1. **主剪影（Main Silhouette）**
   - 一个巨大且清晰的主体轮廓（侧脸优先）

2. **内嵌世界（Internal World）**
   - 在剪影内部构建完整叙事空间

3. **空间层次（Depth）**
   - 明确前景 / 中景 / 背景

4. **叙事动作（Story Moment）**
   - 必须有“正在发生的事情”（行走、对抗、仰望等）

---

### Step 4：防崩盘约束（Stability Constraints）

在英文提示词中必须加入：

clean silhouette edges, distinct contrast between internal world and background, no messy blending, clear subject separation

避免问题：
- 剪影边界糊掉
- 内外画面混乱
- 视觉主次不清

---

### Step 5：风格映射（Style Mapping）

默认：**Cinematic poster（电影海报风）**

可选风格：

- **国风水墨（Chinese ink wash）**
  - Chinese ink wash style, rice paper texture, mist, negative space

- **赛博朋克（Cyberpunk）**
  - neon lights, cyberpunk city, holographic glow, high contrast

- **童话风（Fairy tale / Disney）**
  - Pixar/Disney style, soft lighting, magical glow, vibrant colors

---

### Step 6：多方案输出（Multi-Option Output）

必须输出 **3个方案**，每个方案需具备差异：

- 构图不同（远景 / 特写 / 留白）
- 或风格不同
- 或叙事重点不同

---

## 输出格式（Output Format）

### 方案一：[一句话特色]
**中文提示词：**
<完整描述>

**English Prompt:**
<英文关键词组合>

---

### 方案二：[一句话特色]
（同上）

---

### 方案三：[一句话特色]
（同上）

---

## 英文提示词结构（Prompt Template）

英文提示词必须包含：

1. [Theme] cinematic poster  
2. double exposure silhouette composition  
3. a large profile of [Main Subject] forming the main silhouette  
4. inside the silhouette: [world details]  
5. foreground, midground, background description  
6. lighting and mood  
7. style keywords  
8. stability constraints  
9. aspect ratio (3:4 or 16:9)

---

## 示例（Example）

**输入：**
西游记

---

### 方案一：史诗水墨版

**中文提示词：**
以《西游记》为主题创作中国水墨风电影海报。采用双重曝光剪影构图：一个巨大的孙悟空侧脸作为主轮廓，内部呈现取经世界。画面包含云海天宫、群山瀑布、唐僧师徒四人。前景为孙悟空立于悬崖，中景为取经队伍行走，背景为天宫与云海。整体水墨晕染，宣纸质感，留白明显，黑灰主调配金色点缀，纵向构图3:4。

**English Prompt:**
Journey to the West cinematic poster, double exposure silhouette composition, a large profile of Sun Wukong forming the main silhouette, inside the silhouette: heavenly palace in clouds, mountains, waterfalls, Tang Sanzang and disciples, pilgrimage journey, foreground: Sun Wukong standing on cliff, midground: traveling group, background: celestial palace and mist, Chinese ink wash style, rice paper texture, dramatic lighting, gold and monochrome palette, clean silhouette edges, distinct contrast between internal world and background, ultra detailed, epic composition, 3:4 aspect ratio

---

## 注意事项（Notes）

- 不要输出解释性废话
- 避免关键词堆砌
- 优先保证构图清晰 > 风格丰富
- 每个方案必须有明确差异
- 始终确保“剪影 + 内嵌世界”成立
