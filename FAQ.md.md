# ❓ FAQ – Nullpk Content Automation

This FAQ answers the most common questions about **Nullpk Content Automation**.

---

## 🔧 Installation & Setup

### 1. What Python version do I need?
You need **Python 3.10 or higher**. Python 3.11 is recommended.

### 2. FFmpeg is not recognized. What should I do?
- Make sure FFmpeg is installed.  
- Add it to your **System PATH**.  
- Run `ffmpeg -version` in terminal to confirm.  

### 3. Do I need all API keys to use the tool?
No. You can start with just **Gemini (script writing)** and **TTS (voiceover)**.  
For full automation (video + uploads), you’ll need **WaveSpeed AI, YouTube, and Facebook** credentials too.

---

## 🛠 Usage

### 4. Can I run the tool without the GUI?
Yes. You can extend the code to run in **headless mode** using CLI commands (future update planned).

### 5. Where are generated files stored?
- Scripts → `output/script.txt`  
- Voiceovers → `output/voiceover.wav`  
- Subtitles → `output/captions.srt`  
- Final Videos → `output/final/`  

### 6. Can I use my own video clips or images?
Yes. Place your assets in the `assets/` folder and configure them in **Settings** before running.

---

## 🎙️ AI Voices & Video

### 7. Which TTS engines are supported?
- **ElevenLabs** (recommended)  
- **OpenAI TTS**  
- **Local whisper/pyttsx3 fallback**  

### 8. Which video models are supported?
Currently: **WaveSpeed AI (WAN 2.2 Ultra-Fast)**.  
Support for more models will be added in updates.

### 9. Does it support captions?
Yes. Subtitles are auto-generated via **Whisper** and exported as `.srt` + burned-in captions.

---

## 🌐 Uploads & Platforms

### 10. How do I upload directly to YouTube?
- Enable **YouTube Data API v3** in Google Cloud Console  
- Get **OAuth credentials**  
- Add them to `.env` file  
- Authenticate on first run  

### 11. Can I upload to TikTok or Instagram?
Not yet. Currently supported platforms: **YouTube & Facebook Pages**.  
TikTok/Instagram automation is planned in future updates.

---

## ⚠️ Troubleshooting

### 12. My pipeline gets stuck. What should I do?
- Restart the app  
- Clear `temp/` folder  
- Re-run with smaller script/video length  

### 13. I get an "Invalid API Key" error.
- Double-check your `.env` file  
- Ensure no extra spaces or quotes in key values  

### 14. My video has no audio. Why?
- TTS generation failed (check logs)  
- Wrong or missing API key for ElevenLabs/OpenAI  

---

## 📌 General

### 15. Is Nullpk Content Automation free?
Yes. It’s **open-source**. But you may need **paid API credits** (Gemini, ElevenLabs, WaveSpeed AI).

### 16. Can I contribute to the project?
Yes! Fork the repo, improve code/docs, and submit a Pull Request.

### 17. Where can I report bugs?
- Open a GitHub **Issue** in the repo  
- Or contact the maintainer via GitHub profile  

---

## 🙌 Support the Project

If you find this tool useful:  
- ⭐ Star the GitHub repo  
- 👍 Like & Share tutorial videos  
- 🔔 Subscribe for updates  
- 💖 Consider supporting development  

---
