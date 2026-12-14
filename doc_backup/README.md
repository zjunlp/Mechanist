<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="plugins/mechanist/docs/mechanist-logo-dark.svg">
    <img src="plugins/mechanist/docs/mechanist-logo.svg" alt="Mechanist project logo" width="400">
  </picture>
</p>

<p align="center">
  <strong>Autonomous Research Agent for LLM Mechanistic Interpretability</strong>
</p>

<p align="center">
  <a href="http://mechanist.openkg.cn">Website</a> ·
  <a href="README_zh.md">中文</a>
</p>

<p align="center">
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT">
  </a>
  <a href="https://claude.ai/code">
    <img src="https://img.shields.io/badge/Claude%20Code-Plugin-orange?logo=anthropic" alt="Claude Code Plugin">
  </a>
  <a href="https://www.python.org/downloads/">
    <img src="https://img.shields.io/badge/python-3.11+-blue?logo=python" alt="Python 3.11+">
  </a>
  <a href="https://github.com/zjunlp/Mechanist">
    <img src="https://img.shields.io/badge/status-active-brightgreen" alt="Status: Active">
  </a>
</p>

## ⭐ Key News

**[2026-11] Mechanist-Light is out.** Today's base models can plan research on their own. Faced with a new question, they can also judge what to look up or try next. An overly complex system design may end up constraining what frontier models can do. Rather than prescribing a process, it is better to give them freedom and good resources. So [Mechanist-Light](plugins/mechanist-light/README.md) does not preset a fixed experimental workflow. Instead, it gives frontier models resources beyond the edge of their own abilities: 32 mechanism research methods, notes from experienced researchers, literature search, and consultation with other AI models.

We used Mechanist-Light in the following study:

- **[Can We See the Poison in a Model? Auditing LLMs from the Inside](http://mechanist.openkg.cn/#/research/weight-audit-poisoning)** Reading only an open-weight model's weights and activations, can Claude Opus 5.5 tell whether it has been poisoned? With Mechanist-Light, Claude got all 12 paired tests right, each pairing a safe model with a poisoned one.

## 📖 Table of Contents

- [⭐ Key News](#-key-news)
- [🧩 Editions](#-editions)
  - [Mechanist](#mechanist)
  - [Mechanist-Light](#mechanist-light)
- [🔧 Installation and Quick Start](#-installation-and-quick-start)
- [📖 Further Reading](#-further-reading)
- [🏆 Contributors](#-contributors)
- [🙏 Acknowledgements](#-acknowledgements)
- [📄 Citation](#-citation)

## 🧩 Editions

<p align="center">
  <a href="plugins/mechanist/README.md"><img src="docs/assets/mechanist-versions-left.png" alt="Mechanist structured research workflow" width="49%"></a>
  <a href="plugins/mechanist-light/README.md"><img src="docs/assets/mechanist-versions-right.png" alt="Mechanist-Light model-directed research workflow" width="49%"></a>
</p>

| | Mechanist | Mechanist-Light |
| --- | --- | --- |
| **Workflow** | A structured cycle of claims, experiments, verification, and iteration. | The agent plans the investigation around the research question and adapts as evidence comes in. |
| **Research tools** | A claims ledger, experiment audits, and external reviews help track how conclusions were reached. | Interpretability methods, practical guidance, literature retrieval, and external consultation are available as needed. |
| **Good fit** | Studies that benefit from explicit review checkpoints and a record of how claims evolve. | Exploratory investigations that benefit from flexibility in choosing methods and keeping records. |
| **Start a study** | `/mechanist:mguide` | `/mechanist-light:mguide` |
| **Documentation** | [Mechanist guide](plugins/mechanist/README.md) | [Mechanist-Light guide](plugins/mechanist-light/README.md) |
| **中文文档** | [Mechanist 使用指南](plugins/mechanist/docs/README_zh.md) | [Mechanist-Light 使用指南](plugins/mechanist-light/docs/README_zh.md) |

### Mechanist

**Mechanist** converts a research question about the internal mechanisms of large language models into **evidence-backed findings**. It coordinates a complete research workflow: literature retrieval, hypothesis formulation, experiment implementation and execution, robustness validation, and iterative refinement — all within a single autonomous pipeline.

#### Key Capabilities

| Stage | Description |
|:---|:---|
| **Literature Review** | Queries a 14k-paper interpretability corpus, a 157M-node cross-disciplinary citation graph, and web sources. |
| **Hypothesis Formulation** | Proposes novelty-checked claims, or extracts claims from user-provided material. |
| **Experiment Execution** | Generates experiment code, runs evaluations, and records results against a mechanism-aware plan. |
| **Verification** | Evaluates claims under alternate models, datasets, and methods for robustness. |
| **Iteration** | Reviews failed or weak results, updates the plan, and reruns the relevant stages. |

#### How It Works

```
 research question ──▶ claim ──▶ experiment ──▶ verify ──▶ iterate ──▶ findings
                    (hypothesis)  (execution) (validation) (refinement)
```

The research pipeline consists of an **orchestrator** that dispatches four sequential stages, each running in an independent sub-agent:

1. **Claim** — Searches literature, generates or captures hypotheses, assesses novelty and impact, and produces a detailed experiment plan.
2. **Experiment** — Routes to the appropriate mechanistic method, generates experiment code, runs sanity checks, deploys experiments, and collects results.
3. **Verify** — Tests robustness by swapping along method, dataset, and model axes; runs integrity audits on both main experiments and variants.
4. **Iteration** — External LLM review with structured repair routing (up to 6 rounds), converging claims toward publication-ready conclusions.

All results are tracked in a **Claim Ledger** (`CLAIMS_LEDGER.md`) that records every claim's journey from hypothesis to final verdict.

### Mechanist-Light

Mechanist Light is a lightweight version of [Mechanist](https://github.com/zjunlp/Mechanist), shipped as a Claude Code plugin. Give it a research question about the internal mechanisms of a neural network, in plain language. The base model plans and carries out the research on its own, then reports what the evidence supports, what remains uncertain, and where the limits are.

#### Design

The full Mechanist organizes research into a fixed pipeline (claim → experiment → verify → iteration), with a claims ledger, audit gates, and several rounds of external review. That process makes the work traceable, but it also hard-codes many decisions that should stay flexible.

Light starts from a different premise: **today's base models are strong enough that, rather than prescribing a process, it is better to give them freedom and good resources.** So:

- **No prescribed process.** There are no required stages, step types, global memory format, or experiment log files. The model decides the research route, how to split up the work, which methods to combine, and whether and how to keep records.
- **Resources only.** The parts of the full version that proved most useful (method knowledge, practical experience, retrieval channels, and outside perspectives) are packaged as capabilities the model can call when it needs them.
- **Advice, not rules.** The guidance inside each capability is a suggestion. The model weighs it against the question and the evidence at hand.

#### Architecture

```
              /mechanist-light:mguide  <your research instructions>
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

## 🔧 Installation and Quick Start

| Edition | Installation | Quick Start |
| --- | --- | --- |
| Mechanist | [Installation](plugins/mechanist/README.md#-installation) | [Quick Start](plugins/mechanist/README.md#-quick-start) |
| Mechanist-Light | [Installation](plugins/mechanist-light/README.md#-installation) | [Quick Start](plugins/mechanist-light/README.md#-quick-start) |

## 📖 Further Reading

**Want to know more about Mechanist?** Read Mechanist documentation to learn: how to archive the current results and start the next round, explore advanced usage of Mechanist, learn how to write a good `task.md`, or see how the pipeline is designed.

**[Read Mechanist documentation →](http://mechanist.openkg.cn/docs/index.html)**

---

## 🏆 Contributors

<table>
  <tr>
    <td align="center" valign="top" width="140">
      <a href="https://github.com/mengrusun">
        <img src="https://avatars.githubusercontent.com/mengrusun?v=4" width="80" style="border-radius:50%" alt="Mengru Wang"/>
        <br />
        <sub><b>Mengru Wang</b></sub>
      </a>
      <br />
      <sub>Organizer</sub>
    </td>
    <td align="center" valign="top" width="140">
      <a href="https://github.com/luguoxiguazhuang">
        <img src="https://avatars.githubusercontent.com/luguoxiguazhuang?v=4" width="80" style="border-radius:50%" alt="Zhenqian Xu"/>
        <br />
        <sub><b>Zhenqian Xu</b></sub>
      </a>
    </td>
    <td align="center" valign="top" width="140">
      <a href="https://github.com/WangHX2024">
        <img src="https://avatars.githubusercontent.com/WangHX2024?v=4" width="80" style="border-radius:50%" alt="Haoxiong Wang"/>
        <br />
        <sub><b>Haoxiong Wang</b></sub>
      </a>
    </td>
  </tr>
</table>

We welcome contributions from the community! If you'd like to contribute, please fork the repository and submit a pull request. For major changes, please open an issue first to discuss what you would like to change.

---

## 🙏 Acknowledgements

We would like to express our heartfelt gratitude for the contribution of ARIS to our project, as we have utilized portions of their source code in our project.
Many thanks to all the colleagues in the community for submitting issues and providing technical support.

---

## 📄 Citation

If you use either edition in your research, please cite the Mechanist paper.

```bibtex
@article{wang2026mechanist,
  title={Mechanist: AI as a Scientific Instrument for Discovering the Mechanisms of Intelligence},
  author={Wang, Mengru and Fang, Junfeng and Qiao, Shuofei and Xu, Zhenqian and Xu, Haoming and Wang, Haoxiong and Deng, Shumin and Yang, Linyi and Cui, Zhixiang and Xu, Xin and others},
  journal={arXiv preprint arXiv:2608.12036},
  year={2026}
}
```
