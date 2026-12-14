---
name: mechanism-behavior-discovery
description: 'Mine behavioral regularities in neural-network (LLM / multimodal) models — the upstream half of the project''s mission (find a behavior worth explaining, then investigate the mechanism behind it). Use this skill when the task is open-ended: surface a *new* behavioral phenomenon — a candidate claim / research direction — rather than investigate an already-named mechanism. It gives strategies for choosing which behavior to probe and how to choose the data that validates it. The output is a candidate phenomenon that hands off to `/mechanism-explore` for mechanistic investigation. Domain-general: no assumption about model family, modality, or task.'
---

# Mechanism — Behavior Discovery

The discovery half of the loop: before you can explain *why* a model does something, you need a behavior worth explaining. This skill helps surface a **new behavioral phenomenon** — a candidate claim — and choose the data that tests it. The sharpened phenomenon (a one-sentence falsifiable behavior, its data/metric, and a plausible internal locus) hands off to `/mechanism-explore`.

A phenomenon is an observable, reproducible regularity in a model's input→output behavior that is not obvious a priori. A candidate is worth pursuing when it is **real, non-obvious, specific, robust, and tractable** (a plausible internal locus exists to explain it).

## When to Use

The task is open-ended — "find something interesting about how this model behaves," "what's surprising here." Do **not** use it to explain an already-named behavior (that is `/mechanism-explore`) or to score a model on a fixed benchmark.

This skill runs only when the phenomenon is **not** already pinned by the user. When the user explicitly names the phenomenon to investigate, the caller skips discovery entirely and goes straight to explaining that named phenomenon — so a behavior-level override is handled by the caller, not here.

## Select one phenomenon

Read [behavior discovery](../../../human-expertise/behavior-discovery.md) before generating candidates. Apply [data constraints](../../experiment/data-rule/SKILL.md) to the proposed validation set. Consider both broad effects and precise boundary conditions. Match the question to the user's domain and the consequences of the behavior.

Generate several candidates internally and commit to exactly one. Hand off a falsifiable sentence, contrasting conditions, the data and metric, and a plausible internal locus to `/mechanism-explore`. Keep other candidates as a backlog.

**If a record of already-explored phenomena and their outcomes is provided**, pick a phenomenon that is **distinct from all of them**. In particular, do **not** re-propose a phenomenon already **established**, **conditional** (it holds, under stated conditions), or **not-established** (refuted) — those questions are answered; choose a genuinely new direction (you may build on what those outcomes taught you). A phenomenon left **`inconclusive`** is *not* settled (the test failed to decide) — it remains a valid retry target, not something to avoid. The phenomena you considered but did not commit to are worth noting as a backlog for a later round.
