# Awesome Voice AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**English** | [简体中文](./README_CN.md)

> A curated list of **Voice AI, Speech & Audio Foundation Models** — ultra-low-latency TTS & voice cloning, real-time voice agent frameworks, streaming ASR, native speech-to-speech omni models, and AI music generation.
>
> **中文导览**：精选 **2025–2026 语音 AI 与多模态音频开源及前沿生态**：涵盖 1ms 端侧超轻量语音合成、零样本声音克隆、实时语音智能体框架、流式语音识别（ASR）、全模态音频模型与 AI 音乐编曲。

## Contents

- [Ultra-Light & Edge TTS](#ultra-light--edge-tts)
- [Open-Source TTS & Voice Cloning](#open-source-tts--voice-cloning)
- [Real-Time Voice Agent Frameworks](#real-time-voice-agent-frameworks)
- [ASR, Transcription & Speaker Diarization](#asr-transcription--speaker-diarization)
- [Omni Speech-to-Speech & Native Audio Models](#omni-speech-to-speech--native-audio-models)
- [AI Music & Sound Generation](#ai-music--sound-generation)
- [End-to-End Local Voice Studios & Tools](#end-to-end-local-voice-studios--tools)
- [Deep Dives & Guides](#deep-dives--guides)

---

## Ultra-Light & Edge TTS

- **[Gradium Phonon Small (`4.5M / 6.8M / 13M`)](https://huggingface.co/blog/phonon-small)** — Ultra-compact on-device English TTS by ex-Kyutai/Moshi researchers. As small as **11.5 MB** (Q8 including 2.71M Mimi decoder), achieving **1 ms time-to-first-audio** (93.5× real-time) on Apple M5 Pro single CPU core and **12 ms** on Raspberry Pi 5; Phonon 13M outperforms Kokoro 82M and NVIDIA Magpie 357M on blind naturalness Elo (`1563`). Rust engine: **[gradium-ai/xn-ptts](https://github.com/gradium-ai/xn-ptts)**.
- **[hexgrad/kokoro](https://github.com/hexgrad/kokoro)** — Popular 82M-parameter open-weight TTS model (`Apache-2.0`) widely used for fast local CPU/GPU synthesis.
- **[rhasspy/piper](https://github.com/rhasspy/piper)** — Fast, local neural text-to-speech system optimized for Raspberry Pi and embedded edge devices.

---

## Open-Source TTS & Voice Cloning

- **[OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM)** — ★ 44K+ `VoxCPM2`: Tokenizer-free multilingual TTS foundation model for high-fidelity speech generation, voice design, and true-to-life cloning.
- **[QwenLM/Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)** — ★ 15K+ Alibaba Cloud Qwen team's open-source TTS series supporting stable multilingual synthesis and expressive prosody.
- **[FunAudioLLM/CosyVoice](https://github.com/FunAudioLLM/CosyVoice)** — Multi-lingual zero-shot voice cloning, cross-lingual synthesis, and instruction-controlled emotional speech generation (`CosyVoice 2 / 3`).
- **[bilibili/GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS)** — ★ 64K+ Few-shot voice cloning & TTS powerhouse requiring as little as 5s zero-shot or 1 min fine-tuning data.
- **[k2-fsa/OmniVoice](https://github.com/k2-fsa/OmniVoice)** — ★ 18K+ High-quality voice cloning TTS covering **600+ languages**.
- **[myshell-ai/OpenVoice](https://github.com/myshell-ai/OpenVoice)** — ★ 38K+ Instant voice cloning with granular control over emotion, accent, rhythm, and intonation (MIT & MyShell).
- **[fishaudio/fish-speech](https://github.com/fishaudio/fish-speech)** — Leading multilingual TTS & voice cloning architecture with Dual-AR design and strong Chinese/English/Japanese naturalness.
- **[SWivid/F5-TTS](https://github.com/SWivid/F5-TTS)** — Flow-matching non-autoregressive zero-shot TTS ("A Fairytaler that Fakes Fluent and Faithful Speech").
- **[resemble-ai/chatterbox](https://github.com/resemble-ai/chatterbox)** — Open-source expressive TTS with emotion exaggeration control and built-in watermarking.
- **[nari-labs/dia](https://github.com/nari-labs/dia)** — 1.6B dialogue-native TTS generating realistic multi-speaker conversations with laughter, coughs, and non-verbal cues.
- **[SesameAILabs/csm](https://github.com/SesameAILabs/csm)** — Conversational Speech Model (CSM-1B) generating context-aware, ultra-natural spoken responses.

---

## Real-Time Voice Agent Frameworks

- **[pipecat-ai/pipecat](https://github.com/pipecat-ai/pipecat)** — ★ 17K+ Leading open-source Python framework for real-time voice and multimodal AI agents (maintained by Daily), with native support for WebRTC, VAD, turn-taking, and Decisions API routing.
- **[livekit/agents](https://github.com/livekit/agents)** — ★ 15K+ Production-grade WebRTC framework for building low-latency real-time voice & video AI agents.
- **[QwenAudio/qwen-audio-agent](https://github.com/QwenAudio/qwen-audio-agent)** — Real-time voice runtime keeping AI agents talking, working, and present simultaneously.
- **[GetStream/Agents](https://github.com/GetStream/Agents)** — High-performance Go-based backend & multi-language SDKs for text, voice, and video real-time agents.
- **[pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai)** — ★ 21K+ Type-safe Python agent framework with native realtime voice and structured decision integrations.

---

## ASR, Transcription & Speaker Diarization

- **[openai/whisper](https://github.com/openai/whisper)** & **[ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp)** — Industry-standard multilingual ASR foundation and high-speed C++/Metal/CUDA local inference engine.
- **[m-bain/whisperX](https://github.com/m-bain/whisperX)** — ★ 26K+ Fast batched Whisper ASR with forced phoneme alignment for accurate word-level timestamps and speaker diarization.
- **[QuentinFuxa/WhisperLiveKit](https://github.com/QuentinFuxa/WhisperLiveKit)** — ★ 11K+ Real-time local streaming ASR, speaker diarization, live translation, and OpenAI/Deepgram-compatible server.
- **[Google Gemini Transcribe 1](https://blog.google/technology/ai/)** — Native long-form audio transcription supporting up to **8 hours of continuous audio** in a single pass with rich diarization and formatting.
- **[wenet-e2e/wenet](https://github.com/wenet-e2e/wenet)** & **[PaddlePaddle/PaddleSpeech](https://github.com/PaddlePaddle/PaddleSpeech)** — Production-ready Chinese/English streaming ASR and speech toolkits.

---

## Omni Speech-to-Speech & Native Audio Models

- **[Salesforce SOV-Omni](https://huggingface.co/Salesforce)** — Open-source omni speech model topping three major open speech benchmarks with native end-to-end audio understanding & generation.
- **[kyutai-labs/moshi](https://github.com/kyutai-labs/moshi)** — Full-duplex spoken dialogue foundation model (listening and speaking simultaneously with ~200ms theoretical latency) and Mimi neural audio codec.
- **[Qwen2.5-Omni / Qwen3-Omni](https://github.com/QwenLM)** — End-to-end multimodal foundation models processing text, image, audio, and video with streaming speech output.
- **[OpenAI Realtime API](https://platform.openai.com/docs/guides/realtime)** & **[Google Gemini Live API](https://ai.google.dev/)** — Commercial native audio-to-audio streaming APIs powering sub-second conversational voice agents.
- **[Google Gemini Decision 2 (Audio Routing)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)** — Evaluates and routes raw customer-support call audio directly in 120–170ms **without a separate STT/ASR step**.

---

## AI Music & Sound Generation

- **[Google DeepMind Lyria 4](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)** — Full 5-minute song composition, hum-to-song audio conditioning, timestamped section editing, and single-instrument stem replacement (`$0.10/request` in Gemini API & Google Flow Music).
- **[Diffusers.js](https://huggingface.co/blog/diffusersjs)** — Open-source browser-native WebGPU library for running local image, video, and music generation directly in the browser.
- **[ACE-Step / YuE / Suno / Udio Ecosystem](https://huggingface.co/models?pipeline_tag=text-to-audio)** — Open-weight and commercial frontier music & sound-effect foundation models.

---

## End-to-End Local Voice Studios & Tools

- **[debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)** — ★ 128K+ Open-source, fully local ElevenLabs alternative featuring voice cloning, voice design, and video dubbing.
- **[DrewThomasson/ebook2audiobook](https://github.com/DrewThomasson/ebook2audiobook)** — ★ 20K+ Convert e-books into audiobooks across 50+ TTS engines and 1,696 languages with voice cloning.
- **[abus-aikorea/voice-pro](https://github.com/abus-aikorea/voice-pro)** — ★ 13K+ All-in-one Gradio WebUI integrating Edge-TTS, Kokoro, Whisper, and zero-shot voice cloning.

---

## Deep Dives & Guides

- **[Phonon 开源超小语音模型：最小 12MB，1 毫秒开口离线克隆](https://www.blueleap.pro/news/phonon-small)** — Deep dive into Gradium Phonon 4.5M / 6.8M / 13M on-device TTS benchmarks & Rust deployment.
- **[谷歌发布 Lyria 4：5 分钟编曲，哼唱成曲还能单改乐器](https://www.blueleap.pro/news/google-lyria-4)** — Technical walkthrough of Lyria 4's timestamped editing, stem swapping, and API specs.


---

## Related Awesome Lists

- [Awesome-SkyDive](https://github.com/sleep2agi/Awesome-SkyDive) — OpenAI Skydive & open-source real-time voice + video-streaming desktop agents.
- [Awesome-Decision-Models](https://github.com/sleep2agi/Awesome-Decision-Models) — System One / Decision Models, single-pass calibrated APIs, open-weight routers & tabular predictors.
- [Awesome-Computer-Use](https://github.com/sleep2agi/Awesome-Computer-Use) — Desktop & mobile CUAs, GUI grounding models, OS harnesses, sandboxes & OSWorld benchmarks.
- [Awesome-Browser-Use](https://github.com/sleep2agi/Awesome-Browser-Use) — Browser-Use agents, MCP/CLI browser drivers, headless/stealth infra & web extraction engines.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, **Sleep2AGI** has waived all copyright and related or neighboring rights to this work.
