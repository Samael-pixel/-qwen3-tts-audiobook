# 🎙️ Qwen3 Audiobook TTS — v2.A (VoiceDesign)

> Convert any novel into an expressive, emotionally adaptive MP3 audiobook using [Qwen3-TTS](https://huggingface.co/Qwen) VoiceDesign — completely free, runs on Google Colab or Kaggle.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/YOUR_NOTEBOOK_LINK_HERE)

> ⚠️ **Recommended for Kaggle** — Qwen3 generates at ~0.3x real time on T4 GPU. Use Kaggle's background execution to convert overnight without keeping your browser open. See [Platform Guide](#-platform-guide) below.

---

## ✨ Features

- 🎨 **Voice Design** — describe any voice in plain English and Qwen3 generates it
- 🧠 **Emotionally adaptive** — automatically adjusts tone, pace and expression based on text context. Battle scenes sound tense, sad scenes sound soft
- 💾 **Persistent voice saves** — designed voices saved to Google Drive as `.pt` files, load instantly next session
- 📚 **Multi-format input** — PDF, EPUB, DOCX, or paste text directly
- 📂 **Google Drive output** — all audiobooks saved directly to your Drive
- ⏭️ **Resume support** — if conversion stops mid-book, rerunning skips completed parts automatically
- 🌍 **10 languages** — English, Chinese, Japanese, Korean, French, German, Spanish, Italian, Portuguese, Russian

---

## 🆚 Qwen3 vs Kokoro

| Feature | Qwen3 VoiceDesign | Kokoro 2.1 |
|---|---|---|
| Speed on T4 | ~0.3x real time | ~30x real time |
| Expressiveness | ✅ emotional, adaptive | ❌ flat narration |
| Voice design | ✅ describe in text | ❌ |
| Voice blending | ❌ | ✅ tensor math |
| Voice cloning | ❌ | ❌ |
| Best use | Quality chapters, Kaggle overnight | Bulk fast conversion |

**Recommendation** — use both. Kokoro for bulk speed, Qwen3 for scenes that deserve expressiveness.

---

## 🚀 Quick Start

1. Click the **Open in Colab** button above
2. Go to **Runtime → Change runtime type → T4 GPU**
3. Run cells top to bottom:
   - **Cell 1** — Connect Google Drive
   - **Cell 2** — Install packages
   - **Cell 3** — Download model to Drive (first time) or load from Drive
   - **Cell 4** — Design your voice
   - **Cell 5** — Load saved voice or skip if already designed
   - **Cell 6** — Settings
   - **Cell 7** — Upload your book
   - **Cell 8** — Clean and split text
   - **Cell 9** — Convert!

---

## 🎨 Voice Design Examples

Describe exactly the voice you want in Cell 4:

```
"calm, warm female narrator, measured pace, clear and consistent"
"deep male voice, slow and dramatic, slightly gravelly"  
"soft female voice, gentle and soothing, perfect for long reading sessions"
"cold, precise female voice, authoritative, no warmth"
"young energetic male narrator, fast paced, enthusiastic"
"wise elder male voice, slow and deliberate, deep and resonant"
```

The more specific your description, the better the result. Designed voices are saved to Drive and reusable across sessions.

---

## 📖 How It Works

### Session flow
```
New session
│
├── Cell 3 → Model already in Drive? → Load instantly
│          → First time? → Download 0.6B or 1.7B → Save to Drive
│
├── Cell 4 → Describe your voice → Preview → Save to Drive
│
├── Cell 5 → Already designed? → Skip
│          → Load saved voice from Drive
│
├── Cell 6 → Set speed and chunk size
│
├── Cell 7 → Upload book (PDF/EPUB/DOCX) or paste text  ← rerun per book
│
├── Cell 8 → Clean and split text                        ← rerun per book
│
└── Cell 9 → Convert to MP3 parts → Save to Drive        ← rerun per book
```

---

## 📁 Drive Folder Structure

```
Google Drive/
├── Qwen3/
│   └── VoiceDesign/
│       ├── Model_0.6B/
│       ├── Model_1.7B/
│       └── Voices/
│           ├── calm_narrator.pt
│           └── your_voice.pt
└── Audiobooks/
    └── your_book_title/
        ├── your_book_title_part01.mp3
        ├── your_book_title_part02.mp3
        └── ...
```

---

## 🔧 Settings

| Setting | Default | Options |
|---|---|---|
| `SPEED` | `1.0` | `0.7` slow · `1.0` normal · `1.3` fast |
| `CHUNK_HOURS` | `1` | 1, 2, 3, or 4 hours per MP3 part |

---

## ⚡ Performance

| Metric | Value |
|---|---|
| Generation speed | ~0.3x real time on T4 |
| 1 hour of audio | ~3 hours to generate |
| Best platform | Kaggle (background execution) |
| Model sizes | 0.6B (~2GB) · 1.7B (~5GB) |
| Output quality | 128kbps MP3, 24kHz |

---

## 🖥️ Platform Guide

### Google Colab
- Free T4 GPU
- Session disconnects if browser closes
- Best for short conversions or testing voice designs

### Kaggle ⭐ Recommended
- Free T4/P100 GPU — 30 hours per week
- **Background execution** — close your browser, conversion keeps running
- Start a long novel overnight, wake up to finished audiobooks
- Same notebook works on Kaggle with one small change to the Drive mount cell

---

## 📋 Requirements

- Google account (for Colab + Drive)
- No local installation needed
- Free T4 GPU via Google Colab or Kaggle

---

## 🗺️ Roadmap

**Qwen3 TTS Suite (planned):**
- [x] v2.A — VoiceDesign (this notebook)
- [ ] v1.A — CustomVoice (built-in speakers)
- [ ] v3.A — Clone (voice cloning from reference audio)

---

## 🙏 Credits

- [Qwen3-TTS](https://huggingface.co/Qwen) by Alibaba Cloud — the model that makes this possible
- [Google Colab](https://colab.research.google.com) — free GPU access
- [Kaggle](https://kaggle.com) — free GPU with background execution
- Built and maintained by [Samael177](https://github.com/Samael177)

---

## 📄 License

MIT License — free to use, modify and share. Credit appreciated but not required.
