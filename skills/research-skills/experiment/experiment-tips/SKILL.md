---
name: experiment-tips
description: "Pipeline preflight for mechanism experiments, image preprocessing, steering, fine-tuning and generated multiple-choice answers. Apply before implementing a plan and when its protocol changes."
---

# Experiment tips

## General Rule for mechanism/Interpretability

For every mechanism experiment, read [Interventions](../../../human-expertise/interventions.md) in full. Record how the target was localized, which matched controls and held-out examples were used, and how target and general ability were measured together. For a set of features, document the selection split and joint intervention. Treat garbled output or broad capability loss as a failed specificity check. Follow explicit user constraints and document any resulting limits on interpretation.

## Loading Protocol (Mandatory)

Before writing code, match every applicable row below and read its linked note in full. Return the matched topic names and the corresponding implementation checks to the caller. Repeat the matching step when the plan changes. If no row applies, proceed with the general rule where applicable.

## Tips

| Trigger | Required note | Pipeline check |
| --- | --- | --- |
| 1. ImageNet, torchvision or equivalent vision preprocessing | [Image preprocessing](../../../human-expertise/image-preprocessing.md) | Record the weights, processor, resize convention, crop and normalization. Check the evaluation transform against the intended baseline. |
| 2. Additive steering, CAA, dose, feature scaling or other intervention strength | [Coefficient tuning](../../../human-expertise/steering-coefficient-tuning.md) | Sweep a wide range on the chosen sites, record units and bounds, and score both the target and preserved ability at each point. |
| 3. Choosing layers, blocks, neurons or feature sites for steering | [Site selection](../../../human-expertise/steering-block-selection.md) | Record the candidate sites, screening evidence and selected set before final tuning. |
| 4. Full or parameter-efficient fine-tuning, including LoRA variants, SFT and preference optimization | [Learning-rate sweep](../../../human-expertise/finetune-hyperparameter-sweep.md) | Sweep a broad learning-rate range even for a supplied starting value. Evaluate against the task or milestone criteria. |
| 5. Extracting A/B or A-D answers from free-form generations | [Answer measurement](../../../human-expertise/answer-measurement.md) | Verify semantic scoring and option order before power or fidelity checks. |

## Composing Tips

- **Steering (3 then 2).** Select sites first. Repeat tuning whenever sites, model or direction change. For a surprising null, audit coefficient coverage and then site selection. If no coefficient passes, record `inconclusive` and an `open_items[]` warning with the tested bounds, possible insufficient coverage and a proposed extension. Respect the authorized budget.
- **Fine-tuning (4).** Sweep before a full M0 retrain under `given-validation` or `discovery`. A failed or missing sweep leaves the learned behavior unresolved. Record `inconclusive` and diagnose training before using the checkpoint for downstream claims.
- **Generated answers (5).** Apply this check after steering or fine-tuning whenever the evaluation parses letters. Use the judge specified by the task. If missing, log an open item in `EXPERIMENT_RESULTS.md` and pause this evaluation until the user supplies the judge and access configuration. Keep judge, prompt and temperature (at most 0.2) fixed across arms. Save each prompt, orientation, raw answer and three-way verdict. Report per-orientation results and OTHER rates. Recompute preference on valid answers if OTHER increases. Resolve parser discrepancies before interpreting a null. An unaudited null is `inconclusive`.

