# K7 Autonomous AI Assistant

An advanced, multimodal, voice-driven AI desktop assistant inspired by Iron Man's FRIDAY. Built with Gemini 2.5 Flash, offline Vosk acoustic modeling, SpeechBrain voice biometrics, local ChromaDB RAG, autonomous OS controls, and an on-screen HUD.

---

## ⚡ Core Features

* **Dual-Engine Speech Recognition:** 100% offline Vosk Kaldi model for speech-to-text; zero cloud audio leakage.
* **Speaker Biometrics:** ECAPA-TDNN neural voice verification to restrict commands to the registered operator.
* **Document RAG (ChromaDB):** Local vector search for indexed PDFs, manuals, and code in `/docs`.
* **Autonomous OS Control:** Hands-free app management, system diagnostics, volume, and PyAutoGUI mouse/keyboard navigation.
* **Vision & Diagnostics:** Instant screen capture and multimodal analysis via Gemini Vision.
* **Futuristic HUD & Tray:** Transparent desktop status widget (CustomTkinter) and background system tray control (Pystray).
* **Smart Home & Messaging:** Direct WhatsApp messaging, Gmail drafting, and Home Assistant IoT triggers.

---

## 🛠️ Installation & Setup

### 1. Clone & Install Dependencies
```bash
git clone [https://github.com/yourusername/K7_Assistant.git](https://github.com/yourusername/K7_Assistant.git)
cd K7_Assistant
pip install -r requirements.txt
