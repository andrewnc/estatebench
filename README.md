# EstateBench (December 2026)

**Why Ten Frontier AI Models Missed a $90 Fastmail Receipt** — Evaluating a 439M local offline multimodal decision model (**[EstateDrawer](https://estatedrawer.com/)**, built on `EmbeddingGemma 2`) against 13 December 2026 cloud frontier LLMs and dedicated Decision APIs on realistic personal-computer estate document discovery.

- **Full write-up:** [estatedrawer.com/blog/estatebench/](https://estatedrawer.com/blog/estatebench/)
- **Architecture post:** [How We Built an On-Device Multimodal Decision Model on Gemma](https://estatedrawer.com/blog/on-device-gemma-decision-model/)
- **Software comparisons:** [Best Software to Scan a Deceased Parent's Computer (2026)](https://estatedrawer.com/compare/best-software-to-scan-deceased-parents-computer/)
- **Desktop binaries (macOS & Windows):** [andrewnc/estatedrawer-releases](https://github.com/andrewnc/estatedrawer-releases)

---

## Key Finding

Across **226 strictly held-out real binary files** (`98` estate positives + `128` hard decoys across 5 messy folders: `Documents_Family`, `Downloads_Messy`, `Intl_UK_CA_AU_NZ`, `Mail_Realistic`, and `taxman`, with **zero OCR** and Page-1 PDFium JPEG vision attached on low-text/scanned files):

- **Every single model** caught the obvious "Hollywood" documents (signed Last Will & Testament, Fidelity rollover IRA, county property deed, filed Form 1040) and achieved **0.00% false positives** across all 128 decoys.
- **10 of 13 cloud models**—including GPT-6.3 Astra (`$40.75/10k`), Claude Fable 5.2 (`$73.63/10k`), Gemini 4 Carbon (`$22.57/10k`), Gemini 4 Helium (`$12.77/10k`), Grok 4.7 (`$27.69/10k`), Qwen4 Max (`$8.40/10k`), Gemma 4 31B, DeepSeek V4.1 Flash, TypeSafe Jev 1.16, and Gemini Decision 1—told an estate executor to discard this 14-line email:

```text
From: Fastmail Billing <billing@fastmail.com>
To: Martin Halvorsen <martin.halvorsen@fastmail.com>
Subject: Receipt for your Fastmail Duo annual renewal (#FM-2025-44109)

Thank you for renewing your Fastmail Duo plan!
- Account Owner: martin.halvorsen@fastmail.com
- Custom Domain Hosted: halvorsenfamily.org
- Amount Paid: $90.00 USD (valid through Feb 10, 2026)
- Payment Method: Visa ending in 7714
```

When someone passes away and the bank freezes Visa ending in `7714`, `halvorsenfamily.org` expires—breaking password-reset access to banks, brokerages, tax portals, and utilities tied to that inbox.

**EstateDrawer's local 439M `EmbeddingGemma 2` model** (627 MB 8-bit MLX on Apple Silicon; 583 MB INT8 ONNX on CPU) caught all `98 / 98` estate files with `0 / 128` false positives in **49 ms/file** at **$0.00** and **0 bytes uploaded**.

---

## Benchmark Charts

### 1. Accuracy (F1 Score, N = 226, Zero OCR)

![EstateBench Accuracy Comparison](charts/estatebench-accuracy.png)

### 2. Speed vs. Cost per 10,000 Files

![EstateBench Speed vs Cost](charts/estatebench-speed-vs-cost.png)

---

## Full 15-Model Results Table (`results/estatebench_dec2026_results.json`)

All models achieved **0 / 128 false positives (0.00% FPR)**.

| Model | OpenRouter / Local ID | Category | F1 | Missed (of 98) | Mean Latency | Cost / 10k Files |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: |
| **EstateDrawer (EG2-439M · MLX Q8)** | `local/mlx` (Apple M5 Pro) | Local Offline | **100.00%** | **0** | **49 ms** | **$0.00** |
| **EstateDrawer (EG2-439M · ONNX CPU)** | `local/onnx` (CPU INT8) | Local Offline | **100.00%** | **0** | **445 ms** | **$0.00** |
| GPT-6.2 Sol | `openai/gpt-6.2-sol` | Frontier LLM | 100.00% | 0 | 852 ms | $10.24 |
| Gemini Decision 2 | `google/gemini-decision-2-20261215` | Decision API | 99.49%† | 1 | 330 ms | $0.51 |
| Gemma 4 31B | `google/gemma-4-31b-it` | Open Weight | 99.49% | 1 | 450 ms | $0.63 |
| Gemini 4 Helium | `google/gemini-helium` | Fast LLM | 99.49% | 1 | 1,121 ms | $12.77 |
| GPT-6.3 Astra | `openai/gpt-6.3-astra` | Frontier LLM | 99.49% | 1 | 1,173 ms | $40.75 |
| Gemini 4 Carbon | `google/gemini-4-carbon` | Frontier LLM | 98.97% | 2 | 4,387 ms | $22.57 |
| Claude Fable 5.2 | `anthropic/claude-fable-5.2` | Frontier LLM | 98.96%‡ | 2 (+2 err) | 1,897 ms | $73.63 |
| Jev 1.16 | `typesafe/jev-1.16-20261216` | Decision API | 98.45%† | 3 | 199 ms | $0.16 |
| Claude Haiku 5.5 | `anthropic/claude-haiku-5.5` | Fast LLM | 98.45% | 3 | 517 ms | $0.75 |
| Qwen4 Max | `qwen/qwen4-max` | Frontier LLM | 97.92% | 4 | 1,459 ms | $8.40 |
| DeepSeek V4.1 Flash | `deepseek/deepseek-v4.1-flash-1214` | Fast LLM | 96.84% | 6 | 514 ms | $0.35 |
| Gemini Decision 1 | `google/gemini-decision-1-20261111` | Decision API | 96.30%† | 7 | 361 ms | $0.54 |
| Grok 4.7 | `x-ai/grok-4.7` | Frontier LLM | 96.30% | 7 | 2,531 ms | $27.69 |

- † Scored at the default `p >= 0.50` cutoff. Because dedicated Decision APIs return calibrated probabilities, **Gemini Decision 2** (`max decoy 0.027` vs. `min positive 0.342`, 12× margin) and **TypeSafe Jev 1.16** (`0.04` vs. `0.35`) both reach **100.00% F1** with one threshold adjustment.
- ‡ Even after retrying initial low-token empties at `max_tokens=512`, Claude Fable 5.2 returned 2 empty completions (1 positive, 1 negative) and is scored on 224 valid responses (`95/97` positives).
- Separate human-clutter stress check: the exact same local 8-bit MLX checkpoint scored **0 / 2,997 false positives (`0.000%` FPR)** in `36.19s` (`82.8 docs/s`).

---

## Honest Caveats

1. **Zero-shot vs. domain-trained is not an IQ test:** Cloud models saw a single ~125-word zero-shot rubric (`prompts/rubric.json`); EstateDrawer's 439M decision head was trained specifically on `O(1M)` synthetic and real files modeling executor edge cases. Adding one sentence about custom-domain email hosting and utility autopay would lift most frontier models here to 100%.
2. **Cloud Decision APIs tie 100% under threshold tuning:** If your use case permits uploading files to a cloud API, `Jev 1.16` (`$0.16/10k`) and `Gemini Decision 2` (`$0.51/10k`) make calling chat LLMs for classification obsolete. EstateDrawer runs locally because families won't upload a deceased parent's hard drive to any API.
3. **`N = 226` scope:** Exercises PDFs, un-OCRed scanned PDFs, DOCX, XLSX, EML, HTML, CSV, TXT, and UK/CA/AU/NZ documents, but no local file scanner can read password-protected PDFs, illegible handwriting, or purely web-only accounts with zero local trace.
4. **Latency comparison:** Local batched M5 Pro inference vs. single-stream OpenRouter API latency; cloud APIs can parallelize requests to reduce wall-clock time (at identical dollar cost), while older Intel Macs and Windows CPUs run closer to the ONNX CPU row (`445 ms/file`).

---

## Repository Contents

- `results/estatebench_dec2026_results.json` — Complete measured summary metrics, token counts, costs, latencies, and false-negative filenames across all 15 runs (`$4.48` total OpenRouter spend).
- `prompts/rubric.json` — Exact verbatim `SYSTEM_PROMPT`, `DECISION_INSTRUCTIONS`, and input/image preprocessing spec.
- `charts/` — High-resolution `2400×1680` PNG charts.

MIT License. Built by [EstateDrawer](https://estatedrawer.com/).
