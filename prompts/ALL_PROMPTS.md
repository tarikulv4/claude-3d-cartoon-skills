# 📋 Complete Copy-Paste Prompt Library (Claude, Gemini & ChatGPT)

> Replace the **bold** parts with your own topic, hero, language, or scene details. Keep the rest identical.

---

## 🟣 Part A: Using `cartoon-story-video` Skill (Quick Start)

### 1. Start a New Video from 1 Topic
*(Open a New Chat → `+` → Skills → select `cartoon-story-video`)*
```text
Topic: What if you shrank a little every time you told a lie?
```

### 2. Get Only 1-Minute Demo Voice Lines (Optional)
```text
For a demo, I only want the first 1 minute of the video right now. Give me voice lines for only that part with emotion tags like [excited], [whispers], [nervous], [laughs], one separate file per character.
```

### 3. Render 1-Minute Video Synced to ElevenLabs MP3s
*(Attach the character MP3 files named exactly after each character)*
```text
Here are all the character voices. Now render the 1-minute demo video synced to these voices.
```

### 4. Fix Only One Shot Without Regenerating the Whole Video
```text
The video looks great. There is one mistake: at 0:56, when the hero pours water, the bucket hides behind the orange bag. The bucket must be clearly visible and water should pour from it onto both bags. Re-render only that shot and keep the rest of the video identical. Give me the complete updated MP4.
```

---

## 👁️ Part B: Cloning ANY Viral Channel Using `watch` Skill (Claude)

### 1. Check & Install 3D Tools (First-Time Setup)
*(Enable Settings → Capabilities → `Create and edit files` + `Use the internet while making files`, then open a New Chat)*
```text
I want to create 3D cartoon videos. First, install all required 3D tools such as Three.js and Blender. Test that everything works and tell me which one is best and fastest for a 1-minute video. Use that tool for the rest of this chat.
```

### 2. Analyze Target Channel Style (Attach 5 Viral MP4s + 2 Full Transcript Screenshots)
```text
These are 5 full videos from a YouTube channel and full transcript screenshots of 2 videos. This is not my channel; I want to learn its style. First analyze the visual look: characters, eyes, outline color and thickness, lighting, 3D background, camera, and cuts. Then read the full transcripts and analyze the scripting style: hook, what happens every 2 minutes, line length, jokes, dialogue, emotional beat, twist, and ending. Explain how a 10 to 15 minute script is structured. Do not generate a video yet.
```

### 3. Write an Original 10–15 Minute Script
```text
Perfect. Now write a complete 10 to 15 minute script in this exact scripting style. Topic: What if you could choose your own speed every day? Make the story, jokes, and lines 100% original—do not copy any line from the channel. Hero: a girl with a round white face, short blue curly hair, round glasses, and a yellow raincoat. Write in easy English (or Bengali / Hindi / Chinese / Korean), and do not tie it to any single country. Include time, line, and visual for every scene. Give the full script in a file and only a short summary in chat.
```

### 4. Render 3 Test Photos & Auto-Compare
```text
The script is great. Before making the video, generate 3 test photos with Three.js: a close-up of Luma in Scene 1, a wide classroom shot in Scene 2, and Luma & Obi together in Scene 5. Match the channel look: round white face, half-closed eyes, dark indigo outline, soft lighting, 3D background without outlines. Compare your renders side-by-side with the channel frames, fix anything that differs, and send the final photos.
```

### 5. Render 1-Minute Full HD Video
```text
The look is perfect, keep it. Now make a 1-minute 16:9 Full HD video of Scenes 1 to 5. Keep cuts fast like the channel (every 1.5 seconds). Alternate wide, medium, and close-up shots with slow camera push-ins. Animate character motion, eye blinks, lip movement while speaking, and hand gestures. Add light sound effects; I will add voice later. Inspect every shot yourself, fix mistakes, and give the final MP4.
```

### 6. Save Everything as a Reusable Skill File
```text
The video is perfect. Now package everything learned in this chat into a reusable skill file: character look, outlines, eyes, lighting, 3D background, camera, cuts, movement, sound, and the complete 10–15 minute script formula. Include the rendering code and all mistakes fixed so they never happen again. Next time I will only give a topic, and the skill should first ask which language I want, then create a brand-new story, new characters, full script, per-character ElevenLabs voice lines with emotion tags, test photos, ChatGPT thumbnail prompt with reference images, and the final video. Test the skill once and give me the file.
```

---

## 🎨 Part C: ChatGPT Viral Thumbnail Prompt
*(Attach the reference images from Claude in the exact order listed)*
```text
Generate only PROMPT 1 image. [Paste the full text of Claude's "Thumbnail prompts" file right after this sentence]
```

---

## 🔵 Part D: Fast Prototyping in Gemini (Using YouTube Links Only)

### 1. Analyze 5 YouTube Links Directly
```text
Build everything with Three.js since I am working on mobile. Here are 5 videos from a YouTube channel (not mine—I want to learn its style). Analyze the visual look (characters, eyes, outline color/thickness, 3D background, lighting, camera, cuts) and the scripting style (hook, line length, numbers, jokes, dialogue, twist). Explain how a 10–15 minute script is built. Do not make a video yet. [Paste 5 YouTube links here]
```

### 2. Live Preview 3 Test Photos + 1-Minute Video with Save Button
```text
Now create a 1-minute 16:9 video of Scene 1 in Three.js live preview. Fast cuts every 1.5–2 seconds (close-up, wide, top-down). Animate characters, eye blinks, lip movement, and subtle sound effects. Add a Play button and a Save Video button so I can download the video on my phone.
```
