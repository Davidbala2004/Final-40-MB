# ReadAloud - High-Precision Lightweight Reading Platform (40MB Edition)

ReadAloud is a production-grade reading evaluation platform designed for children. This version features a **40MB Unified STT Engine** and a highly optimized "Smart Highlighting" system that provides a smooth, encouraging, and error-free reading experience.

## 🚀 Core Features

- **40MB Neural Engine**: Powered by a 20M Zipformer-Small model, providing high-accuracy streaming STT in just 40MB of memory.
- **Smart Highlighting Logic**:
    - **Backtracking Memory**: Handles real-time AI transcription refinements without getting stuck.
    - **Sentence Brake**: Enforces natural pauses between lines to prevent "flash-highlighting."
    - **Child-Friendly Mercy**: Relaxed matching tiers (Dist 1-3) for stumbles and mispronunciations.
    - **Sentence-Lock**: 100% guarantee that highlighting stays within the current sentence.
- **Voice Assistant**: Intelligent 8-second silence detection that automatically narrates "stuck" words to encourage the reader.
- **Deep Evaluation**: Backend integration with Whisper and FFmpeg for high-fidelity phonetic analysis and scoring.

## 🛠 Tech Stack

- **Frontend**: Next.js 16 (App Router), React 19, Tailwind CSS 4.
- **STT Engine**: Sherpa-ONNX (WASM) with streaming Zipformer.
- **Backend**: FastAPI, Whisper (OpenAI), FFmpeg.
- **TTS**: Redis-cached custom TTS API.
- **Infrastructure**: Docker Compose (Multi-container architecture).

## 📦 Getting Started

### 1. Prerequisites
- Docker & Docker Compose installed.

### 2. One-Command Setup
Simply run the following command. The system will automatically download the required AI models (35MB) using Chrome-Identity Masking to ensure reliability:

```bash
docker-compose up --build -d
```

### 3. Access the Platform
- **Main App**: [http://localhost:3000](http://localhost:3000)
- **Backend API**: [http://localhost:8000/docs](http://localhost:8000/docs)
- **TTS Admin**: [http://localhost:8002](http://localhost:8002)

## 🔧 Git-Ready Architecture
This repository is configured for immediate deployment:
- **Automatic Asset Acquisition**: Models are downloaded during the Docker build process.
- **Production Clean**: All debugging logs and unused variables have been audited and removed.
- **Safe Evaluation**: Highlight-logic is decoupled from scoring-logic to ensure data integrity.

---
**Developed with focus on precision and child-friendly interaction.**
