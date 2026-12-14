<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="plugins/mechanist/docs/mechanist-logo-dark.svg">
    <img src="plugins/mechanist/docs/mechanist-logo.svg" alt="Mechanist 项目 Logo" width="400">
  </picture>
</p>

<p align="center">
  <strong>LLM 机理可解释性自主研究智能体</strong>
</p>

<p align="center">
  <a href="http://mechanist.openkg.cn">项目网站</a> ·
  <a href="README.md">English</a>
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

## ⭐ 最新动态

**[2026-11] 发布 Mechanist-Light。** 现在的基模已经能自己规划研究。遇到不同的问题，下一步该查什么、试什么，也可以由它自己判断。过度复杂的系统设计，反而可能约束前沿模型的能力发挥；与其规定流程，不如给它自由度和好用的资源。[Mechanist-Light](plugins/mechanist-light/docs/README_zh.md) 因此不预设固定实验流程，而是为前沿模型提供其能力边界之外的资源：32 个机理研究方法、资深研究者的经验笔记、文献检索和外部模型咨询。

我们使用 Mechanist-Light 进行了研究：

- **[《模型风险，如何看见？让 AI 审计 AI：从参数与激活中识别隐藏的模型投毒》](http://mechanist.openkg.cn/#/research/weight-audit-poisoning?lang=zh)** 只阅读一个开源模型的权重和激活，Claude Opus 5.5 能判断它有没有被投毒吗？接入 Mechanist-Light 后，12 组配对测试中，每组各有一个安全模型和一个投毒模型，Claude 全部判断正确。

## 📖 目录

- [⭐ 最新动态](#-最新动态)
- [🧩 版本](#-版本)
  - [Mechanist](#mechanist)
  - [Mechanist-Light](#mechanist-light)
- [🔧 安装与快速开始](#-安装与快速开始)
- [📖 进一步阅读](#-进一步阅读)
- [🏆 贡献者](#-贡献者)
- [🙏 致谢](#-致谢)
- [📄 引用](#-引用)

## 🧩 版本

<p align="center">
  <a href="plugins/mechanist/docs/README_zh.md"><img src="docs/assets/mechanist-versions-zh-left.png" alt="Mechanist 结构化研究流程" width="49%"></a>
  <a href="plugins/mechanist-light/docs/README_zh.md"><img src="docs/assets/mechanist-versions-zh-right.png" alt="Mechanist-Light 模型主导的研究流程" width="49%"></a>
</p>

| | Mechanist | Mechanist-Light |
| --- | --- | --- |
| **研究流程** | 围绕主张、实验、验证和迭代推进。 | 智能体根据研究问题制定方案，随证据调整。 |
| **研究资源** | 主张台账、实验审计和外部评审。 | 机理方法、研究经验、文献检索和外部模型咨询。 |
| **适用场景** | 需要明确评审环节和结论追溯记录的研究。 | 需要灵活选择方法和记录方式的探索性研究。 |
| **启动命令** | `/mechanist:mguide` | `/mechanist-light:mguide` |
| **使用指南** | [Mechanist 中文指南](plugins/mechanist/docs/README_zh.md) | [Mechanist-Light 中文指南](plugins/mechanist-light/docs/README_zh.md) |

### Mechanist

**Mechanist** 将关于大语言模型内部机理的研究问题转化为**有证据支持的科学发现**。它全流程自动协调：文献检索 → 假设提出 → 实验实现与执行 → 鲁棒性验证 → 迭代精炼。

#### 核心能力

| 阶段       | 描述                                     |
| -------- | -------------------------------------- |
| **文献综述** | 检索 14k 篇可解释性论文语料库、157M 节点跨学科引用网络及网络资源。 |
| **假设提出** | 生成经过新颖性检验的断言，或从用户提供的材料中抽取断言。           |
| **实验执行** | 生成实验代码，运行评估，按机理感知计划记录结果。               |
| **验证**   | 在替代模型、数据集和方法下评估断言的鲁棒性。                 |
| **迭代**   | 审视失败或薄弱的结果，更新计划并重跑相关阶段。                |

#### 工作流程

```
 研究问题 ──▶ 提出断言 ──▶ 实验执行 ──▶ 鲁棒验证 ──▶ 审稿迭代 ──▶ 科学发现
            (假设)      (执行)      (验证)      (精炼)
```

研究流水线由一个**编排器（orchestrator）**和四个串行阶段组成，每个阶段运行在独立的子智能体中：

1. **Claim（断言提出）**——检索文献，生成或捕获假设，评估新颖性与影响力，产出详细实验计划。
2. **Experiment（实验执行）**——路由选择合适的机理方法，生成实验代码，运行健全性检查，部署实验并收集结果。
3. **Verify（鲁棒验证）**——沿方法、数据集、模型三个维度做 swap 变体，运行完整性审计。
4. **Iteration（迭代精炼）**——外部 LLM 审稿 + 结构化修复路由（最多 6 轮），将断言收敛至可发表水平。

所有结果记录在 **Claim Ledger**（`CLAIMS_LEDGER.md`）中，逐条跟踪每个断言的完整旅程。

### Mechanist-Light

Mechanist Light 是 [Mechanist](https://github.com/zjunlp/Mechanist) 的轻量版本，以 Claude Code 插件的形式提供。你用自然语言交给它一个关于神经网络内部机理的研究问题，基模会自主规划并推进研究，最后汇报有证据支撑的发现、不确定性与局限。

#### 设计理念

完整版 Mechanist 把研究组织成固定的流水线（claim → experiment → verify → iteration），配有台账、审计关卡和多轮外部评审。这套流程保证了可追溯性，但也把很多本该灵活的判断固定了下来。

Light 版的出发点是：**当前基模已经足够强，与其规定流程，不如给它自由度和好用的资源。** 因此：

- **不规定流程**：没有必经阶段、步骤类型、全局记忆格式或实验记录文件。研究路线、任务拆分、方法组合，以及是否和如何记录信息，都由基模自主决定。
- **只提供资源**：把完整版中真正有价值的内容——方法知识、实践经验、检索渠道、外部视角，整理成按需取用的能力，在基模需要时补上它的短板。
- **建议而非规范**：各项能力中的经验与规则都是供参考的建议，基模结合具体问题和证据自行取舍。

#### 架构

```
              /mechanist-light:mguide  <你的研究指令>
                           │
                 ┌─────────▼─────────┐
                 │   Mechanist 入口   │   科学家角色提示
                 └─────────┬─────────┘
       ┌───────────────┬───┴───────────┬────────────────┐
       ▼               ▼               ▼                ▼
  机理方法库        人类经验库      信息检索工具   外部模型交互工具
```

入口是一段科学家提示词，介绍四项可供 Agent 调用的能力：

| 能力 | 目录 | 提供什么 |
| --- | --- | --- |
| 机理方法库 | `skills/mechanism-methods/` | 11 个方法家族、32 个具体方法的选择指引、论文、API 文档与代码模板 |
| 人类经验库 | `skills/human-expertise/` | 一份按情境组织的索引和 11 篇经验笔记，涵盖现象发现、研究策略、特征选择、steering 层位与强度、微调学习率、数据与证据、答案测量、图像预处理、训练诊断和研究判断 |
| 信息检索工具 | `skills/information-retrieval/` | 查找和获取论文、博客、GitHub 项目、文档等外部信息；可结合宿主自带的检索工具，以及内置的 Mechanic DB、arXiv、Semantic Scholar、DeepXiv、Exa 脚本 |
| 外部模型交互工具 | `skills/model-consultation/` | Agent 可使用此工具，与其他 AI 模型讨论研究中的问题，例如拿不定主意时一起商量下一步，或讨论主张的新颖性、实验设计、代码和结论；使用时机由 Agent 自己决定 |

## 🔧 安装与快速开始

| 版本 | 安装 | 快速开始 |
| --- | --- | --- |
| Mechanist | [安装](plugins/mechanist/docs/README_zh.md#-安装) | [快速开始](plugins/mechanist/docs/README_zh.md#-快速开始) |
| Mechanist-Light | [安装](plugins/mechanist-light/docs/README_zh.md#-安装) | [快速开始](plugins/mechanist-light/docs/README_zh.md#-快速开始) |

## 📖 进一步阅读

**想更深入了解 Mechanist？** 阅读 Mechanist 文档，了解：如何归档本轮结果并开启下一轮、Mechanist 的进阶用法、如何写好 `task.md`，以及流水线是如何设计的。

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

我们谨对ARIS为本项目所做的贡献表示衷心感谢，因为我们在项目中使用了其部分源代码。
同时，衷心感谢社区所有同仁提交问题并提供技术支持。

---

## 📄 引用

如果在研究中使用任一版本，请引用 Mechanist 论文。

```bibtex
@article{wang2026mechanist,
  title={Mechanist: AI as a Scientific Instrument for Discovering the Mechanisms of Intelligence},
  author={Wang, Mengru and Fang, Junfeng and Qiao, Shuofei and Xu, Zhenqian and Xu, Haoming and Wang, Haoxiong and Deng, Shumin and Yang, Linyi and Cui, Zhixiang and Xu, Xin and others},
  journal={arXiv preprint arXiv:2608.12036},
  year={2026}
}
```
