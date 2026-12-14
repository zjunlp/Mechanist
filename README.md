# Mechanist

Mechanist provides two Claude Code plugins for mechanistic interpretability research. Both help researchers investigate how models work, with different approaches to planning experiments and evaluating evidence.

## Editions

| | Mechanist | Mechanist-Light |
| --- | --- | --- |
| **Workflow** | A structured cycle of claims, experiments, verification, and iteration. | The agent plans the investigation around the research question and adapts as evidence comes in. |
| **Research tools** | A claims ledger, experiment audits, and external reviews help track how conclusions were reached. | Interpretability methods, practical guidance, literature retrieval, and external consultation are available as needed. |
| **Good fit** | Studies that benefit from explicit review checkpoints and a record of how claims evolve. | Exploratory investigations that benefit from flexibility in choosing methods and keeping records. |
| **Start a study** | `/mguide` | `/mechanist-light:mechanist` |
| **Documentation** | [Mechanist guide](plugins/mechanist/README.md) | [Mechanist-Light guide](plugins/mechanist-light/README.md) |
| **中文文档** | [Mechanist 使用指南](plugins/mechanist/docs/README_zh.md) | [Mechanist-Light 使用指南](plugins/mechanist-light/docs/README_zh.md) |

## Install

In Claude Code, add the Mechanist marketplace:

```text
/plugin marketplace add zjunlp/Mechanist
```

| Edition | Install command |
| --- | --- |
| Mechanist | `/plugin install mechanist@mechanist` |
| Mechanist-Light | `/plugin install mechanist-light@mechanist` |

Run `/reload-plugins` after installation. See the corresponding guide for environment setup and a worked example.

## Contributing

We welcome pull requests for both editions. For major changes, please open an issue to discuss the proposal first.

## Citation

If you use either edition in your research, please cite the Mechanist paper.

```bibtex
@article{wang2026mechanist,
  title={Mechanist: AI as a Scientific Instrument for Discovering the Mechanisms of Intelligence},
  author={Wang, Mengru and Fang, Junfeng and Qiao, Shuofei and Xu, Zhenqian and Xu, Haoming and Wang, Haoxiong and Deng, Shumin and Yang, Linyi and Cui, Zhixiang and Xu, Xin and others},
  journal={arXiv preprint arXiv:2608.12036},
  year={2026}
}
```
