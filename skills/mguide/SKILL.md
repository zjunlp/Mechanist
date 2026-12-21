---
name: mguide
description: Start or resume Mechanist research in Light or Research mode, or request a literature search or field history.
argument-hint: "[light|research] [research question]"
---

# Mechanist

Use the user's language. Parse the optional leading mode from $ARGUMENTS and preserve the remaining request verbatim. Keep the selected mode throughout this task. Change it only on explicit request.

Route once before loading a mode. In Light, handle information requests through the Light resources. Otherwise, for a standalone field history use /mhistory, and for a standalone paper search use /msearch. Strip only the request wrapper, preserve the topic and explicit options, and let the selected skill clarify ambiguous topics. Return after the handoff. Keep literature work within an experiment in its research mode. If the task itself is missing, ask what the user wants to do.

For a new research task without a selected mode, ask once with AskUserQuestion. Offer Light (autonomous strategy, optional tools) and Research (structured experiments, verification and iteration). Retain the question while awaiting the choice.

Read only the selected instructions relative to this file. Pass the remaining request as the mode's arguments.

- [Light](modes/light.md) uses the four resources listed there and host tools. Keep original workflow skills, task files and stage gates out of this mode.
- [Research](modes/research.md) follows the original intake, task confirmation and submission rules. The original commands remain directly callable.

Both modes can consult [methods](../mechanism-methods/SKILL.md), [expertise](../human-expertise/SKILL.md), [retrieval](../information-retrieval/SKILL.md) and [external models](../model-consultation/SKILL.md). Use the installed plugin root to resolve paths, and the user's workspace for research artifacts.
