# Nova Gateway (Public Beta)

**Model-agnostic AI desktop control for Windows.**

Nova Gateway is a standalone Windows application that lets your preferred AI see your screen and operate desktop apps, browsers, and native Windows workflows using pure computer vision—no browser extensions, no DOM hacks, and no vendor lock-in.

🌐 **Website:** [novagateway.ai](https://novagateway.ai)

---

## Your Privacy Shouldn't Require Blind Trust

Nova Gateway includes a built-in **Live Network Activity Monitor**, allowing you to see where the application connects, which services it communicates with, and how your AI processing is handled.

Want to go further? You're free to verify those connections independently using Windows' built-in tools (including a one-click **Verify in Resource Monitor** button) or third-party network monitoring software.

We believe transparency should be something users can inspect for themselves, not simply something they have to take our word for.

---

## Download

1. Go to the **[Latest Release](https://github.com/NovaGateway/NovaGatewayPC/releases/latest)**.
2. Download and run **`NovaGateway.App-win-Setup.exe`**.
3. Launch **Nova Gateway** from your Desktop or Start Menu.

> **Windows SmartScreen Note:** Because this is an unsigned public beta build, Windows may show *"Windows protected your PC."* Click **More info → Run anyway** to install. Future updates are downloaded and applied automatically on launch.

---

## Key Features

- **Bring Your Own AI (Cloud or Local):** Switch providers anytime from the sidebar—supports **Gemini** (including **Gemini Live** real-time voice + vision), **OpenAI**, **Claude**, **Grok**, **OpenRouter**, **NVIDIA NIM**, **Groq**, **Cerebras**, **Cloudflare Workers AI**, and **Custom / Local** OpenAI-compatible servers (e.g., Ollama, LM Studio, llama.cpp).
- **Magic Pencil (Visual Screen Snipping):** Draw a **Box** or **Freehand Lasso** (`Ctrl+Shift+S`, `Tab` to switch) around anything on screen to capture a crisp 1:1 native-resolution crop. Nova knows the exact desktop coordinates of your selection—allowing instant answers, direct actions inside what you circled, or automatic wider-screen inspection across Chat, Sense, Autonomy, and Gemini Live.
- **Pure-Vision Desktop Precision:** Works across native Windows apps, games, and complex web UIs with adaptive resolution scaling (tested from 1080p up to 5K2K ultrawide displays).
- **Local On-Device Voice & Mic Input:** Enable **Voice Reply** for 100% on-device neural speech (12 US & UK accents, Pause/Mute controls, and on-demand **Listen** on any reply), plus a click-to-talk **Mic** button to speak to any non-Live AI model. Automatically hands off cleanly when Gemini Live is active.
- **Three Operating Modes:**
  - **Chat:** Fast text and document/image conversation with no screen execution.
  - **Sense:** Read-only visual advisor—sees your screen and guides you without clicking.
  - **Autonomy:** Full autonomous execution with an instant **HALT MISSION** kill switch and high-risk action confirmation prompts.
- **Local Chat History & Controls:** Slide open previous conversations anytime with **☰ Chats** (`Ctrl+B`), pin important threads, **Edit** or **Redo** earlier turns to rewind, and **Copy** or **Listen** to any response.
- **Live Working Scratchpad & Document Pinning:** Attach PDFs, Word docs, text files, or images directly into Nova's active context.
- **Privacy-First:** Runs locally on your Windows machine with a localhost-locked desktop bridge (`127.0.0.1`). Your API keys, settings, and chat history are stored locally in `%LOCALAPPDATA%\NovaGateway` and are never sent to Nova Labs servers.

---

## Quick Start

1. Open **Nova Gateway**.
2. Select your **AI Provider** in the left sidebar (Gemini is recommended for fast performance and Live voice mode, or choose **Custom** for a local AI).
3. Enter your API key (plus Account ID for **Cloudflare**, or your endpoint URL for **Custom**).
4. Choose **Autonomy**, **Sense**, or **Chat**, type a request (or use the **Magic Pencil** / **Mic** buttons), and hit **Ask Nova →**.

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **API Key or Local LLM:** A valid API key from a supported provider, or a local vision-capable model running on an OpenAI-compatible endpoint.
- **Microphone & Speakers:** Optional (used for Gemini Live, click-to-talk voice input, and local Voice Reply).

---

## Feedback & Support

Found a bug or have feedback on the public beta? Reach out at **arun@novagateway.ai** or visit [novagateway.ai](https://novagateway.ai).

*Copyright © 2027 Nova Labs. All rights reserved.*
