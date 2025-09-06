# ⚙️ Installation Guide for Nullpk Content Automation

Welcome to the **Nullpk Content Automation** installation guide.  
This document explains how to set up the tool on **Windows, Linux, or macOS**.

---

## 🖥️ System Requirements

- **OS**: Windows 10/11, Ubuntu 20.04+, macOS Monterey+  
- **Python**: 3.10+ (3.11 recommended)  
- **Git**: Latest version installed & available in PATH  
- **FFmpeg**: Required for audio/video processing  
- **Internet**: Stable connection for API calls  

---

## 📥 Step 1: Clone the Repository

```bash
git clone https://github.com/naqashafzal/AI-Content-Automation.git
cd AI-Content-Automation
```

---

## 📦 Step 2: Create & Activate Virtual Environment

Create a **Python virtual environment**:

### Windows (PowerShell)
```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS
```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 🔧 Step 3: Install Dependencies

Install all Python dependencies:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

Key packages include:

- `customtkinter` → GUI  
- `google-generativeai` → Gemini integration  
- `whisper` → Speech-to-text  
- `ffmpeg-python` → Media processing  
- `requests`, `srt`, `pysubs` and more  

---

## 🎬 Step 4: Install FFmpeg

**Windows**
1. Download from [FFmpeg.org](https://ffmpeg.org/download.html)  
2. Extract to `C:\ffmpeg`  
3. Add `C:\ffmpeg\bin` to your **System PATH**  

**Linux**
```bash
sudo apt update
sudo apt install ffmpeg
```

**macOS** (with Homebrew)
```bash
brew install ffmpeg
```

Verify installation:
```bash
ffmpeg -version
```

---

## 🔑 Step 5: Configure API Keys

The tool integrates with multiple AI services.  
You will need API keys for:

- **Google Gemini** → Research & script writing  
- **WaveSpeed AI** → Video generation  
- **TTS (e.g., ElevenLabs)** → Voiceover  
- **YouTube / Facebook OAuth** → Direct uploads  

Create a `.env` file in the project root:

```ini
# .env file
GEMINI_API_KEY=your_gemini_api_key
WAVESPEED_API_KEY=your_wavespeed_api_key
ELEVENLABS_API_KEY=your_elevenlabs_api_key
YOUTUBE_CLIENT_ID=your_youtube_client_id
YOUTUBE_CLIENT_SECRET=your_youtube_client_secret
FACEBOOK_ACCESS_TOKEN=your_facebook_access_token
```

---

## ▶️ Step 6: Run the Tool

Start the GUI:

```bash
python main.py
```

If successful, you’ll see the **Nullpk Content Automation interface**.

---

## ✅ First Run Checklist

1. Enter a **topic/keyword**  
2. Select **persona & voice style**  
3. Click **Start Pipeline**  
4. The tool will run through:
   - 🔍 Research & SEO  
   - 📝 Script writing  
   - 🎙️ TTS voiceover  
   - 🎞️ Video rendering  
   - 🎬 Captions/subtitles  
   - 📤 Upload to YouTube/Facebook  

You’ll get a **ready-to-publish video** in minutes.

---

## 🆘 Troubleshooting

- **ModuleNotFoundError** → Run `pip install -r requirements.txt` again  
- **FFmpeg not found** → Ensure FFmpeg is installed & in PATH  
- **API errors** → Re-check `.env` values  
- **Upload issues** → Re-authenticate YouTube/Facebook OAuth  

---

## 📚 Next Steps

- [User Guide](./docs/USER_GUIDE.md)  
- [FAQ](./docs/FAQ.md)  
- [Troubleshooting](./docs/TROUBLESHOOTING.md)  

---
