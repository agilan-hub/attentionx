# ⚡ AttentionX – AI-Powered Content Repurposing Engine

> Turn 1 hour of mentorship into a week of viral content — automatically.

![AttentionX Banner](https://img.shields.io/badge/AttentionX-AI%20Content%20Engine-7c3aed?style=for-the-badge&logo=lightning)
[![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-3.0-black?style=flat-square&logo=flask)](https://flask.palletsprojects.com)
[![Gemini](https://img.shields.io/badge/Google-Gemini%201.5%20Flash-4285f4?style=flat-square&logo=google)](https://ai.google.dev)

---

## 🎯 Problem Solved

Mentors, educators, and creators produce hours of high-value long-form content (lectures, podcasts, workshops). Modern audiences consume in **60-second bursts**. Valuable insights are buried in 60-minute videos, making them inaccessible.

**AttentionX** solves this by automatically:
- 🎯 **Detecting Emotional Peaks** — audio energy + AI sentiment analysis
- 📱 **Smart-Cropping to Vertical** — 16:9 → 9:16 for TikTok/Reels via FFmpeg
- ✍️ **Generating Dynamic Captions** — hook headlines burned directly into clips

---

## 🚀 Demo Video

> 📹 **[Watch the live demo here](#)** ← *(replace with your Google Drive link)*

---

## ✨ Features

| Feature | Technology |
|---|---|
| Viral Moment Detection | Google Gemini 1.5 Flash / Audio RMS Analysis |
| Vertical Smart Crop | FFmpeg scale + crop filters |
| Burn-in Captions | FFmpeg drawtext overlay |
| Multi-format Support | MP4, MOV, AVI, MKV, WebM |
| Beautiful UI | Vanilla HTML/CSS/JS (zero dependencies) |
| REST API Backend | Python Flask |

---

## 🛠️ Tech Stack

- **Backend:** Python 3.10+, Flask
- **AI/ML:** Google Gemini 1.5 Flash (multimodal video analysis)
- **Video Processing:** FFmpeg (crop, captions, export)
- **Audio Analysis:** FFmpeg astats (RMS loudness detection)
- **Frontend:** Vanilla HTML5 / CSS3 / JavaScript

---

## ⚙️ Setup & Run Locally

### Prerequisites
- Python 3.10+
- FFmpeg installed on system

### Install FFmpeg
```bash
# Ubuntu/Debian
sudo apt install ffmpeg

# macOS
brew install ffmpeg

# Windows
# Download from https://ffmpeg.org/download.html
```

### Install & Run
```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/attentionx.git
cd attentionx

# Install dependencies
pip install -r requirements.txt

# Run the app
python app.py
```

Open your browser at **http://localhost:5000**

---

## 🔑 API Keys (Optional)

AttentionX works **without any API key** using audio-based analysis.

For **AI-powered Gemini analysis**, get a free key at [Google AI Studio](https://aistudio.google.com) and paste it in the UI.

---

## 📱 How It Works

```
Upload Video
    ↓
Audio RMS Analysis (loudness peaks)
    ↓  OR  ↓
Gemini 1.5 Flash (multimodal AI analysis)
    ↓
Top 5 Viral Clip Timestamps Detected
    ↓
FFmpeg Export:
  • Smart crop 16:9 → 9:16
  • Burn-in hook headline captions
  • High-quality H.264 output
    ↓
Download Ready-to-Post Clips ✅
```

---

## 📂 Project Structure

```
attentionx/
├── app.py              # Flask backend + video processing
├── requirements.txt    # Python dependencies
├── templates/
│   └── index.html      # Full frontend UI
├── uploads/            # Temp uploaded videos
├── outputs/            # Exported clips
└── README.md
```

---

## 🎯 Evaluation Alignment

| Criteria | Our Approach |
|---|---|
| **Impact (20%)** | Solves real creator pain — 1 upload → 5 viral clips |
| **Innovation (20%)** | Multimodal AI + audio energy for viral detection |
| **Technical Execution (20%)** | Clean Flask API, FFmpeg pipeline, Gemini integration |
| **User Experience (25%)** | One-page app, drag-drop upload, instant export |
| **Presentation (15%)** | Demo video linked above |

---

## 👤 Author

**Agilan** — Built for UnsaidTalks Hackathon 2026

---

## 📄 License

MIT License
