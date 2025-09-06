# 📘 User Guide – Nullpk Content Automation

Welcome to the **Nullpk Content Automation** User Guide.  
This document explains how to use the tool step by step to generate fully automated AI content.

---

## 🚀 Getting Started

Before using the tool, make sure you have completed the **[Installation Guide](./INSTALLATION.md)**.

Run the application with:

```bash
python main.py
```

You will see the **Nullpk Content Automation GUI**.

---

## 🏠 Main Interface Overview

The GUI has the following key sections:

1. **Topic/Keyword Input** → Enter your video topic or niche keyword  
2. **Persona & Voice Selection** → Choose the personality and AI voice style  
3. **Pipeline Controls** → Start, Pause, Resume, or Cancel the automation  
4. **Logs/Progress Window** → Real-time status of each step  
5. **Settings Panel** → Configure API keys, output format, captions, etc.  

---

## 📂 Workflow Steps

The pipeline runs in **one click**, but here’s how each stage works:

### 1️⃣ Research & Metadata
- Uses **Google Gemini** for topic research  
- Generates **SEO metadata** (title, tags, description)  
- Saves results into a `research.json` file  

### 2️⃣ Script Generation
- AI writes a **video/podcast-style script**  
- Fact-checking mode available  
- Script saved in `script.txt`  

### 3️⃣ Text-to-Speech (TTS)
- Converts script into natural AI voice  
- Supports **ElevenLabs, OpenAI, or local TTS**  
- Output saved as `voiceover.wav`  

### 4️⃣ Video Generation
- Uses **WaveSpeed AI** for visuals  
- Automatically merges TTS audio with video  
- Exports to `output.mp4`  

### 5️⃣ Captions & Subtitles
- Generates subtitles with **Whisper**  
- Saves `.srt` and burned-in captions  

### 6️⃣ Auto Upload
- Uploads final video directly to:  
  - **YouTube** (via OAuth)  
  - **Facebook Pages** (via access token)  

---

## ⚙️ Settings

In the **Settings Panel**, you can configure:

- **Output resolution**: 480p, 720p, 1080p  
- **Voice style**: Male/Female, energetic, calm, formal  
- **Persona**: Customize narrator identity  
- **Upload options**: Auto-upload or save locally  
- **API keys**: Update credentials easily  

---

## 📝 Example Workflow

1. Open the app: `python main.py`  
2. Enter keyword: `Top 10 Tech Gadgets 2025`  
3. Select voice: `Energetic Male`  
4. Click **Start Pipeline**  
5. Wait while the tool:  
   - Researches topic  
   - Writes script  
   - Generates TTS voiceover  
   - Creates AI video  
   - Adds captions  
   - Uploads to YouTube  

✅ Final result: **A ready-to-publish YouTube video** in just a few minutes.

---

## 🆘 Troubleshooting During Use

- **No audio in video** → Check TTS API key or regenerate voiceover  
- **Video not rendering** → Ensure FFmpeg is installed & in PATH  
- **Upload failed** → Re-authenticate YouTube/Facebook OAuth  
- **Pipeline stuck** → Restart app and clear `temp/` folder  

---

## 📚 Additional Resources

- [Installation Guide](./INSTALLATION.md)  
- [FAQ](./FAQ.md)  
- [Troubleshooting](./TROUBLESHOOTING.md)  

---

💡 Tip: Experiment with different **personas, voices, and formats** to create unique content styles.
