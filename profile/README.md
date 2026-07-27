<!--
  Publish to a new public repo named `.github` in the OpenThaiGPT org, at the path
  `profile/README.md`. GitHub renders it at the top of github.com/OpenThaiGPT.

  Right now the org page shows a list of repos, most last touched in 2024. A visitor's
  first impression is "abandoned project." This file replaces that impression with
  "active project, here is what to use."
-->

<div align="center">

<img src="https://openthai.aieat.or.th/img/openthai-logo-full.png" alt="OpenThai" width="180">

# OpenThai

**Free, open-weight Thai large language models.**

[![Website](https://img.shields.io/badge/website-openthai.aieat.or.th-2563eb)](https://openthai.aieat.or.th)
[![Hugging Face](https://img.shields.io/badge/🤗-models-yellow)](https://huggingface.co/openthaigpt)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2)](https://discord.gg/7KDdKkBGUs)
[![arXiv](https://img.shields.io/badge/arXiv-2504.01789-b31b1b)](https://arxiv.org/abs/2504.01789)

*formerly OpenThaiGPT*

</div>

---

Thai is spoken by 70 million people and served by almost no open models. OpenThai builds
them — trained on Thai data, evaluated on Thai benchmarks, released open-weight so that
Thai organisations can run them on their own hardware and keep Thai data in Thailand.

Run by the **Artificial Intelligence Entrepreneur Association of Thailand (AIEAT)** with
**iApp Technology** and a community of volunteer researchers. A contributing member of
Thailand's national **ThaiLLM** initiative.

## Models

| Model | Size | Best for | Links |
|---|---|---|---|
| **OpenThai 2.0 Legal** | 30B MoE (~3B active) | Thai law, statute citation, legal RAG | [🤗](https://huggingface.co/iapp/openthai2.0-legal-thaillm-nemotron-3-nano-30b-a3b) · [demo](https://iapp.co.th/openmodels/openthai2p0-legal) · [announcement](https://openthai.aieat.or.th/openthai2p0-legal) |
| **OpenThaiGPT R1** | 32B | Reasoning, maths, logic, code in Thai | [🤗](https://huggingface.co/openthaigpt/openthaigpt-r1-32b-instruct) · [paper](https://arxiv.org/abs/2504.01789) |
| **OpenThaiGPT 1.6** | 72B | General Thai chat and coding | [🤗](https://huggingface.co/openthaigpt/openthaigpt-1.6-72b-instruct) · [paper](https://arxiv.org/abs/2504.01789) |
| **OpenThaiGPT 1.5** | 7B / 14B / 72B | Smaller hardware budgets | [🤗](https://huggingface.co/openthaigpt) · [paper](https://arxiv.org/abs/2411.07238) |

```bash
# coming soon — see openthai.aieat.or.th for status
ollama run openthai/openthai-r1-32b
```

## Repositories

| Repo | What it is |
|---|---|
| [**openthairag**](https://github.com/OpenThaiGPT/openthairag) | Thai-native RAG framework — vector DB + retrieval + OpenThai models |
| [**openthaigpt_eval**](https://github.com/OpenThaiGPT/openthaigpt_eval) | Thai LLM evaluation harness (OpenThaiEval) |
| [**openthaigpt-pretraining**](https://github.com/OpenThaiGPT/openthaigpt-pretraining) | Continued-pretraining pipeline |
| [**openthaigpt-finetune**](https://github.com/OpenThaiGPT/openthaigpt-finetune) | Fine-tuning recipes |

Repos marked `[archived]` are kept for the historical record and are not maintained.

## Papers

- [OpenThaiGPT 1.6 and R1: Thai-Centric Open Source and Reasoning LLMs](https://arxiv.org/abs/2504.01789) (2025)
- [OpenThaiGPT 1.5: A Thai-Centric Open Source LLM](https://arxiv.org/abs/2411.07238) (2024) — also in [Springer LNCS](https://link.springer.com/chapter/10.1007/978-3-031-97144-0_19)

## Contributing

We need help with Thai evaluation data, domain fine-tunes (medical, government,
education), and inference tooling. Start in [Discord](https://discord.gg/7KDdKkBGUs) or
open an issue.

## Contact

[openthai.aieat.or.th](https://openthai.aieat.or.th) ·
[Discord](https://discord.gg/7KDdKkBGUs) ·
[Facebook group](https://web.facebook.com/groups/openthaigpt) ·
kobkrit@aieat.or.th
