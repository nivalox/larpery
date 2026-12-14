# Larpery ✨

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

**Explore, experience, and evaluate on-device generative AI, built on Google AI Edge.**

Larpery runs open-source Large Language Models (LLMs) directly on your Android device, fully offline and private.

> Larpery is a fork of [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery), licensed under Apache 2.0.

## ✨ Core Features

* **Agent Skills**: Transform your LLM from a conversationalist into a proactive assistant. Use the Agent Skills tile to augment model capabilities with tools like Wikipedia for fact-grounding, interactive maps, and rich visual summary cards. You can even load modular skills from a URL or browse community contributions on GitHub Discussions.

* **AI Chat with ASR & TTS**: Talk to your model instead of typing. Tap the mic button to dictate your message with on-device speech recognition, and tap the speaker on any reply (or turn on auto-play) to hear it read aloud. Choose your speech recognition and text-to-speech engines, voices, and languages in the chat's Audio settings.

* **Biosafety Docs Demo**: Explore fixed example questions grounded in the CDC/NIH biosafety manual (BMBL) using EmbeddingGemma-2 on-device semantic retrieval.

* **Decision Lab**: Experience real-time on-device decision making—from playing AI Dino Run to checking photo requirements in a single pass.

* **XR Language Teacher**: Learn a new language from the world around you. Point your camera at an object and ask about it by image, voice, or text. Your AI teacher answers in the language you're learning, reads the answer aloud, and turns key words into vocabulary cards you can save and study later. Use it on your phone, or hands-free with supported Android XR glasses.

* **Instant Media Search**: Explore your photo library (or built-in sample media) with fast, search-as-you-type natural language queries and image-to-image similarity matching—with zero cloud roundtrips.

* **Video Moment Finder**: Pinpoint exact moments inside videos using natural language descriptions. Jump straight to highlighted timestamps on an interactive timeline, trim clips, and save or export your favorite moments

* **Ask Image**: Use multimodal power to identify objects, solve visual puzzles, or get detailed descriptions using your device’s camera or photo gallery.

* **Audio Scribe**: Transcribe and translate voice recordings into text in real-time using high-efficiency on-device language models.

* **Prompt Lab**: A dedicated workspace to test different prompts and single-turn use cases with granular control over model parameters like temperature and top-k.

* **Mobile Actions**: Unlock offline device controls and automated tasks powered entirely by a finetune of FunctionGemma 270m.

* **Tiny Garden**: A fun, experimental mini-game that uses natural language to plant and harvest a virtual garden using a finetune of FunctionGemma 270m.

* **Model Management & Benchmark**: Gallery is a flexible sandbox for a wide variety of open-source models. Easily download models from the list or load your own custom models. Manage your model library effortlessly and run benchmark tests to understand exactly how each model performs on your specific hardware.

* **100% On-Device Privacy**: All model inferences happen directly on your device hardware. No internet is required, ensuring total privacy for your prompts, images, and sensitive data.

## 🏁 Get Started

1. **Check OS requirement**: Android 12 (API 31) and up.
2. **Build from source**: follow the [development notes](DEVELOPMENT.md) to set up HuggingFace auth and build with Android Studio or `./gradlew assembleDebug` from `Android/src`.

## 🛠️ Technology Highlights

*   **Google AI Edge:** Core APIs and tools for on-device ML.
*   **LiteRT:** Lightweight runtime for optimized model execution.
*   **Hugging Face Integration:** For model discovery and download.

## ⌨️ Development

Check out the [development notes](DEVELOPMENT.md) for instructions about how to build the app locally.

## 🤝 Feedback

Found a bug or have an idea? Open an issue in this repository using the templates in [`.github/ISSUE_TEMPLATE`](.github/ISSUE_TEMPLATE).

## 📄 License

Licensed under the Apache License, Version 2.0. See the [LICENSE](LICENSE) file for details.

## 🔗 Useful Links

*   [Hugging Face LiteRT Community](https://huggingface.co/litert-community)
*   [LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM)
*   [Google AI Edge Documentation](https://ai.google.dev/edge)
