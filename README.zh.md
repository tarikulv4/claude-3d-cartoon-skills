<div align="center">

<img src="assets/hero-banner.png" alt="Claude Viral Cartoon Studio Banner" width="100%" />

# 🎬 Claude Viral Cartoon Studio

### 只需 1 个主题，即可用 Claude（手机或电脑）一键生成爆款 3D 卡通故事视频（1080p 全高清）！

<p align="center">
  🌐 [🇬🇧 English](README.md) &nbsp;|&nbsp; [🇧🇩 বাংলা](README.bn.md) &nbsp;|&nbsp; [🇮🇳 हिन्दी](README.hi.md) &nbsp;|&nbsp; **🇨🇳 中文** &nbsp;|&nbsp; [🇰🇷 한국어](README.ko.md)
</p>

[![Claude Skills](https://img.shields.io/badge/Claude_Skills-包含_2_个技能包-7C3AED?style=for-the-badge&logo=anthropic&logoColor=white)](skills/)
[![Output](https://img.shields.io/badge/输出规格-1920x1080_30fps_MP4-0EA5E9?style=for-the-badge)](assets/preview-wide.jpg)
[![3D Engine](https://img.shields.io/badge/渲染引擎-Three.js_3D-10B981?style=for-the-badge&logo=threedotjs&logoColor=white)](#视频画质与技术规格)
[![Languages](https://img.shields.io/badge/文档语言-5_种语言-F59E0B?style=for-the-badge)](#)
[![License: MIT](https://img.shields.io/badge/许可证-MIT-EC4899?style=for-the-badge)](LICENSE)

**如果这个项目对你有帮助，请点亮右上角的 ⭐ Star 支持一下！**

</div>

---

## 🔥 项目简介

如今 YouTube 和 Instagram 上类似法国爆款频道 **TOI-Histoire** 的 3D 卡通故事视频，短短 7 天就能斩获 **1500万–3900万+ 播放量**。它们具有鲜明的视觉与叙事风格：纯白圆脸、半睁的个性眼睛、深靛蓝粗描边、明亮柔和的 3D 场景、每 1.5 秒一次的快节奏剪辑，以及极具吸引力的*“如果你……”（What if you...）*脑洞剧情。

本仓库提供 **2 个开箱即用的 Claude 技能包（Skills）** + **从零到一完整图文教程**，哪怕**只用手机**也能轻松做到：
1. **输入 1 句话主题，自动产出全套 3D 卡通视频**（10–15 分钟爆款剧本、带情绪标签的分角色配音稿、3 张测试渲染图、封面提示词，以及口型同步的 1080p MP4）。
2. **逆向解析并克隆任意爆款 YouTube 频道的视觉与叙事风格**，生成属于你自己的专属 Claude 技能文件。

> ⚠️ **坚持原创：** 这些技能只学习*视觉风格、镜头节奏与剧本公式*，绝不抄袭他人角色、台词、素材或配音。

---

## 🎨 真实渲染效果预览（Three.js 生成）

| 主角特写镜头 | 双人对话镜头 | 教室全景镜头 |
| :---: | :---: | :---: |
| <img src="assets/preview-closeup.jpg" alt="Close-up Preview" width="100%" /> | <img src="assets/preview-duo.jpg" alt="Duo Preview" width="100%" /> | <img src="assets/preview-wide.jpg" alt="Wide Preview" width="100%" /> |
| 纯白圆脸、半睁眼、深靛蓝描边、柔和景深 | 手势动作、口型同步、道具互动与清晰构图 | 完整 3D Three.js 场景、柔和光影与快节奏切镜 |

---

## 📦 内置 2 个 Claude 技能包（`skills/`）

> **重要提示：** 上传到 Claude 之前请**不要解压 `.zip` 文件**！直接将 `.zip` 发送到 Claude 聊天框即可安装。

| 编号 | 技能文件 | 技能名称 | 核心功能 | 直接下载 |
| :---: | :--- | :--- | :--- | :---: |
| **1** | `cartoon-story-video-skill.zip` | **`cartoon-story-video`** | **全自动 3D 卡通视频生成器。** 输入 1 个主题 → 选择语言 → 自动生成 10–15 分钟剧本（`.docx`）、带情绪标签的 ElevenLabs 分角色配音稿、3 张测试图、ChatGPT 封面提示词，并根据配音渲染口型同步的 1080p MP4！ | [⬇️ 下载技能 1](skills/cartoon-story-video-skill.zip) |
| **2** | `watch-skill.zip` | **`watch`** | **爆款频道风格克隆器。** 上传任意频道的 5 个爆款 MP4 视频 + 字幕长截图 → 自动提取逐镜头预览表、色值、描边粗细、剪辑节奏与剧本结构 → 生成全新的可复用 `style-<name>` 技能！ | [⬇️ 下载技能 2](skills/watch-skill.zip) |

---

## 🚀 从零开始完整教程（手机与电脑通用）

### 第 1 步：开启 Claude 必选设置（关键！）
1. 打开 **Claude App 或网页版** → 进入 **Settings → Capabilities**。
2. 开启 ✅ **`Create and edit files`**（运行技能与渲染视频必需）。
3. 开启 ✅ **`Use the internet while making files`**（安装 Three.js 等 3D 渲染工具必需）。
4. **新建一个对话（New Chat）**（旧对话不会生效）。

### 第 2 步：将两个技能添加到你的 Claude 账号
1. 下载 [`cartoon-story-video-skill.zip`](skills/cartoon-story-video-skill.zip) 和 [`watch-skill.zip`](skills/watch-skill.zip)。
2. 在新对话中点击 **`+`** 直接上传 **`cartoon-story-video-skill.zip`**（无需解压）。
3. 发送指令：`Add this skill to my account.`（把这个技能添加到我的账号）。
4. 弹出技能卡片后点击 **Save Skill**。用同样方法安装 **`watch-skill.zip`**。

### 第 3 步：只用 1 个主题生成你的第一部 3D 卡通视频
1. 打开新对话 → 点击 **`+` → Skills → 选择 `cartoon-story-video`**。
2. 发送任意脑洞主题：
   ```text
   Topic: 如果你每说一次谎，身高就会变矮一点会怎样？
   ```
3. Claude 会先询问视频语言（直接回复 **中文** 或任何你想要的语言）。
4. Claude 会自动完成第 1 轮交付：完整 10–15 分钟剧本（`.docx`）、带 `[excited]` / `[whispers]` / `[laughs]` 情绪标签的分角色配音文本（`.txt`）、3 张风格测试图，以及 ChatGPT 封面提示词与参考图。

### 第 4 步：用 ElevenLabs 生成富有感情的角色配音
1. 复制各角色的 `.txt` 台词，粘贴到 **ElevenLabs → Text to Speech**。
2. 模型务必选择 **Eleven v3 或 v4**（v2 不支持情绪标签演绎）。
3. 下载 MP3，并将文件名改为**对应的角色名**（例如 `Narrator.mp3`、`Luma.mp3`）。

### 第 5 步：上传配音，渲染口型同步 1080p MP4
1. 将所有角色 `.mp3` 文件上传回**同一个 Claude 对话**并发送：
   ```text
   这是所有角色的配音，请根据配音渲染 1 分钟的 3D 卡通视频。
   ```
   *（如果暂时不想配音，直接回复 `no voice` 即可。）*
2. 如需修改某个镜头，只需说明具体秒数和问题，Claude 会只重绘该镜头并保留其余部分不变。

### 第 6 步：用 ChatGPT 30 秒生成爆款封面
按顺序将 Claude 给出的参考图上传至 **ChatGPT**，粘贴 **Thumbnail Prompt 1**，30 秒即可获得风格完全一致的高点击率封面！

---

## 🔍 进阶：用 `watch-skill.zip` 克隆任意其他爆款频道
下载目标频道最火的 5 个 MP4 视频和字幕长截图，启用 `watch` 技能上传，并配合 [`prompts/ALL_PROMPTS.md`](prompts/ALL_PROMPTS.md) 中的提示词，即可为恐怖、科普、动漫等任意赛道打造专属技能包。

---

## ⚙️ 视频画质与技术规格

| 参数 | 规格说明 |
| :--- | :--- |
| **分辨率与帧率** | `1920 × 1080`（16:9 全高清），`30 FPS` MP4 |
| **3D 渲染引擎** | **Three.js**（渲染 1 分钟视频仅需 15–30 分钟，远快于 Blender） |
| **动画细节** | 音频口型同步、自然眨眼、手势动作、镜头推拉、约 1.5 秒快节奏切镜 |
| **支持语言** | 中文、English、বাংলা、हिन्दी、한국어 等全球语言 |

---

## ⭐ 致谢
- 核心工作流灵感来源于 **Unseen Tech**（*"How to Clone ANY Viral Video on Mobile"*）。
