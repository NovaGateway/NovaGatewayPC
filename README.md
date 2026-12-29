Nova Gateway (Public Beta)

Model-agnostic AI desktop control for Windows.

Nova Gateway is a standalone Windows application that lets your preferred AI see your screen and operate desktop apps, browsers, and native Windows workflows using pure computer vision—no browser extensions, no DOM hacks, and no vendor lock-in.

🌐 Website: https://novagateway.ai

Your Privacy Shouldn't Require Blind Trust

Nova Gateway includes a built-in Live Network Activity Monitor, allowing you to see where the application connects, which services it communicates with, and how your AI processing is handled.

Want to go further? You're free to verify those connections independently using Windows' built-in tools or third-party network monitoring software.

We believe transparency should be something users can inspect for themselves, not simply something they have to take our word for.

Download

Go to the Latest Release.

Download and run NovaGateway.App-win-Setup.exe.
Launch Nova Gateway from your Desktop or Start Menu.

Windows SmartScreen Note: Because this is an unsigned public beta build, Windows may show "Windows protected your PC." Click More info → Run anyway to install.

Future updates are downloaded and applied automatically on launch.

Key Features

Bring Your Own AI (Cloud or Local): Switch providers anytime from the sidebar—supports Gemini (including Gemini Live real-time voice + vision), OpenAI, Claude, Grok, OpenRouter, and Custom / Local OpenAI-compatible servers (e.g., Ollama, LM Studio, llama.cpp).

Pure-Vision Desktop Precision: Works across native Windows apps, games, and complex web UIs with adaptive resolution scaling (tested from 1080p up to 5K2K ultrawide displays).

Three Operating Modes:

Chat: Fast text and document/image conversation with no screen execution.
Sense: Read-only visual advisor—sees your screen and guides you without clicking.
Autonomy: Full autonomous execution with an instant HALT MISSION kill switch and high-risk action confirmation prompts.

Live Network Activity Monitor: Inspect network destinations contacted by Nova Gateway, including hostnames, connection purposes, local versus external scope, and activity counts. See which services are involved during your session.

Local AI Support: Run supported local models through compatible endpoints. AI inference can remain on your own machine without sending inference requests to cloud AI providers.

Live Working Scratchpad & Document Pinning: Attach PDFs, Word docs, text files, or images directly into Nova's active context.

Privacy & Security

Nova Gateway runs locally on your Windows machine. Your API keys and settings are stored locally in %LOCALAPPDATA%\NovaGateway and are not sent to Nova Labs servers.

Additional transparency and security measures include:

Built-in live network activity monitoring.
Localhost-only desktop bridge binding (127.0.0.1).
Third-party LangChain tracing explicitly disabled.
Support for local AI inference without cloud AI provider requests.

Cloud AI providers receive the information required to process your requests, which may include prompts and relevant screen or document context. Their own data-handling policies apply.

Network monitoring provides visibility into the connections observed by Nova Gateway. Users can independently inspect operating-system-level network activity using Windows tools or third-party monitoring software.

Quick Start
Open Nova Gateway.
Select your AI Provider in the left sidebar (Gemini is recommended for the fastest performance and Live voice mode).
Enter your API key (or local endpoint URL if using Custom).
Choose Autonomy, Sense, or Chat, type a request, and hit Ask Nova →.
System Requirements
OS: Windows 10 or Windows 11 (64-bit).
API Key or Local LLM: A valid API key from a supported provider, or a local vision-capable model running on an OpenAI-compatible endpoint.
Microphone & Speakers: Optional (required only for Gemini Live voice mode).
Feedback & Support

Found a bug or have feedback on the public beta? Reach out at arun@novagateway.ai or visit https://novagateway.ai.

Copyright © 2026 Nova Labs. All rights reserved.
