---
name: mechanism-explore
description: 'Macro-level strategic directions for investigating the *mechanism* behind a model behavior — the downstream half of the project''s mission (mine LLM behaviors, then explain the mechanism behind them). Use once a phenomenon is observed in a model — whether already established/known or freshly mined by `/mechanism-behavior-discovery` — and the task is to choose *how* to investigate the internal cause. It is the strategy layer above the concrete method families in `/mechanism-methods`, organized around six parallel research directions — **Location**, **Causal Intervention**, **Tuning & Editing**, **Formation Tracing**, **Unit Interpretation**, **Decision Auditing** — plus how to combine them into strategies. Domain-general: it prescribes strategy, not any single model, modality, or method.'
---

# Mechanism — Explore

The explanation half of the loop. Given a validated phenomenon, this skill is the **macro-level plan** for finding the mechanism behind it. It decides **which strategic directions to pursue, and in what order** — the families in **`/mechanism-methods`** execute the chosen directions.

> A mechanism claim is **causal**: "component X is responsible for behavior B" means intervening on X changes B in the predicted, specific way. *Locating* X is necessary but not sufficient — only intervention earns the word "mechanism."

## When to Use

A phenomenon is in hand — whether already established/known or handed off from `/mechanism-behavior-discovery` — and the question is now *where* it is computed, *whether* that component causes it, *whether* it can be tuned for use, *how* it formed, *what it means*, or *whether the model's decision is trustworthy*. Do **not** use this skill to find a phenomenon (that is `/mechanism-behavior-discovery`), nor as a substitute for the chosen family's method file in `/mechanism-methods`.

## Select research directions

Read [mechanism strategy](../../../human-expertise/mechanism-strategy.md) for the six directions, their evidence requirements and example combinations. Choose only directions needed to answer the question. Follow an explicit task or plan specification.

## Goal

Based on the user's intent, design a few suitable mechanism-research strategies and directions for them. The common ones are the five strategies in the table above: **Mechanistic evidence** (Location + Causal Intervention), **Capability / editing** (Location + Tuning), **Complete account** (Location + Causal Intervention + Formation Tracing), **Explaining a model** (Unit Interpretation), and **Decision reliability** (Decision Auditing).

**Keep the mechanism claim at the right altitude — hypothesize the *kind* of component, not its exact identity.** The claim should assert that *some* internal component (a layer / neuron / head / circuit / feature direction) carries or causes the target behavior — not pin down *which specific* layer or *which exact* feature. Those concrete identities are precisely what the experiment stage is meant to discover (the Location + Causal Intervention work); fixing them at claim time pre-empts the experiments and risks committing to a specific mechanism the runs may not bear out.

**If a record of mechanism directions already investigated for this same phenomenon (with their outcomes) is provided**, propose a direction from the **candidate set = untried directions ∪ directions left `inconclusive`**. Do **not** re-propose a direction already shown to **hold (confirmed)** or already **refuted** — those are settled. A direction left **`inconclusive`** is *not* settled (the test failed to decide); it is a legitimate retry candidate, ideally with a stronger test. Build on what the prior outcomes established.

**An explicit user/plan-specified direction overrides this avoidance.** when the task pins a direction, use it directly rather than picking a complementary untried one. Deciding whether to honor a pin that collides with an already-`confirmed`/`refuted` direction is the **caller's** responsibility, not this skill's — act on whatever honor-or-replace decision the caller hands you, and do **not** raise that confirmation yourself.
