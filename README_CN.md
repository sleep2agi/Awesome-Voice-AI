# Awesome Voice AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](./README.md) | **简体中文**

> 精选 **2025–2026 语音 AI 与多模态音频开源及前沿生态**：涵盖 1ms 端侧超轻量语音合成（TTS）、零样本声音克隆、实时语音智能体框架、流式语音识别（ASR）、端到端全双工语音模型与 AI 音乐编曲。

## 目录

- [超轻量与端侧极速 TTS](#超轻量与端侧极速-tts)
- [开源 TTS 与零样本声音克隆](#开源-tts-与零样本声音克隆)
- [实时语音 Agent 编排框架](#实时语音-agent-编排框架)
- [语音识别（ASR）、转写与说话人分离](#语音识别asr转写与说话人分离)
- [全双工 Speech-to-Speech 与全模态音频模型](#全双工-speech-to-speech-与全模态音频模型)
- [AI 音乐与音效生成](#ai-音乐与音效生成)
- [端到端本地语音工作台与工具](#端到端本地语音工作台与工具)
- [深度解析与实战指南](#深度解析与实战指南)
- [相关 Awesome 系列仓库](#相关-awesome-系列仓库)

---

## 超轻量与端侧极速 TTS

- **[Gradium Phonon Small (`4.5M / 6.8M / 13M`)](https://huggingface.co/blog/phonon-small)** — 前 Kyutai/Moshi 核心团队推出的极致端侧英文 TTS。最小仅 **11.5 MB**（Q8 量化且含 2.71M Mimi 解码器），在 Apple M5 Pro 单核 CPU 上实现 **1 ms 首音延迟**（93.5× 实时率），树莓派 5 仅 **12 ms**；Phonon 13M 在盲测自然度 Elo（`1563`）击败 Kokoro 82M 与 NVIDIA Magpie 357M。配套 Rust 推理引擎：**[gradium-ai/xn-ptts](https://github.com/gradium-ai/xn-ptts)**。
- **[hexgrad/kokoro](https://github.com/hexgrad/kokoro)** — 社区最受欢迎的 82M 参数开源权重 TTS（`Apache-2.0`），兼顾极速本地 CPU/GPU 合成与自然听感。
- **[rhasspy/piper](https://github.com/rhasspy/piper)** — 专为树莓派与嵌入式边缘设备优化的极速本地神经 TTS 系统。

---

## 开源 TTS 与零样本声音克隆

- **[OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM)** — ★ 44K+ `VoxCPM2`：无 Tokenizer 架构的多语种语音合成基座模型，支持高保真语音生成、音色设计与逼真声音克隆。
- **[QwenLM/Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)** — ★ 15K+ 阿里云通义千问团队开源 TTS 系列，具备出色的多语言稳定性与表现力韵律控制。
- **[FunAudioLLM/CosyVoice](https://github.com/FunAudioLLM/CosyVoice)** — 多语种零样本声音克隆、跨语种合成与自然语言指令情绪控制语音生成（`CosyVoice 2 / 3`）。
- **[bilibili/GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS)** — ★ 64K+ 少样本声音克隆与 TTS 王牌开源项目，仅需 5 秒零样本或 1 分钟微调音频即可获得高还原度音色。
- **[k2-fsa/OmniVoice](https://github.com/k2-fsa/OmniVoice)** — ★ 18K+ 覆盖 **600+ 种语言**的高质量开源声音克隆 TTS。
- **[myshell-ai/OpenVoice](https://github.com/myshell-ai/OpenVoice)** — ★ 38K+ 即时声音克隆（MIT & MyShell），支持对情绪、口音、节奏与语调的细粒度控制。
- **[fishaudio/fish-speech](https://github.com/fishaudio/fish-speech)** — 采用 Dual-AR 架构的一线多语种 TTS 与克隆方案，中/英/日自然度口碑极佳。
- **[SWivid/F5-TTS](https://github.com/SWivid/F5-TTS)** — 基于 Flow Matching 的非自回归零样本 TTS，兼顾流畅度与音色保真度。
- **[resemble-ai/chatterbox](https://github.com/resemble-ai/chatterbox)** — 支持情绪张力调节并内置隐形音频水印的开源表现力 TTS。
- **[nari-labs/dia](https://github.com/nari-labs/dia)** — 1.6B 原生对话式 TTS，可直接生成带笑声、咳嗽等非言语细节的多人自然对话。
- **[SesameAILabs/csm](https://github.com/SesameAILabs/csm)** — 对话语音模型（CSM-1B），能结合上下文生成极富临场感的自然口语回复。

---

## 实时语音 Agent 编排框架

- **[pipecat-ai/pipecat](https://github.com/pipecat-ai/pipecat)** — ★ 17K+ 头部开源 Python 实时语音与多模态 Agent 框架（Daily 维护），原生支持 WebRTC、VAD、话轮切换与 Decisions API 路由。
- **[livekit/agents](https://github.com/livekit/agents)** — ★ 15K+ 生产级 WebRTC 框架，专为构建超低延迟实时音视频 AI Agent 打造。
- **[QwenAudio/qwen-audio-agent](https://github.com/QwenAudio/qwen-audio-agent)** — 让 AI Agent 边对话、边干活、保持实时在线的语音运行时。
- **[GetStream/Agents](https://github.com/GetStream/Agents)** — 高性能 Go 后端与多语言 SDK，覆盖文本、语音与视频实时 Agent。
- **[pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai)** — ★ 21K+ 强类型 Python Agent 框架，原生集成实时语音与结构化决策能力。

---

## 语音识别（ASR）、转写与说话人分离

- **[openai/whisper](https://github.com/openai/whisper)** 与 **[ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp)** — 行业标准多语种 ASR 基座及极速 C++/Metal/CUDA 本地推理引擎。
- **[m-bain/whisperX](https://github.com/m-bain/whisperX)** — ★ 26K+ 高速批处理 Whisper，结合强制音素对齐提供精准词级时间戳与说话人分离（Diarization）。
- **[QuentinFuxa/WhisperLiveKit](https://github.com/QuentinFuxa/WhisperLiveKit)** — ★ 11K+ 本地实时流式 ASR、说话人分离、同声传译，并兼容 OpenAI / Deepgram 接口协议。
- **[Google Gemini Transcribe 1](https://blog.google/technology/ai/)** — 原生长音频转写模型，单次处理长达 **8 小时连续音频**并输出高质量说话人切分与排版。
- **[wenet-e2e/wenet](https://github.com/wenet-e2e/wenet)** 与 **[PaddlePaddle/PaddleSpeech](https://github.com/PaddlePaddle/PaddleSpeech)** — 面向生产的中英文流式 ASR 与语音工具箱。

---

## 全双工 Speech-to-Speech 与全模态音频模型

- **[Salesforce SOV-Omni](https://huggingface.co/Salesforce)** — 开源全模态语音模型，在三项主流开源语音基准登顶，支持端到端音频理解与生成。
- **[kyutai-labs/moshi](https://github.com/kyutai-labs/moshi)** — 全双工口语对话基座（支持边听边说，理论延迟 ~200ms）及开源神经音频编解码器 Mimi。
- **[Qwen2.5-Omni / Qwen3-Omni](https://github.com/QwenLM)** — 统一处理文本、图像、音频与视频并支持流式语音输出的端到端全模态大模型。
- **[OpenAI Realtime API](https://platform.openai.com/docs/guides/realtime)** 与 **[Google Gemini Live API](https://ai.google.dev/)** — 商业级原生音频到音频流式 API，驱动亚秒级实时语音交互。
- **[Google Gemini Decision 2（原始音频路由）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)** — **无需单独挂载 STT/ASR**，直接在 120–170ms 内对原始客服通话音频做意图路由与合规判定。

---

## AI 音乐与音效生成

- **[Google DeepMind Lyria 4](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)** — 支持完整 5 分钟编曲、哼唱成曲、按时间戳局部改段落与单乐器轨替换（Gemini API `$0.10/次`，已接入 Google Flow Music）。
- **[Diffusers.js](https://huggingface.co/blog/diffusersjs)** — 开源浏览器原生 WebGPU 推理库，直接在网页端离线跑生图、生视频与音乐生成。
- **[ACE-Step / YuE / Suno / Udio 生态](https://huggingface.co/models?pipeline_tag=text-to-audio)** — 开源权重与商业级前沿音乐及音效基座模型。

---

## 端到端本地语音工作台与工具

- **[debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)** — ★ 128K+ 全本地开源 ElevenLabs 平替，一站式整合声音克隆、音色设计与视频配音。
- **[DrewThomasson/ebook2audiobook](https://github.com/DrewThomasson/ebook2audiobook)** — ★ 20K+ 电子书转有声书利器，接入 50+ TTS 引擎、覆盖 1,696 种语言并支持声音克隆。
- **[abus-aikorea/voice-pro](https://github.com/abus-aikorea/voice-pro)** — ★ 13K+ 一体化 Gradio WebUI，集成 Edge-TTS、Kokoro、Whisper 与零样本声音克隆。

---

## 深度解析与实战指南

- **[Phonon 开源超小语音模型：最小 12MB，1 毫秒开口离线克隆](https://www.blueleap.pro/news/phonon-small)** — 深度拆解 Gradium Phonon 4.5M / 6.8M / 13M 端侧评测与 Rust 部署实测。
- **[谷歌发布 Lyria 4：5 分钟编曲，哼唱成曲还能单改乐器](https://www.blueleap.pro/news/google-lyria-4)** — 实测拆解 Lyria 4 的时间戳局部编辑、单轨换乐器与 API 规格。

---

## 相关 Awesome 系列仓库

- [Awesome-SkyDive](https://github.com/sleep2agi/Awesome-SkyDive/blob/main/README_CN.md) — OpenAI Skydive 与实时语音+视频流桌面操控开源平替全景。
- [Awesome-Decision-Models](https://github.com/sleep2agi/Awesome-Decision-Models/blob/main/README_CN.md) — Decision 决策大模型（System 1 快脑层）、开源路由引擎与结构化表格预测模型。
- [Awesome-Computer-Use](https://github.com/sleep2agi/Awesome-Computer-Use/blob/main/README_CN.md) — 桌面与移动端 Computer-Use Agent、GUI 定位模型、OS 沙盒与 OSWorld 榜单。
- [Awesome-Browser-Use](https://github.com/sleep2agi/Awesome-Browser-Use/blob/main/README_CN.md) — Browser-Use 智能体、浏览器 MCP/CLI 驱动、无头反检测基建与网页抽取引擎。

---

## 许可协议

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

在法律允许的最大范围内，**Sleep2AGI** 放弃对本整理清单的一切著作权及相关权利（CC0-1.0 公共领域贡献）。
