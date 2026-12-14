---
name: human-expertise
description: "Practical guidance for choosing research questions, locating mechanisms, designing controls, tuning interventions, evaluating model answers and diagnosing training failures."
---

# Human expertise

Choose a note for the decision you face. Use the [method library](../mechanism-methods/SKILL.md) for implementation details. Follow the study's stated constraints and success criteria when applying these examples.

| Research question | Read |
| --- | --- |
| What observable behavior is worth explaining? | [Behavior discovery](behavior-discovery.md) |
| How can I distinguish a causal mechanism from a simpler explanation? | [Mechanism strategy](mechanism-strategy.md) |
| How can I identify features and check for off-target effects? | [Interventions](interventions.md) |
| How do I choose sites and preserve signed interventions? | [Steering sites](steering-block-selection.md) |
| How can I detect insufficient sweeps or misleading steering scores? | [Steering coefficients](steering-coefficient-tuning.md) |
| How can I tell whether a fine-tune learned the behavior? | [Learning-rate selection](finetune-hyperparameter-sweep.md) |
| How do I split data, trace reference labels and evaluate evidence? | [Data and evidence](data-and-evidence.md) |
| Could parsing or option order explain the result? | [Answer measurement](answer-measurement.md) |
| Which resize, crop and normalization reproduce the evaluation? | [Image preprocessing](image-preprocessing.md) |
| How do I diagnose training failures and verify changes under memory pressure? | [Training and execution](training-and-execution.md) |
| How can a broad direction or a surprising result suggest a new question worth exploring? | [Generating research ideas](research-judgment.md#generating-research-ideas) |
| Which comparisons, controls and figures best test and communicate a claim? | [Research judgment](research-judgment.md) |
