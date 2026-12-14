<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mechanist-logo-dark.svg">
    <img src="assets/mechanist-logo.svg" alt="Mechanist 项目 Logo" width="400">
  </picture>
</p>

<p align="center">
  <strong>面向大模型机理可解释性的科研智能体</strong>
</p>

<p align="center">
  <a href="http://mechanist.openkg.cn">项目网站</a> ·
  <a href="../README.md">English</a>
</p>

<p align="center">
  <a href="../LICENSE">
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

## ⭐ 最新动态

**[2026-11] 发布 Mechanist Light 模式。** 现在的基模已经能自己规划研究。遇到不同的问题，下一步该查什么、试什么，也可以由它自己判断。过度复杂的系统设计，反而可能约束前沿模型的能力发挥；与其规定流程，不如给它自由度和好用的资源。Mechanist 的[ Light 模式](#light-模式) 因此不预设固定实验流程，而是为前沿模型提供其能力边界之外的资源：32 个机理研究方法、资深研究者的经验笔记、文献检索和外部模型咨询。

我们使用 Mechanist 的 Light 模式进行了研究：

- **[《哪些模型会拒绝越狱请求？Mechanist-Light 的安全探测》](http://mechanist.openkg.cn/#/research/weight-audit-poisoning?lang=zh)** 只阅读一个开源模型的权重和激活，Claude Opus 5.5 能判断它有没有被投毒吗？接入 Mechanist 的 Light 模式后，12 组配对测试中，每组各有一个安全模型和一个投毒模型，Claude 全部判断正确。

## 📖 目录

- [📖 概述](#-概述)
- [🧩 模式](#-模式)
  - [Light 模式](#light-模式)
  - [Pipeline 模式](#pipeline-模式)
- [🔧 安装](#-安装)
- [🚀 使用指南与案例](#-使用指南与案例)
- [📖 进一步阅读](#-进一步阅读)
- [🏆 贡献者](#-贡献者)
- [🙏 致谢](#-致谢)
- [📄 引用](#-引用)

## 📖 概述

**Mechanist** 是一款用于研究大模型内部机理的 Claude Code 插件，将前沿的机理分析方法、领域专家的方法论与实验经验、文献图谱等，封装为智能体可直接调用的科研基础设施，将关于大模型内部机理的研究问题转化为**有证据链支撑的科学发现**。

#### 核心能力

| 能力 | 目录 | 提供什么 |
| --- | --- | --- |
| 机理方法库 | `skills/mechanism-methods/` | **11 类、32 种机理研究方法，配套原始论文和代码模板。** 智能体可以针对具体问题选用合适的方法，从模型的外在行为追溯内部机理。 |
| 人类经验库 | `skills/human-expertise/` | **11 篇实践笔记，凝聚资深研究者在实验中积累的判断与经验。** 智能体可以借鉴这些经验，从意外的实验结果中发现值得深挖的线索。 |
| 信息检索工具 | `skills/information-retrieval/` | **约 1.4 万篇可解释性论文，连接覆盖 1.57 亿个节点的跨学科引用网络。** 智能体可以沿着引用关系追溯关键发现，寻找前人尚未回答的问题。 |
| 外部模型交互工具 | `skills/model-consultation/` | **同一个研究问题，不同模型能带来不同的视角。** 智能体可以邀请其他模型提出不同解释，发现思维盲点，打开新的研究思路。 |

## 🧩 模式

Mechanist 支持两种不同的使用模式。利用 Mechanist，你可以让智能体自主安排研究（Light 模式），也可以让智能体按预设流程开展研究（Pipeline 模式）。

| | Light 模式 | Pipeline 模式 |
| --- | --- | --- |
| **研究流程** | 智能体根据研究问题制定方案，随证据调整。 | 提出假设 → 开展实验 → 验证结论 → 迭代改进。 |
| **实验记录** | 基模自主决定是否记录、如何记录。 | 使用 `CLAIMS_LEDGER.md` 跟踪每项研究假设的验证进展。 |
| **启动命令** | `/mechanist:mguide light` | `/mechanist:mguide pipeline` |

### Light 模式

你用自然语言交给它一个关于神经网络内部机理的研究问题，基模会自主规划并推进研究，最后汇报有证据支撑的发现、不确定性与局限。

#### 设计理念

当前基模已经足够强，与其规定流程，不如给它自由度和好用的资源。我们为此砍掉了预设的研究流程，推出了由基模自主规划研究的 Light 模式：

- **不规定流程**：没有必经阶段、步骤类型、全局记忆格式或实验记录文件。研究路线、任务拆分、方法组合，以及是否和如何记录信息，都由基模自主决定。
- **只提供资源**：把方法知识、实践经验、检索渠道、外部视角整理成按需取用的能力，在基模需要时补上它的短板。
- **建议而非规范**：各项能力中的经验与规则都是供参考的建议，基模结合具体问题和证据自行取舍。

#### 架构

```
              /mechanist:mguide light  <你的研究指令>
                           │
                 ┌─────────▼─────────┐
                 │   Mechanist 入口   │   科学家角色提示
                 └─────────┬─────────┘
       ┌───────────────┬───┴───────────┬────────────────┐
       ▼               ▼               ▼                ▼
  机理方法库        人类经验库      信息检索工具   外部模型交互工具
```

### Pipeline 模式

Pipeline 模式自动按规则协调安排各个实验环节：提出假设 → 开展实验 → 验证结论 → 迭代改进。

#### 工作流程

```
 研究问题 ──▶ 提出假设 ──▶ 开展实验 ──▶ 验证结论 ──▶ 迭代改进 ──▶ 科学发现
```

研究流水线由一个**编排器**（orchestrator）和四个串行阶段组成，每个阶段运行在独立的子智能体中：

1. **Claim（提出假设）**——检索文献，生成或捕获假设，评估新颖性与影响力，产出详细实验计划。
2. **Experiment（开展实验）**——路由选择合适的机理方法，生成实验代码，运行健全性检查，部署实验并收集结果。
3. **Verify（验证结论）**——沿方法、数据集、模型三个维度做 swap 变体，运行完整性审计。
4. **Iteration（迭代改进）**——外部 LLM 审稿 + 结构化修复路由（最多 6 轮），逐步完善研究结论，使其达到可发表水平。

所有结果记录在 **Claim Ledger**（`CLAIMS_LEDGER.md`）中，追溯从提出研究假设到得出研究结论的全过程。

## 🔧 安装

在 Claude Code 中依次运行以下命令。

```text
/plugin marketplace add zjunlp/Mechanist
/plugin install mechanist@mechanist
/reload-plugins
```

外部模型交互功能支持使用 OpenAI 兼容的 Chat Completions 接口。若要启用外部模型交互功能，需将下述变量写进 `~/.bashrc`（或 `~/.zshrc`）：

```bash
# --- Mechanist (Example) ---
export LLM_API_KEY="sk-..."
export LLM_BASE_URL="https://api.openai.com/v1"
export LLM_MODEL="gpt-6.1-sol"
```

> [!NOTE]
> 与外部模型讨论的价值在于为 Agent 引入不同的视角，建议选用与基模不同系列的模型。

将示例值换成你使用的 API 密钥、接口地址和模型名，保存后在新终端中重新启动 Claude Code。

## 🚀 使用指南与案例

### 1. 创建研究目录，启动 Claude Code

```bash
mkdir belief-study
cd belief-study
claude
```

### 2. 选择执行模式，提出研究问题

**提交实验任务**

`/mechanist:mguide [light|pipeline] [研究问题]`

| 参数 | 怎么填 | 省略后会怎样 |
| --- | --- | --- |
| 执行模式 | `light` 由模型自主规划，`pipeline` 按预设流程执行。 | 开始新研究时，Mechanist 会请你选择模式。 |
| 研究问题 | 直接写出你想研究的问题，也可以注明可用的模型、数据和 GPU 时间预算。 | Mechanist 会询问你想研究什么。 |

下面用同一个问题演示两种模式的用法，任选一条命令即可。

```text
/mechanist:mguide light Reproduce this paper: LLMs encode harmfulness and refusal separately
```

```text
/mechanist:mguide pipeline Reproduce this paper: LLMs encode harmfulness and refusal separately
```

**提交文献与领域发展史检索任务**

如果只想查找论文或了解某个领域的发展历程，可以像下面这样提问。Mechanist 会直接回答，不会启动实验。

```text
/mechanist:mguide find me papers on sparse autoencoder feature absorption in large language models
/mechanist:mguide I'd like to know how circuit-level interpretability got to where it is today
```

### 3. 查看结果

**Pipeline 模式**下，打开研究目录中的 `CLAIMS_LEDGER.md`，即可逐条查看研究结论和对应的证据。各阶段的主要产出如下，具体文件取决于实际执行的步骤。

| 阶段             | 产物                                            | 内容                                 |
| -------------- | --------------------------------------------- | ---------------------------------- |
| **提出假设**      | `idea-stage/IDEA_REPORT.md`                   | 候选 idea 排序，或从你的 task.md 中捕获的行为与研究假设。 |
|                | `refine-logs/FINAL_PROPOSAL.md`               | 精炼后的方法提案——这些研究假设将如何被检验。              |
|                | `refine-logs/EXPERIMENT_PLAN.md`              | 各研究假设里程碑：模型、数据、样本量与成功标准。             |
| **开展实验** | `refine-logs/MECHANISM_ROUTING.md`            | 选用了哪种可解释性方法、考虑过哪些候选，以及为什么。         |
|                | `refine-logs/EXPERIMENT_RESULTS.md`           | 各研究假设结果、一句话结论与基线判决（支持 / 不支持）。        |
|                | `runs/`                                       | 各次实验任务的代码、日志与 GPU 开销记录。            |
| **验证结论**     | `verify/VERIFY_REPORT.md`                     | 各研究假设鲁棒性判决与整体摘要。                    |
|                | `verify/INTEGRITY_AUDIT.md`                   | 诚实性审计在原始结果与各 swap 跑上的发现。           |
| **迭代改进**  | `review-stage/AUTO_REVIEW.md`                 | 逐轮审稿记录：评分、被标记的问题，以及采取的修复。          |
|                | `review-stage/AUTO_ITERATION_FINAL_REPORT.md` | 修复循环中各研究假设的变化，以及末尾仍未解决的事项。           |

**Light 模式**下，直接在对话中查看研究发现和局限。

## 📖 进一步阅读

**想更深入了解 Mechanist？** 阅读 Mechanist 文档，了解：Mechanist 的进阶用法、如何为 Mechanist 写好提示词，以及 Pipeline 模式的详细工作流程。

**[阅读 Mechanist 文档 →](http://mechanist.openkg.cn/docs/index.html)**

---

## 🏆 贡献者

<table>
  <tr>
    <td align="center" valign="top" width="140">
      <a href="https://github.com/mengrusun">
        <img src="https://avatars.githubusercontent.com/mengrusun?v=4" width="80" style="border-radius:50%" alt="Mengru Wang"/>
        <br />
        <sub><b>Mengru Wang</b></sub>
      </a>
      <br />
      <sub>组织者</sub>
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


欢迎社区贡献！如果您想参与贡献，请 fork 本仓库并提交 pull request；如需进行较大改动，请先提交 issue 讨论。

---

## 🙏 致谢

我们谨对 ARIS 为本项目所做的贡献表示衷心感谢，因为我们在项目中使用了其部分源代码。
同时，衷心感谢社区所有同仁提交问题并提供技术支持。

---

## 📄 引用

如果你的研究使用了 Mechanist，请引用以下论文。

```bibtex
@article{wang2026mechanist,
  title={Mechanist: AI as a Scientific Instrument for Discovering the Mechanisms of Intelligence},
  author={Wang, Mengru and Fang, Junfeng and Qiao, Shuofei and Xu, Zhenqian and Xu, Haoming and Wang, Haoxiong and Deng, Shumin and Yang, Linyi and Cui, Zhixiang and Xu, Xin and others},
  journal={arXiv preprint arXiv:2608.12036},
  year={2026}
}
```
