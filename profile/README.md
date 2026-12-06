<!--
  Source of github.com/OpenThaiGPT/.github → profile/README.md (shown at the top of
  github.com/OpenThaiGPT). Keep it in step with the live openthai.ai homepage: the same
  models, wording and links. Last synced with openthai.ai on 6 Dec 2026, 15:05 Bangkok (image 20261206-qwen4e).
-->

<div align="center">

<img src="https://openthai.ai/img/openthai-logo-white.png" alt="OpenThai" width="200">

# OpenThai

**Open-weight Thai language models you can download and run yourself.**

*AI that understands Thai, and belongs to everyone. Formerly OpenThaiGPT.*

[![Website](https://img.shields.io/badge/website-openthai.ai-2563eb)](https://openthai.ai/en/)
[![Leaderboard](https://img.shields.io/badge/Thai_AI-leaderboard-0f766e)](https://openthai.ai/en/leaderboard/)
[![Hugging Face](https://img.shields.io/badge/🤗-models-yellow)](https://huggingface.co/openthaigpt)
[![Ollama](https://img.shields.io/badge/Ollama-openthai-black)](https://ollama.com/openthai)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2)](https://discord.gg/ckf7xScbJ8)

</div>

---

Every OpenThai model is published with open weights, free to download for research and for
commercial use under each model's licence. No API bill.

```bash
ollama run openthai/openthai2.0-qwen3.8-27b
```

Requires [Ollama](https://ollama.com), free on Windows, macOS and Linux. Don't want to install
anything? [Chat with OpenThai 2.0 in your browser](https://chinda3.iapp.co.th), free.

## Use these today

The models we actively maintain. Most can be tried in a browser or through an API first.

| | Model | Size | Best for | Get it |
|---|---|---|---|---|
| 🚀 | [**OpenThai 2.0**](https://openthai.ai/en/openthai2p0) | 27B | Thai chat, Thai documents and handwriting, agents and tool use | [🤗](https://huggingface.co/iapp/openthai2.0-qwen3.8-27b) · [Ollama](https://ollama.com/openthai/openthai2.0-qwen3.8-27b) · [chat](https://chinda3.iapp.co.th) |
| 💬 | [**OpenThai2.2-Qwen4-35b-a3b**](https://openthai.ai/en/openthai2p2-qwen4) | 35B (3B active) | Thai and English answers, without stray Chinese words inside them | [🤗](https://huggingface.co/iapp/OpenThai2.2-Qwen4-35b-a3b) |
| ⚖️ | [**OpenThai 2.0 Legal**](https://openthai.ai/en/openthai2p0-legal) | 30B MoE (~3B active) | Thai law: answers with the exact law name and section number as JSON, ready for RAG | [🤗](https://huggingface.co/iapp/openthai2.0-legal-thaillm-nemotron-3-nano-30b-a3b) · [Ollama](https://ollama.com/openthai/openthai-2.0-legal) · [try](https://iapp.co.th/openmodels/openthai2p0-legal) |
| ⚡ | [**OpenThai 2.1 Bolt 74B-A9B**](https://openthai.ai/en/openthai2p1-bolt) | 74B (9B active) | Thai chat that reads images and calls tools; weights as BF16, FP8, NVFP4 and GGUF | [🤗](https://huggingface.co/iapp/OpenThai2.1-Nemotron-3.5-Bolt-74B-A9B) |
| ⚡ | [**OpenThai 2.1 Bolt E4B**](https://openthai.ai/en/openthai2p1-bolt) | 8B (4B effective) | Thai on your own computer: a 5.30 GB GGUF for llama.cpp that calls tools | [🤗](https://huggingface.co/iapp/OpenThai2.1-Nemotron-3.5-Bolt-E4B) |
| 🎯 | [**OpenThai-SystemOne**](https://openthai.ai/en/openthai-systemone) | 0.8B | Typed answers with a confidence score in one pass: classification, sentiment, agent actions | [🤗](https://huggingface.co/iapp/OpenThai-SystemOne) · [code](https://github.com/iapp-technology/openthai-systemone) · [try](https://iapp.co.th/docs/llm/openthai-systemone) |
| 📄 | [**OpenThai 2.2 OCR Markdown**](https://openthai.ai/en/openthai2p2-ocr#ocr-markdown) | 0.6B | Thai document pages and phone photos to Markdown; tables stay tables | [🤗](https://huggingface.co/iapp/OpenThai2.2-OCR-Markdown-20261127) · [API](https://iapp.co.th/docs/ocr/document-markdown) |
| 🔤 | [**OpenThai 2.2 OCR Text**](https://openthai.ai/en/openthai2p2-ocr#ocr-text) | 8 MB | Thai OCR on a CPU, offline, no GPU | [🤗](https://huggingface.co/iapp/OpenThai2.2-OCR-Text-20261127) · [API](https://iapp.co.th/docs/ocr/document) |
| 🎙️ | [**OpenThai 2.1 ASR Streaming**](https://openthai.ai/en/openthai2p1-asr-streaming) | 0.64B | Thai speech to text while people are still talking, 80–1120 ms behind the voice; more English words in Latin letters | [🤗](https://huggingface.co/iapp/OpenThai2.1-ASR-Streaming-20261202) · [API (runs 2.0)](https://iapp.co.th/docs/speech/speech-to-text/realtime) |
| 🎧 | [**OpenThai 2.1 ASR Edge**](https://openthai.ai/en/openthai2p1-asr-edge) | 33M · 133 MB | Thai speech to text for recordings on a CPU, no GPU; understands the Isan dialect | [🤗](https://huggingface.co/iapp/OpenThai2.1-ASR-Edge-20261205) · [API](https://iapp.co.th/docs/speech/speech-to-text/edge) |
| 🧩 | [**OpenThai 2.0 NLP Core Lite**](https://openthai.ai/en/openthai2p0-nlp-core-lite) | 26.5M | All core Thai NLP on one CPU thread: sentences, words, POS tags, named entities, parse trees | [PyPI](https://pypi.org/project/openthai2-0-nlp-core-lite/) |

ASR Streaming 2.1 and ASR Edge are under the OpenThai Community License: free commercial use
for organisations earning USD 10 million a year or less.

**Earlier generations**, still downloadable and still in real use:
[OpenThaiGPT 1.6 72B](https://huggingface.co/openthaigpt/openthaigpt-1.6-72b-instruct) ·
[OpenThaiGPT R1 32B](https://huggingface.co/openthaigpt/openthaigpt-r1-32b-instruct) ·
[OpenThaiGPT 1.5 7B / 14B / 72B](https://huggingface.co/openthaigpt/openthaigpt1.5-7b-instruct) ·
[OpenThaiGPT 1.0 7B / 13B / 70B](https://huggingface.co/openthaigpt/openthaigpt-1.0.0-7b-chat)

How they compare with other Thai models, task by task and with sources:
[openthai.ai/leaderboard](https://openthai.ai/en/leaderboard/).

## Who runs OpenThai

Government agencies, companies and developers use these models in production, each listed
with a link you can check: [openthai.ai/usecases](https://openthai.ai/en/usecases).
Built something on OpenThai? [Add it here](https://github.com/OpenThaiGPT/usecases/issues/new/choose),
and apps on OpenThai OCR or ASR get a badge at [openthai.ai/powered-by](https://openthai.ai/en/powered-by).

## Repositories

| Repo | What it is |
|---|---|
| [**usecases**](https://github.com/OpenThaiGPT/usecases) | Submit what you built with OpenThai, listed on openthai.ai |
| [**openthairag**](https://github.com/OpenThaiGPT/openthairag) | Thai retrieval-augmented generation (RAG) framework: vector database, retrieval and an OpenThai model ([guide](https://openthai.ai/en/openthairag)) |
| [**openthaigpt_eval**](https://github.com/OpenThaiGPT/openthaigpt_eval) | Thai LLM evaluation sets (OpenThaiEval) |
| [**openthaigpt1.5_api_examples**](https://github.com/OpenThaiGPT/openthaigpt1.5_api_examples) | API examples for OpenThaiGPT 1.5 |

The newer models' code lives with their weights on Hugging Face, and SystemOne's at
[iapp-technology/openthai-systemone](https://github.com/iapp-technology/openthai-systemone).
Repositories last updated in 2023 and 2024 are kept for the record.

## Papers

- [OpenThaiGPT 1.6 and R1: Thai-Centric Open Source and Reasoning Large Language Models](https://arxiv.org/abs/2504.01789) (2025)
- [OpenThaiGPT 1.5: A Thai-Centric Open Source Large Language Model](https://arxiv.org/abs/2411.07238) (2024) · [Springer LNCS](https://link.springer.com/chapter/10.1007/978-3-031-97144-0_19)

## Join the community

More than 360 people who use and build OpenThai talk on [Discord](https://discord.gg/ckf7xScbJ8):
a help forum, a channel for every model (LLM · Legal · SystemOne · OCR · ASR · NLP Core), and
release alerts. There is also a [Facebook group](https://web.facebook.com/groups/openthaigpt).
Want to help build it? [Volunteer with us](https://openthai.ai/en/join-us).

## Who builds this

OpenThai (formerly OpenThaiGPT) is developed by iApp and launched with AIEAT (the AI
Entrepreneur Association of Thailand), with a community of volunteer developers, on GPUs
donated by Siam AI Cloud and research funding from PMUC.
[Contact us](https://openthai.ai/en/contact).

---

<div align="center">

*OpenThai (formerly OpenThaiGPT) · Developed by iApp, launched with AIEAT · [openthai.ai](https://openthai.ai/en/)*

</div>
