<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/mechanist-light-logo-dark.svg">
    <img src="docs/mechanist-light-logo.svg" alt="Mechanist Light" width="560">
  </picture>
</p>

<p align="center">
  <strong>Methods, human expertise, and tools for autonomous mechanistic research</strong>
</p>

<p align="center">
  <a href="http://mechanist.openkg.cn">Website</a> ·
  <a href="docs/README_zh.md">中文</a>
</p>

<p align="center">
  <a href="https://github.com/zjunlp/Mechanist/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT">
  </a>
  <a href="https://claude.ai/code">
    <img src="https://img.shields.io/badge/Claude%20Code-Plugin-orange?logo=anthropic" alt="Claude Code Plugin">
  </a>
  <a href="https://www.python.org/downloads/">
    <img src="https://img.shields.io/badge/python-3.11+-blue?logo=python" alt="Python 3.11+">
  </a>
  <a href="https://github.com/zjunlp/Mechanist/tree/main/plugins/mechanist-light">
    <img src="https://img.shields.io/badge/status-active-brightgreen" alt="Status: Active">
  </a>
</p>

---

Mechanist Light is a lightweight version of [Mechanist](https://github.com/zjunlp/Mechanist), shipped as a Claude Code plugin. Give it a research question about the internal mechanisms of a neural network, in plain language. The base model plans and carries out the research on its own, then reports what the evidence supports, what remains uncertain, and where the limits are.

<p align="center"><a href="https://github.com/zjunlp/Mechanist"><img src="docs/assets/mechanist-versions-left.png" alt="Mechanist: structured four-stage workflow" width="50%"></a><a href="https://github.com/zjunlp/Mechanist/tree/main/plugins/mechanist-light"><img src="docs/assets/mechanist-versions-right.png" alt="Mechanist Light: model-directed research" width="50%"></a></p>

---

## 💡 Design

The full Mechanist organizes research into a fixed pipeline (claim → experiment → verify → iteration), with a claims ledger, audit gates, and several rounds of external review. That process makes the work traceable, but it also hard-codes many decisions that should stay flexible.

Light starts from a different premise: **today's base models are strong enough that, rather than prescribing a process, it is better to give them freedom and good resources.** So:

- **No prescribed process.** There are no required stages, step types, global memory format, or experiment log files. The model decides the research route, how to split up the work, which methods to combine, and whether and how to keep records.
- **Resources only.** The parts of the full version that proved most useful (method knowledge, practical experience, retrieval channels, and outside perspectives) are packaged as capabilities the model can call when it needs them.
- **Advice, not rules.** The guidance inside each capability is a suggestion. The model weighs it against the question and the evidence at hand.

---

## 🔧 Installation

### 1. Clone the repository

```bash
git clone https://github.com/zjunlp/Mechanist.git
cd Mechanist/plugins/mechanist-light
pip install -r requirements.txt
```

### 2. Start Claude Code

Point `--plugin-dir` at the `plugins/mechanist-light` directory inside the clone (use an absolute path):

```bash
claude --plugin-dir /absolute/path/to/Mechanist/plugins/mechanist-light
```

In the session, type `/mechanist-light:mechanist`. If skills such as `/mechanist-light:mechanist` appear, the plugin has loaded.

### 3. Configure external services

Model consultation works with any OpenAI-compatible Chat Completions API. To enable it, add the following variables to `~/.bashrc` (or `~/.zshrc`):

```bash
# --- Mechanist Light (Example) ---
export LLM_API_KEY="sk-..."
export LLM_BASE_URL="https://api.openai.com/v1"
export LLM_MODEL="gpt-6.1-sol"
```

> [!NOTE]
> The point of consulting another model is to bring in a different perspective, so pick a model from a different family than the base model.

---

## 🚀 Quick Start

1. Create a working directory for each research question and start Claude Code inside it:

   ```bash
   mkdir my-research && cd my-research
   conda activate scientist
   claude --plugin-dir /absolute/path/to/Mechanist/plugins/mechanist-light
   ```

2. In the session, type the skill name followed by your research instructions:

   ```text
   /mechanist-light:mechanist Investigate why Qwen3-1.7B gets stuck in repetitive reasoning. Choose methods that can tell a specific internal signal apart from general suppression of generation, work within a single-A100 budget, and explain which conclusions the evidence supports.
   ```

3. The model decides the research route, which methods to combine, and when to consult expertise or the literature. It finishes by reporting its findings, uncertainties, and limitations.

In your instructions, state the research goal, the target model, any data or resource constraints (datasets you want to use, available GPUs, time budget), and the kind of conclusion you care about. If you have specific requirements, such as a particular method or dataset, or you want it to consult an external model at some point, write those into the instructions too.

---

## 🧩 Architecture

```
              /mechanist-light:mechanist  <your research instructions>
                           │
                 ┌─────────▼─────────┐
                 │  Mechanist entry  │   scientist prompt
                 └─────────┬─────────┘
       ┌───────────────┬───┴───────────┬────────────────┐
       ▼               ▼               ▼                ▼
   Mechanism        Human        Information        Model
    methods       expertise       retrieval      consultation
```

The entry point is a scientist prompt that introduces four capabilities the agent can call:

| Capability | Directory | What it provides |
| --- | --- | --- |
| Mechanism methods | `skills/mechanism-methods/` | Selection guidance, papers, API docs, and code templates for 32 methods in 11 method families |
| Human expertise | `skills/human-expertise/` | A situation-based index and 11 notes from practice, covering phenomenon discovery, research strategy, feature selection, steering layer and strength, fine-tuning learning rates, data and evidence, answer measurement, image preprocessing, training diagnostics, and research judgment |
| Information retrieval | `skills/information-retrieval/` | Finds and fetches papers, blog posts, GitHub projects, documentation, and other external sources, using the host's own search tools together with built-in scripts for Mechanic DB, arXiv, Semantic Scholar, DeepXiv, and Exa |
| Model consultation | `skills/model-consultation/` | Lets the agent discuss research questions with other AI models, for example when it is unsure what to do next, or to check a claim's novelty, an experiment design, code, or conclusions. The agent decides when to use it |

---

## 📁 Repository layout

```text
Mechanist-Light/
├── skills/
│   ├── mechanist/               # Entry point: scientist prompt
│   ├── mechanism-methods/       # Mechanism methods
│   ├── human-expertise/         # Human expertise
│   ├── information-retrieval/   # Information retrieval
│   └── model-consultation/      # Model consultation
├── docs/
└── requirements.txt
```

---

## 🙏 Acknowledgements

Many thanks to all the colleagues in the community for submitting issues and providing technical support. 

---

## 📄 Citation

If you use Mechanist, please cite:

```bibtex
@article{wang2026mechanist,
  title={Mechanist: AI as a Scientific Instrument for Discovering the Mechanisms of Intelligence},
  author={Wang, Mengru and Fang, Junfeng and Qiao, Shuofei and Xu, Zhenqian and Xu, Haoming and Wang, Haoxiong and Deng, Shumin and Yang, Linyi and Cui, Zhixiang and Xu, Xin and others},
  journal={arXiv preprint arXiv:2608.12036},
  year={2026}
}
```
