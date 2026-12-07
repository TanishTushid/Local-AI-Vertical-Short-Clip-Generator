# 🎬 Local AI Vertical Short-Clip Generator

<p align="center">
  <img alt="platform" src="https://img.shields.io/badge/platform-Kaggle%20%C2%B7%20Linux-20BEFF?logo=kaggle&logoColor=white">
  <img alt="gpu" src="https://img.shields.io/badge/GPU-T4%20%7C%20P100-76B900?logo=nvidia&logoColor=white">
  <img alt="python" src="https://img.shields.io/badge/python-3.13-3776AB?logo=python&logoColor=white">
  <img alt="llm" src="https://img.shields.io/badge/LLM-qwen2.5%3A7b-8A2BE2">
  <img alt="asr" src="https://img.shields.io/badge/ASR-faster--whisper-FF6F00">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-3DA639">
  <img alt="cost" src="https://img.shields.io/badge/API%20cost-%240-brightgreen">
</p>

> **Turn any long-form YouTube video into 1080×1920 vertical Shorts** — complete with karaoke captions, hook banners, emphasis zooms, SEO metadata, and a copy‑paste upload file — **using only open‑source tools and a local 7B LLM**. No OpenAI, no paid APIs, no external upload.

**Pipeline:** `ingest` → `transcribe` → `highlights` → `captions` → `render`

---

## 📚 Table of Contents

- [⚡ Quick Start](#-quick-start)
- [✨ What It Actually Produces](#-what-it-actually-produces)
- [🏗️ Architecture](#️-architecture)
- [🧩 Pipeline Deep Dive](#-pipeline-deep-dive)
  - [1. Ingestion](#1--ingestion)
  - [2. Transcription](#2--transcription)
  - [3. Highlight Extraction + Viral Metadata](#3--highlight-extraction--viral-metadata)
  - [4. Captions](#4--captions)
  - [5. Rendering](#5--rendering)
- [⚙️ Configuration Reference](#️-configuration-reference)
- [🎯 Viral Tuning Playbook](#-viral-tuning-playbook)
- [🩺 Troubleshooting](#-troubleshooting)
- [❓ FAQ](#-faq)
- [📁 File Structure](#-file-structure)
- [🗺️ Roadmap](#️-roadmap)
- [⚖️ License](#️-license)

---

## ⚡ Quick Start

<details open>
<summary><b>First run — click to expand / collapse</b></summary>

### Setup checklist

Tick these off in a **fresh Kaggle Notebook** (T4 or P100 accelerator enabled):

- [ ] **Cell 1** — Environment setup  
      Installs `ffmpeg`, `deno`, `ollama`, `faster-whisper`, CUDA 12 runtime libraries, and starts `ollama serve` in the background.  
      ⏱️ *~8–12 min the first time, ~60 s after cache warm.*
- [ ] **Cell 2.1–2.5** — Write pipeline modules to `/kaggle/working/src/`  
      One `%%writefile` per module. They are self-contained; run in order.
- [ ] **Cell 3** — Point `SOURCE` at a YouTube URL or local file, then run.  
      Clips land in `/kaggle/working/output/clips/`.

### Minimal run

```python
SOURCE = "https://www.youtube.com/watch?v=YOUR_VIDEO_ID"
clips = run_pipeline(SOURCE, max_clips=5)
