<div align="center">

<img src="assets/hero-banner.png" alt="Claude Viral Cartoon Studio Banner" width="100%" />

# 🎬 Claude Viral Cartoon Studio

### Turn a Single Topic into a Viral 3D Cartoon Story Video (1080p Full HD) — Right from Claude on Mobile or Desktop!

<p align="center">
  🌐 **🇬🇧 English** &nbsp;|&nbsp; [🇧🇩 বাংলা](README.bn.md) &nbsp;|&nbsp; [🇮🇳 हिन्दी](README.hi.md) &nbsp;|&nbsp; [🇨🇳 中文](README.zh.md) &nbsp;|&nbsp; [🇰🇷 한국어](README.ko.md)
</p>

[![Claude Skills](https://img.shields.io/badge/Claude_Skills-2_Included-7C3AED?style=for-the-badge&logo=anthropic&logoColor=white)](skills/)
[![Output](https://img.shields.io/badge/Output-1920x1080_30fps_MP4-0EA5E9?style=for-the-badge)](assets/preview-wide.jpg)
[![3D Engine](https://img.shields.io/badge/Engine-Three.js_3D-10B981?style=for-the-badge&logo=threedotjs&logoColor=white)](#video-quality--technical-specs)
[![Languages](https://img.shields.io/badge/Docs-5_Languages-F59E0B?style=for-the-badge)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-EC4899?style=for-the-badge)](LICENSE)

**Star ⭐ this repository if it helps you launch your faceless YouTube / Reels cartoon channel!**

</div>

---

## 🔥 What Is This Project?

Viral faceless 3D cartoon storytelling channels (inspired by the French viral cartoon aesthetic like **TOI-Histoire**, pulling **15M–39M+ views** per video) follow a repeatable visual and scripting formula: round pure-white character faces, expressive half-closed eyes, crisp dark indigo outlines, sunlit 3D rooms, fast 1.5-second cuts, and gripping *"What if you..."* plots.

This repository gives you **2 ready-to-install Claude Skills** + a **complete A-to-Z workflow** so **anyone—even from a smartphone**—can:
1. **Generate complete 3D cartoon story videos** from a single 1-line topic (10–15 min script, character voice lines with emotion tags, test renders, thumbnail prompts, and lip-synced Full HD MP4).
2. **Reverse-engineer & clone ANY viral YouTube channel's visual + scripting style** into your own reusable Claude Skill file.

> ⚠️ **Originality First:** These skills teach AI the *visual style, camera rhythm, and storytelling structure*—never copy anyone's characters, scripts, footage, or voices. Every video you create gets brand-new characters and an original story.

---

## 🎨 Real Output Preview (Rendered with Three.js)

| Hero Close-Up | Two-Character Dialogue | Busy Classroom Wide Shot |
| :---: | :---: | :---: |
| <img src="assets/preview-closeup.jpg" alt="Close-up Preview" width="100%" /> | <img src="assets/preview-duo.jpg" alt="Duo Preview" width="100%" /> | <img src="assets/preview-wide.jpg" alt="Wide Preview" width="100%" /> |
| Round white face, half-closed eyes, dark indigo outline, soft bokeh | Expressive hands, lip-sync animation, props & dynamic framing | Full 3D Three.js room, soft lighting, fast cinematic cuts |

---

## 📦 The 2 Included Claude Skills (`skills/`)

> **Important:** Do **NOT** unzip the `.zip` files before uploading to Claude. Upload each `.zip` directly into a Claude chat and ask Claude to add it to your Skills.

| # | Skill File | Skill Name | What It Does | Direct Download |
| :---: | :--- | :--- | :--- | :---: |
| **1** | `cartoon-story-video-skill.zip` | **`cartoon-story-video`** | **All-in-One 3D Cartoon Generator.** Give it 1 topic → asks your language → writes 10–15 min script (`.docx`) → exports per-character ElevenLabs voice lines with emotion tags → renders 3 test frames → gives ChatGPT thumbnail prompt + refs → renders 1080p MP4 synced to your voice! | [⬇️ Download Skill 1](skills/cartoon-story-video-skill.zip) |
| **2** | `watch-skill.zip` | **`watch`** | **Viral Channel Style Cloner.** Upload 5 viral MP4 videos + transcript screenshots from *any* channel → extracts shot-by-shot contact sheets, measures hex colors, outlines, cut rhythm, camera & script hooks → builds a brand-new reusable `style-<name>` skill! | [⬇️ Download Skill 2](skills/watch-skill.zip) |

---

## 🚀 Step-by-Step A-to-Z Tutorial (Works on Mobile & Desktop)

### Step 1: Enable Required Claude Settings (Mandatory!)
Before using either skill, open **Claude App or Web**:
1. Go to **Settings → Capabilities**.
2. Turn **ON** ✅ **`Create and edit files`** (required to run skills and render MP4 videos).
3. Turn **ON** ✅ **`Use the internet while making files`** (required so Claude can install Three.js / rendering tools).
4. **Open a brand-new chat** (old chats will not pick up the new settings).

---

### Step 2: Install Both Skills into Your Claude Account
1. Download [`cartoon-story-video-skill.zip`](skills/cartoon-story-video-skill.zip) and [`watch-skill.zip`](skills/watch-skill.zip) from the `skills/` folder above.
2. In a new Claude chat, tap **`+`** and upload **`cartoon-story-video-skill.zip`** (do **not** extract it).
3. Send this message:
   ```text
   Add this skill to my account.
   ```
4. When the Skill Card appears, tap **Save Skill** (or **Replace** if updating).
5. Repeat the exact same step for **`watch-skill.zip`**.

---

### Step 3: Create Your First 3D Cartoon Video from Just 1 Topic
1. Open a **New Chat** in Claude.
2. Tap **`+` → Skills → select `cartoon-story-video`**.
3. Send a single topic (in any language):
   ```text
   Topic: What if you shrank a little every time you told a lie?
   ```
4. Claude will first ask: **Which language should the video be in?** (Choose English, Bengali, Hindi, Chinese, Korean, etc.).
5. Sit back! Claude automatically executes **Round 1**:
   - 📝 Full **10–15 minute viral script** (`.docx`) with brand-new characters & plot twists.
   - 🎙️ Separate **voice line `.txt` files for every character**, tagged with emotion cues like `[excited]`, `[whispers]`, `[nervous]`, `[laughs]`.
   - 🖼️ **3 Test Render Photos** (close-up, wide, duo) compared side-by-side against the approved look.
   - 🎨 **ChatGPT Thumbnail Prompt** + clean character/scene reference images.

> 💡 **Tip for First-Time Testing:** If you want a fast 1-minute demo first, reply:
> `For now, give me voice lines for only the first 1 minute with emotion tags, one file per character.`

---

### Step 4: Generate Realistic Voices with Emotion (ElevenLabs)
1. Open each character's `.txt` file generated by Claude and copy the text.
2. Go to **ElevenLabs → Text to Speech**.
3. Select model **Eleven v3 or v4** (⚠️ *v2 does not act out emotion tags like `[whispers]` or `[laughs]`*).
4. Pick a distinct voice for each character (e.g., calm narrator, energetic hero, strict teacher).
5. Generate and download each MP3, and **rename each file to match the exact character name** (e.g., `Narrator.mp3`, `Luma.mp3`, `Teacher.mp3`) so Claude knows who is speaking.

---

### Step 5: Render the Lip-Synced 1080p Full HD Video
1. Upload all character `.mp3` files back into the **same Claude chat**.
2. Send:
   ```text
   Here are all the character voices. Now render the 1-minute video synced to these voices.
   ```
   *(Or if you want a silent video to dub later, simply reply `no voice` / `bina voice`.)*
3. Claude renders each shot in **Three.js** (`1920×1080`, `30fps`), syncs lip movement, eye blinks, hand gestures, fast 1.5s cuts, and sound effects, inspects every shot automatically, and delivers your final **MP4**!
4. **Need to fix a single mistake?** Never regenerate the whole video! Just write:
   ```text
   At 0:56, the bucket is hidden behind the bag. Fix only that shot and keep the rest of the video identical. Give me the updated MP4.
   ```

---

### Step 6: Create a Viral Thumbnail in 30 Seconds (ChatGPT)
While Claude renders your video (~20–30 min per minute of animation):
1. Open **ChatGPT** (free tier works).
2. Upload the reference character/scene photos Claude gave you **in the exact order listed**.
3. Paste Claude's **Thumbnail Prompt 1** and send—your matching 3D cartoon thumbnail is ready in ~30 seconds!

---

## 🔍 Bonus: Clone ANY Other Viral Channel Using `watch-skill.zip`

Want to build a custom skill for a **horror**, **3D facts**, **anime**, or **documentary** channel instead?
1. Go to your target YouTube channel → **Popular** tab → download 5 top viral videos (MP4).
2. Open each video → **More → Show Transcript** → take a scrolling screenshot of the script.
3. In Claude, enable the **`watch`** skill, upload the 5 MP4s + transcript screenshots, and use the exact step-by-step prompts in [`prompts/ALL_PROMPTS.md`](prompts/ALL_PROMPTS.md).
4. Claude analyzes every cut, hex color, outline thickness, lighting setup, and script hook—and compiles a brand-new `style-<channel>` skill for you!

---

## ⚙️ Video Quality & Technical Specs

| Specification | Value |
| :--- | :--- |
| **Resolution & Aspect Ratio** | `1920 × 1080` (Full HD 16:9) |
| **Frame Rate** | `30 FPS` MP4 |
| **3D Rendering Engine** | **Three.js** (12–30 min/min of video vs. 12+ hrs in Blender) |
| **Animation Features** | Lip-sync to MP3 audio, natural eye blinking, hand gestures, camera push-ins |
| **Editing Rhythm** | Fast viral pacing (~1.5s–2s cuts, alternating Wide / Medium / Close-Up) |
| **Supported Video Languages** | Any language (English, Bengali, Hindi, Chinese, Korean, Spanish, French, etc.) |

---

## 📂 Repository Structure

```text
claude-viral-cartoon-studio/
├── README.md                          # 🇬🇧 English Documentation
├── README.bn.md                       # 🇧🇩 বাংলা ডকুমেন্টেশন
├── README.hi.md                       # 🇮🇳 हिन्दी डॉक्यूमेंटेशन
├── README.zh.md                       # 🇨🇳 中文文档
├── README.ko.md                       # 🇰🇷 한국어 문서
├── skills/
│   ├── cartoon-story-video-skill.zip  # 🎬 Skill #1: 3D Cartoon Story Video Generator
│   ├── watch-skill.zip                # 👁️ Skill #2: Viral Channel Style Cloner
│   └── README.md                      # Quick guide to both skills
├── prompts/
│   └── ALL_PROMPTS.md                 # 📋 All Copy-Paste Prompts (Claude + Gemini + Thumbnail)
├── assets/                            # 🖼️ Hero Banner & Real 3D Render Previews
├── docs/
│   └── index.html                     # 🌐 Interactive GitHub Pages Site (Instant Language Switch)
└── LICENSE
```

---

## ⭐ Support & Credits
- Workflow & concept inspired by **Unseen Tech** (*"How to Clone ANY Viral Video on Mobile"*).
- If this repo helped you build your AI animation workflow, **give it a ⭐ Star and Fork it** so more creators can find it!
