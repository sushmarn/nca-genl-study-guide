# NCA-GENL Study Guide

An interactive, visual study guide for the **NVIDIA-Certified Associate: Generative AI LLMs (NCA-GENL)** exam, plus a one-screen **AI Pipeline Term Map**.

Both are single, self-contained HTML files. No build step, no server, no dependencies. Open them in a browser and study.

| | Live site | File |
|---|---|---|
| 📘 **Study Guide** | [Open the guide](https://sushmarn.github.io/nca-genl-study-guide/) | [`index.html`](index.html) |
| 🗺️ **AI Pipeline Term Map** | [Open the term map](https://sushmarn.github.io/nca-genl-study-guide/term-map.html) | [`term-map.html`](term-map.html) |

---

## 1. About the exam

| | |
|---|---|
| **Exam** | NVIDIA-Certified Associate: Generative AI LLMs (NCA-GENL) |
| **Format** | 50–60 multiple-choice questions, online and proctored (Certiverse) |
| **Duration** | 60 minutes |
| **Price** | $125 |
| **Validity** | 2 years |
| **Official page** | [nvidia.com: NCA-GENL](https://www.nvidia.com/en-gb/learn/certification/generative-ai-llm-associate) |

**Blueprint weights:** Core ML & AI Knowledge 30% · Software Development 24% · Experimentation 22% · Data Analysis & Visualization 14% · Trustworthy AI 10%.

Always check the official page for the latest details before you book.

---

## 2. What's inside the Study Guide

The guide runs **0 → A → H → R → Z**: 11 parts, each with numbered sections, diagrams and a short quiz at the end.

| Part | Topic |
|---|---|
| **0** | Exam overview, blueprint chart, syllabus map and a 7-day plan |
| **A** | ML & deep learning refresher: AI ⊃ ML ⊃ DL ⊃ GenAI, learning types, classic ML algorithms, feature engineering, how neural networks learn (neurons, training loop, batch/step/epoch), activations, loss, overfitting |
| **B** | NLP foundations: tokenization, special tokens, embeddings, n-grams, similarity measures, RNN → seq2seq → attention → Transformer |
| **C** | Transformers & LLMs: self-attention, encoder vs decoder (BERT vs GPT), positional encoding, decoding strategies |
| **D** | Customizing LLMs: prompting, RAG, fine-tuning, LoRA/QLoRA, RLHF and DPO |
| **E** | Data prep, training & evaluation: data pipelines, parallelism, mixed precision, BLEU/ROUGE/perplexity |
| **F** | Inference, deployment & the NVIDIA stack: CUDA, cuDNN, NCCL, RAPIDS, NeMo, TensorRT-LLM, Triton, NIM, NGC, MIG |
| **G** | Data analysis & visualization |
| **H** | Trustworthy AI: bias, safety, guardrails, privacy |
| **R** | Real-exam radar: the topics test-takers report most often, with a heat map |
| **Z** | Final revision: cheat sheets, common traps, glossary, mock exams and sources |

### Features

- **Diagrams for every hard idea.** Inline SVG, readable in light and dark mode.
- **Heat tags** (hot / warm / mild) that show how often a topic comes up.
- **Grey KEY callouts** that sum up difficult concepts in one short line.
- **~124 section quiz questions** with shuffled options and explanations.
- **Mock Exam #1:** 50 questions, timed, with a score breakdown by domain.
- **Mock Exam #2:** 60 questions drawn from topics test-takers have reported.
- **Progress tracking.** Ticks and scores are saved in your browser (`localStorage`); nothing leaves your machine.
- **Collapsible sidebar** with a table of contents.

---

## 3. What's inside the Term Map

A single-screen map of about **145 AI/ML terms**, placed on the stage of the pipeline where each one belongs:

**Data → Model → Training (pre-training · fine-tuning) → Evaluation → Deployment → Applications**, plus a box for general terms.

- Click a term to see its definition, a KEY line, an exam tip and related terms.
- **Exam-pair lines** link terms that the exam tends to test together (e.g. *Text summarization ↔ ROUGE*).
- Toggles for **Fit**, **Fade** and **Lines**, and a choice of showing details at the **Side** or **Below**.

---

## 4. How to use

**Online:** use the live links at the top of this page.

**Offline:** download `index.html` or `term-map.html` and open it in any modern browser. Everything works without an internet connection.

**Suggested approach**
1. Read Part 0 and follow the 7-day plan.
2. Work through Parts A–H and take each part's quiz.
3. Use Part R to focus on the most-reported topics.
4. Take both mock exams. Aim for **85% or more on your first attempt**, with no domain below 70%, before booking.

---

## 5. Disclaimer

This is an independent, unofficial study resource. It is **not affiliated with, endorsed by, or sponsored by NVIDIA**.

All questions are original practice questions written to cover the published exam blueprint and topics that test-takers have described publicly. They are **not real exam questions**, and this project contains no exam dumps.

NVIDIA, CUDA, NeMo, TensorRT, Triton and other product names are trademarks of NVIDIA Corporation.

## 6. License

© 2026 Sushma. Licensed under [CC BY-NC-SA 4.0](LICENSE) (Creative Commons Attribution-NonCommercial-ShareAlike 4.0).

- ✅ You may share and adapt it for **free, non-commercial** use, as long as you **credit the author** and link back to this repository.
- ❌ You may not sell it or use it in paid courses or products.
- 🔁 If you build on it, share your version under the same license.
