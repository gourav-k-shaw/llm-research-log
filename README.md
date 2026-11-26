# llm-research-log

My research notebook: notes, derivations, small code, experiments and drafts, on the path from backend engineer to ML systems researcher.

**Positioning:** I treat ML like a production system. Break it, measure it, explain it.

This repo is the source of truth. Every stage ends in one published showcase artifact, and write-ups always link back here.

## Map

| Folder | What lives here |
| --- | --- |
| `00-meta/` | How I work, templates, glossary, compute ledger |
| `01-math-and-classical-ml/` | Linear algebra, probability, optimization, classical ML |
| `02-deep-learning-mechanics/` | Backprop, normalization, optimizers, training debugging |
| `03-transformers-and-llms/` | Attention, tokenizers, pretraining, post-training, scaling laws |
| `04-ai-engineering/` | RAG, agents, evals, fine-tuning, production LLM apps |
| `05-ml-systems-and-efficiency/` | Parallelism, kernels, inference serving, quantization |
| `06-research/` | Paper notes, reproductions, reading list, open questions, PRs |
| `07-applying/` | Public-safe targets and portfolio index |
| `08-interview-prep/` | Coding, system design, behavioral |
| `predictions/` | Predict-then-measure log |
| `experiments/` | One folder per run, linked to W&B |
| `writing/` | Drafts, published posts, post ideas |

## Progress

See [PROGRESS.md](PROGRESS.md).

| Stage | Status | Showcase |
| --- | --- | --- |
| 1 Math and classical ML | not started | Derivation Cards |
| 2 Deep learning mechanics | not started | Loss Curve Field Guide |
| 3 Transformers and LLMs | not started | Tokenizer Tax, Induction Heads, GPT-2 repro |
| 4 AI engineering | not started | Injection Wind Tunnel, LLM-VCR, Benchmark Autopsy |
| 5 ML systems and efficiency | not started | Chaos Monkey, Bandwidth Is Destiny, Quantization Regret Map |
| 6 Research | not started | Reproduction write-up, Scaling Laws |

## Conventions

- **Mastery ladder:** every note has `rung:` in its front matter: `seen → understood → can-derive → can-implement → can-teach`
- **Annotated links:** `[Title](url) · type · what I took from it · rung`
- **Commit prefixes:** `notes:`, `code:`, `exp:`, `post:`
- **Experiments:** one variable at a time, at least 3 seeds, report variance
- **Not published here:** book or paper PDFs, graded-assignment solutions, anything from a former employer
