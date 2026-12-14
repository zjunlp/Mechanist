<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/mechanist-logo-dark.svg">
    <img src="docs/assets/mechanist-logo.svg" alt="Mechanist project logo" width="400">
  </picture>
</p>

<p align="center">
  <strong>Autonomous Research Agent for Mechanistic Interpretability of LLMs</strong>
</p>

<p align="center">
  <a href="http://mechanist.openkg.cn">Website</a> ·
  <a href="docs/README_zh.md">中文</a>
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

**[2026-11] Light Mode is now available in Mechanist.** Today's base models can plan research on their own. Faced with a new question, they can also judge what to look up or try next. An overly complex system design may end up constraining what frontier models can do. Rather than prescribing a process, it is better to give them freedom and good resources. So [Mechanist in Light Mode](#light-mode) does not preset a fixed experimental workflow. Instead, it gives frontier models resources beyond the edge of their own abilities: 32 mechanism research methods, notes from experienced researchers, literature search, and consultation with other AI models.

We used Mechanist in Light Mode in the following study:

- **[Which Models Refuse Jailbreak Requests? Probing Model Safety with Mechanist-Light](http://mechanist.openkg.cn/#/research/weight-audit-poisoning)** Reading only an open-weight model's weights and activations, can Claude Opus 5.5 tell whether it has been poisoned? With Mechanist in Light Mode, Claude got all 12 paired tests right, each pairing a safe model with a poisoned one.

## 📖 Table of Contents

- [📖 Overview](#-overview)
- [🧩 Modes](#-modes)
  - [Light Mode](#light-mode)
  - [Pipeline Mode](#pipeline-mode)
- [🔧 Installation](#-installation)
- [🚀 Usage Guide and Examples](#-usage-guide-and-examples)
- [📖 Further Reading](#-further-reading)
- [🏆 Contributors](#-contributors)
- [🙏 Acknowledgements](#-acknowledgements)
- [📄 Citation](#-citation)

## 📖 Overview

**Mechanist** is a Claude Code plugin for studying the internal mechanisms of large models. It gives agents direct access to advanced interpretability methods, domain experts’ research strategies and experimental know-how, and a literature graph. Agents use these resources to turn questions about how large models work into **scientific findings backed by a traceable chain of evidence**.

#### Key Capabilities

| Capability | Directory | What it provides |
| --- | --- | --- |
| Mechanism methods | `skills/mechanism-methods/` | **32 methods across 11 families, with original papers and code templates.** The agent can choose a method suited to the question and trace a model’s behavior back to its internal mechanisms. |
| Human expertise | `skills/human-expertise/` | **11 field notes capture the practical judgment of experienced researchers.** The agent can draw on that experience to spot promising leads in unexpected results. |
| Information retrieval | `skills/information-retrieval/` | **Around 14,000 interpretability papers and a cross-disciplinary citation network of 157 million nodes.** The agent can follow citations back to key discoveries and identify questions that remain open. |
| Model consultation | `skills/model-consultation/` | **Different models bring fresh perspectives to the same question.** The agent can ask other models for competing explanations to uncover blind spots and explore new directions. |

## 🧩 Modes

Mechanist supports two modes. You can let the agent plan its own research (**Light Mode**) or have it follow a predefined workflow (**Pipeline Mode**).

| | Light Mode | Pipeline Mode |
| --- | --- | --- |
| **Workflow** | The agent plans the investigation around the research question and adapts as evidence comes in. | Form hypotheses → Run experiments → Verify conclusions → Iterate and improve. |
| **Experiment records** | The model decides whether and how to keep records. | The claim ledger (`CLAIMS_LEDGER.md`) tracks progress in testing each hypothesis. |
| **Start a study** | `/mechanist:mguide light` | `/mechanist:mguide pipeline` |

### Light Mode

Give it a research question about the internal mechanisms of a neural network, in plain language. The base model plans and carries out the research on its own, then reports what the evidence supports, what remains uncertain, and where the limits are.

#### Design

Today's base models are strong enough that, rather than prescribing a process, it is better to give them freedom and good resources. We dropped the predefined workflow and introduced Light Mode, where the base model plans its own research:

- **No prescribed process.** There are no required stages, step types, global memory format, or experiment log files. The model decides the research route, how to split up the work, which methods to combine, and whether and how to keep records.
- **Resources only.** Method knowledge, practical experience, retrieval channels, and outside perspectives are packaged as capabilities the model can call when it needs them.
- **Advice, not rules.** The guidance inside each capability is a suggestion. The model weighs it against the question and the evidence at hand.

#### Architecture

```
              /mechanist:mguide light  <your research instructions>
                           │
                 ┌─────────▼─────────┐
                 │  Mechanist entry  │   scientist prompt
                 └─────────┬─────────┘
       ┌───────────────┬───┴───────────┬────────────────┐
       ▼               ▼               ▼                ▼
   Mechanism        Human        Information        Model
    methods       expertise       retrieval      consultation
```

### Pipeline Mode

Pipeline Mode automatically coordinates four stages according to predefined rules.

#### How It Works

```
Research question → Form hypotheses → Run experiments → Verify conclusions → Iterate and improve → Scientific findings
```

The research pipeline consists of an **orchestrator** that dispatches four sequential stages, each running in an independent sub-agent:

1. **Claim** — Searches literature, generates or captures hypotheses, assesses novelty and impact, and produces a detailed experiment plan.
2. **Experiment** — Routes to the appropriate mechanistic method, generates experiment code, runs sanity checks, deploys experiments, and collects results.
3. **Verify** — Tests robustness by swapping along method, dataset, and model axes; runs integrity audits on both main experiments and variants.
4. **Iteration** — External LLM review with structured repair routing (up to 6 rounds), converging claims toward publication-ready conclusions.

All results are tracked in a **Claim Ledger** (`CLAIMS_LEDGER.md`) that records every claim's journey from hypothesis to final verdict.

## 🔧 Installation

Run these commands in Claude Code.

```text
/plugin marketplace add zjunlp/Mechanist
/plugin install mechanist@mechanist
/reload-plugins
```

Model consultation works with any OpenAI-compatible Chat Completions API. To enable it, add the following variables to `~/.bashrc` (or `~/.zshrc`):

```bash
# --- Mechanist (Example) ---
export LLM_API_KEY="sk-..."
export LLM_BASE_URL="https://api.openai.com/v1"
export LLM_MODEL="gpt-6.1-sol"
```

> [!NOTE]
> The point of consulting another model is to bring in a different perspective, so pick a model from a different family than the base model.

Replace the example values with your API key, endpoint, and model name. Save the file and restart Claude Code in a new terminal.

## 🚀 Usage Guide and Examples

### 1. Start Claude Code in a working directory

```bash
mkdir belief-study
cd belief-study
claude
```

### 2. Choose an execution mode and ask a research question

**Submit an experiment**

`/mechanist:mguide [light|pipeline] [research question]`

| Argument | Value | If omitted |
| --- | --- | --- |
| Execution mode | With `light`, the model plans the study. With `pipeline`, it follows a predefined workflow. | Mechanist asks you to choose a mode for a new study. |
| Research question | Describe the question in plain language and include any limits on models, data or GPU time. | Mechanist asks what you want to study. |

Both modes can investigate the same question. Choose either command below.

```text
/mechanist:mguide light Reproduce this paper: LLMs encode harmfulness and refusal separately
```

```text
/mechanist:mguide pipeline Reproduce this paper: LLMs encode harmfulness and refusal separately
```

**Search for papers or trace the history of a field**

These standalone requests return answers without starting an experiment.

```text
/mechanist:mguide find me papers on sparse autoencoder feature absorption in large language models
/mechanist:mguide I'd like to know how circuit-level interpretability got to where it is today
```

### 3. Read the results

In **Pipeline Mode**, open `CLAIMS_LEDGER.md` in the working directory to trace each claim back to its evidence. The following files are available for the steps that ran.

| Stage | Artifact | What's inside |
|:---|:---|:---|
| **claim** | `idea-stage/IDEA_REPORT.md` | Ranked candidate ideas, or the behavior and claims captured from your task.md. |
| | `refine-logs/FINAL_PROPOSAL.md` | The refined method proposal — how the claims will be tested. |
| | `refine-logs/EXPERIMENT_PLAN.md` | Per-claim milestones: models, data, sample sizes, and success criteria. |
| **experiment** | `refine-logs/MECHANISM_ROUTING.md` | Which interpretability method was chosen, the candidates considered, and why. |
| | `refine-logs/EXPERIMENT_RESULTS.md` | Per-claim results, one-line headlines, and baseline verdicts (supported / not-supported). |
| | `runs/` | Per-run code, logs, and GPU cost records for each experiment job. |
| **verify** | `verify/VERIFY_REPORT.md` | Per-claim robustness verdicts and a cross-claim summary. |
| | `verify/INTEGRITY_AUDIT.md` | What the honesty audits found on the original results and each swap run. |
| **iteration** | `review-stage/AUTO_REVIEW.md` | Round-by-round review log: scores, flagged problems, and the fixes taken. |
| | `review-stage/AUTO_ITERATION_FINAL_REPORT.md` | What changed per claim across the fix loops, with unresolved items at the end. |

In **Light Mode**, read the findings and limitations in the conversation.

## 📖 Further Reading

**Want to know more about Mechanist?** Read the Mechanist documentation for advanced usage, tips on writing effective prompts for Mechanist, and a detailed walkthrough of Pipeline Mode.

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

If you use Mechanist in your research, please cite the Mechanist paper.

```bibtex
@article{wang2026mechanist,
  title={Mechanist: AI as a Scientific Instrument for Discovering the Mechanisms of Intelligence},
  author={Wang, Mengru and Fang, Junfeng and Qiao, Shuofei and Xu, Zhenqian and Xu, Haoming and Wang, Haoxiong and Deng, Shumin and Yang, Linyi and Cui, Zhixiang and Xu, Xin and others},
  journal={arXiv preprint arXiv:2608.12036},
  year={2026}
}
```
