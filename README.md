# JARVIS AI Assistant

A simple, powerful AI assistant like Iron Man's JARVIS.

## Features

- **Voice Input (STT)** - Speak to JARVIS using your microphone
- **Voice Output (TTS)** - JARVIS can speak responses aloud
- **File Upload** - Attach images, PDFs, documents
- **Camera Access** - Take photos directly
- **Chat Interface** - Simple ChatGPT-like UI

## Tech Stack

- **Lit** - Web Components framework
- **Vite** - Build tool
- **OpenClaw/NemoClaw** - AI runtime (when connected)

## Getting Started

```bash
cd jarvis-ai
npm install
npm run dev
```

## Architecture

```
jarvis-ai/
├── src/
│   ├── components/
│   │   └── jarvis-app.ts    # Main UI component
│   ├── hooks/
│   │   ├── speech.ts         # STT/TTS functions
│   │   └── gateway.ts        # OpenClaw gateway connection
│   └── styles/
│       └── main.css         # Styles
├── index.html
├── package.json
└── vite.config.ts
```

## Connecting to OpenClaw Gateway

The UI can connect to an OpenClaw/NemoClaw gateway for real AI responses. Configure the gateway URL in the settings.

## Based On

This project extracts voice and UI features from:
- OpenClaw (messaging/voice platform)
- NemoClaw (NVIDIA sandboxed AI runtime)
- Paperclip (AI company control plane)
- Cookbook (Gemma AI model recipes)
