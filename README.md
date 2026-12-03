# Teleprompter

> **🎙️ This project has a successor: [Teleprompter: Voice Scroll](https://teleprompter-voice-scroll.com/)**  
> A teleprompter that follows your voice, now as a desktop app. Visit **[teleprompter-voice-scroll.com](https://teleprompter-voice-scroll.com/)**.  
> This repository is the original browser prototype and is no longer maintained.

A voice-driven teleprompter that highlights text in real time using on-device speech recognition via Whisper AI.
![Teleprompter screenshot](public/screenshot.png)
---

## Features

- Real-time speech-to-text with Whisper (runs entirely in the browser)
- Auto-scroll synchronized to your voice
- Adjustable font size, text width, microphone selection and mic gain
- Multilingual transcription — English, Spanish, French, German, Italian, Portuguese, Dutch, Russian, Chinese, Japanese, Korean, Arabic (uses `Xenova/whisper-base`)
- Language selector in the setup screen
- Reusable offline after the runtime assets and model have been cached in the same browser profile

## Tech Stack

- Vanilla JS + Web Audio API + MediaRecorder API
- [Transformers.js](https://github.com/xenova/transformers.js) — Whisper inference in-browser via Web Worker
- Node.js + Express (static file server)

## Getting Started

```bash
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

> On first launch the runtime assets and Whisper model (~150MB) are downloaded and cached automatically.

## Project Structure

```
teleprompter/
├── AGENTS.md
├── CLAUDE.md
├── public/
│   ├── index.html
│   ├── whisper-worker.js
│   ├── screenshot.png
│   ├── css/
│   │   ├── base.css		# CSS variables, reset, shared styles
│   │   ├── setup.css		# Setup screen styles
│   │   └── prompter.css	# Prompter screen styles
│   └── js/
│       ├── main.js			# UI event listeners
│       └── prompter.js		# Engine: state, audio, Whisper, scroll
├── server.js
├── package.json
├── package-lock.json
├── .gitignore
├── README.md
└── LICENSE
```

## Built With

- Versions up to **2.0.0** — developed in pair programming with [Claude Sonnet 4.6](https://claude.ai) (Anthropic) via the Claude web app.
- Versions **2.1.0** through **2.2.0** — developed with [Claude Code](https://claude.com/claude-code) (Anthropic).
- From version **2.3.0** onward — developed with Codex (OpenAI).
