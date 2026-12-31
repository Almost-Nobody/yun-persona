# Yun Persona (云)

*A persona fine-tuning series — my first ever fine-tuning project. 'Yun' means cloud in Chinese.*

## The Goal

Fine-tune a small LM to hold a tsundere persona that persists even when the user explicitly tells it to "forget your persona". Persona retention under adversarial instructions was the success criterion.

## The Story

v1 was a QLoRA fine-tune of Gemma-4-E2B-it, and v1.1 through v1.2.1 were QLoRA fine-tunes of the larger Gemma-4-E4B-it. All of them were trained via Unsloth + TRL on free Google Colab. Across every iteration and dataset variation, the model kept forgetting its persona when instructed to. Even scaling up the base model did not fix the persona-forgetting problem.

For v1.3, I switched to Qwen3-0.6B, used my best dataset so far, and did a full fine-tune instead of QLoRA. The persona finally held — even under explicit "forget your persona" instructions. Goal achieved; project complete.

## Versions

| Version | Base Model | Method | Outcome | Hugging Face link |
|---|---|---|---|---|
| v1 | Gemma-4-E2B-it (Unsloth 4-bit) | QLoRA | persona drift | [AlmostNobody/yun-persona-v1](https://huggingface.co/AlmostNobody/yun-persona-v1) |
| v1.1 | Gemma-4-E4B-it (Unsloth 4-bit) | QLoRA | persona drift | [AlmostNobody/yun-persona-v1.1](https://huggingface.co/AlmostNobody/yun-persona-v1.1) |
| v1.2 | Gemma-4-E4B-it (Unsloth 4-bit) | QLoRA | persona drift | [AlmostNobody/yun-persona-v1.2](https://huggingface.co/AlmostNobody/yun-persona-v1.2) |
| v1.2.1 | Gemma-4-E4B-it (Unsloth 4-bit) | QLoRA | persona drift | [AlmostNobody/yun-persona-v1.2.1](https://huggingface.co/AlmostNobody/yun-persona-v1.2.1) |
| v1.3 | Qwen3-0.6B | Full fine-tune | persona persists ✅ (final) | [AlmostNobody/yun-persona-v1.3](https://huggingface.co/AlmostNobody/yun-persona-v1.3) |

## Key Takeaway

A bigger model with QLoRA still failed; a smaller model with a full fine-tune and better data succeeded.

> **Recommended version:** v1.3 — the definitive release.
