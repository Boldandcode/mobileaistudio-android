# Mobile AI Studio for Android

**Google AI Studio, reimagined for mobile.** A native Android app that brings the full power of Google's Gemini models to your phone — multi-turn chat, multimodal inputs, streaming responses, and advanced tools.

Built with Kotlin, Jetpack Compose, Material 3, and the [Firebase AI Logic SDK](https://firebase.google.com/docs/ai-logic).

---

## What is this?

Google AI Studio is the best way to experiment with Gemini models — but it's desktop-only. Mobile AI Studio brings that same playground experience to Android as a native, offline-capable app.

Think of it as the missing mobile client for Gemini that Google hasn't built yet.

---

## Features

**Chat**
- Multi-turn conversations with full history persistence
- Streaming responses with real-time markdown rendering
- Expandable thinking/reasoning sections for Gemini 2.5+ and 3.x models
- Conversation management — create, pin, delete, resume

**Models**
- Gemini 3.1 Pro, 3 Flash, 3.1 Flash-Lite (Preview)
- Gemini 2.5 Pro, 2.5 Flash, 2.5 Flash-Lite (GA)
- Full parameter control — temperature, Top P, max tokens, thinking level
- System instructions persistent across turns

**Multimodal Input**
- Images via Photo Picker or camera capture
- Documents — PDF, CSV, plain text, code files
- Audio recording
- Inline attachment preview chips

**Tools**
- Google Search grounding — model searches the web autonomously
- Code execution — model writes and runs Python in a sandbox
- Structured output — enforce JSON responses with schema
- Safety settings — 4 harm categories x 4 threshold levels

**Design**
- Material 3 with dynamic color theming (Material You)
- Dark/light mode with system follow
- Prompt template gallery with starter prompts

---

## Architecture

```
Kotlin / Jetpack Compose / Material 3
MVVM + Repository + Hilt DI
Single Activity, Compose Navigation

UI (Compose) --> ViewModel (StateFlow) --> Repository --> Data Sources
                                                          |-- Firebase AI Logic SDK
                                                          |-- Room Database
                                                          |-- DataStore Preferences
```

- **Firebase AI Logic SDK** — the only supported Android SDK for Gemini (replaces deprecated `generative-ai-android`)
- **StateFlow** everywhere — no LiveData, no RxJava
- **Room** for conversation persistence with Flow-returning DAOs
- **Single Activity** with Compose Navigation

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Kotlin 2.1 |
| UI | Jetpack Compose + Material 3 |
| AI SDK | Firebase AI Logic |
| DI | Hilt |
| Database | Room |
| Preferences | DataStore |
| Navigation | Compose Navigation |
| Markdown | multiplatform-markdown-renderer |
| Min SDK | 26 (Android 8.0) |
| Target SDK | 35 (Android 15) |

---

## Source Code

The full source code is in a private repository. To request access:

**[Request Access](https://github.com/Boldandcode/mobileaistudio-android-src)**

Or contact: **f@patentia.online**

---

## License

Copyright 2026 Bold & Code, Inc. (Patentia). All rights reserved.

Licensed under the Apache License 2.0 — see [LICENSE](LICENSE) for details.

---

## Acknowledgments

- [Google AI Studio](https://aistudio.google.com/) for the inspiration
- [Firebase AI Logic](https://firebase.google.com/docs/ai-logic) for the SDK
- [android/ai-samples](https://github.com/android/ai-samples) for reference implementations
