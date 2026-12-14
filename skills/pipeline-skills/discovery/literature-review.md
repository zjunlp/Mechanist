# Research Literature Review

Research topic: $ARGUMENTS

## Constants


- **REVIEWER_BACKEND = `llm-chat`** — Default: model-consultation CLI (defer to `LLM_MODEL` env). Override with `— reviewer: oracle-pro` via Oracle MCP.
- **PAPER_LIBRARY** — Local PDF collection, organized as **two channels** that are both globbed at retrieval time (Step 0c):
  1. **`literature/`** — *user-curated channel*. PDFs the user manually places here (reading list, must-cite references, annotated copies). **Read-only** to the pipeline — never auto-written or deleted, so anything dropped here is safe and always considered.
  2. **`papers/`** — *machine-managed channel*. The pipeline auto-downloads arXiv PDFs here (only when `ARXIV_DOWNLOAD = true`, or when `REF_PAPER` is an arXiv URL — see Phase 0.5 of `/auto-claim`). Regenerable scratch — safe to delete and re-fetch.
  3. Optionally, a custom path the user sets in `CLAUDE.md` under `## Paper Library`.

  **Precedence**: when the same paper appears in both channels (matched by normalized title), the `literature/` copy wins.
- **MAX_LOCAL_PAPERS = 20** — Maximum number of local PDFs to scan (read first 3 pages each). If more are found, prioritize by filename relevance to the topic.
- **ARXIV_DOWNLOAD = false** — When `true`, download top 3-5 most relevant arXiv PDFs to PAPER_LIBRARY after search. When `false` (default), only fetch metadata (title, abstract, authors) via arXiv API — no files are downloaded.
- **ARXIV_MAX_DOWNLOAD = 5** — Maximum number of PDFs to download when `ARXIV_DOWNLOAD = true`.
- **OUTPUT_DIR = `idea-stage/`** — Where to write the two files in Step 5. Defaults to `idea-stage/` (created if missing) regardless of caller; override with `— output-dir: <path>`. Step 5 writes **two files unconditionally** at the end of every run:
  1. `<OUTPUT_DIR>/RESEARCH_LIT.md` — raw retrieval dump (per-paper abstracts/intros + provenance). **Pure audit artifact** — never read back by any downstream skill, only for human inspection of what was retrieved before synthesis. Not a resume gate.
  2. `<OUTPUT_DIR>/LANDSCAPE.md` — synthesized landscape (structured paper table + 3-5 paragraph narrative + structural gaps). **Read by `/idea-creator` Phase 1 from disk**, then pasted into its Phase 2 llm-chat brainstorm prompt — this is the canonical inter-phase data carrier when `/msearch --pipeline-review → /idea-creator` are chained (e.g. via `/auto-claim`). Standalone `/idea-creator` calls (no prior `/msearch --pipeline-review`) run their own fallback survey and write `LANDSCAPE.md` themselves using this same template. Still **not a resume gate** — upstream skills (`/auto-claim`) key resume on the downstream deliverable `IDEA_REPORT.md`, not on `LANDSCAPE.md`.

> 💡 Overrides:
> - `/msearch --pipeline-review "topic" — paper library: ~/my_papers/` — custom local PDF path
> - `/msearch --pipeline-review "topic" — extra: semantic-scholar` — also run Semantic Scholar API (published venue papers)
> - `/msearch --pipeline-review "topic" — extra: deepxiv` — also run DeepXiv progressive retrieval
> - `/msearch --pipeline-review "topic" — extra: exa` — also run Exa broad web search
> - `/msearch --pipeline-review "topic" — extra: semantic-scholar, deepxiv` — combine multiple extras
> - `/msearch --pipeline-review "topic" — arxiv download: true` — download top relevant arXiv PDFs
> - `/msearch --pipeline-review "topic" — arxiv download: true, max download: 10` — download up to 10 PDFs

## Workflow

### Step 0: Load Prior Banlist (if available)

**Skip this step entirely if `research-wiki/` does not exist.** This is the *reader* counterpart to Step 6 (which *writes* the wiki). It seeds the search with prior context and — critically — carries the failed-idea **banlist** forward into `LANDSCAPE.md` (Step 5.2), so `/idea-creator`'s generation step can avoid repeating dead ends.

```
if research-wiki/query_pack.md exists AND is less than 7 days old:
    Read query_pack.md and use it as follows:
    - Treat listed gaps as priority search seeds for Step 1 (both lanes)
    - Treat top papers as known prior work (do not re-search them)
    - Extract the "Failed Ideas (avoid repeating)" section verbatim and carry it
      forward — it becomes the Banlist in LANDSCAPE.md Step 5.2 (do NOT discard it)
else if research-wiki/ exists but query_pack.md is stale or missing:
    python3 tools/research_wiki.py rebuild_query_pack research-wiki/
    Then read query_pack.md as above
else:
    skip — no wiki, banlist is empty
```

Read and execute [the shared search protocol](../../information-retrieval/msearch/search-protocol.md) for Steps 0a through 3, then resume below.

### Step 4: Output
Present as a structured literature table:

```
| Paper | Venue | Method | Key Result | Relevance to Us | Source |
|-------|-------|--------|------------|-----------------|--------|
```

Plus a narrative summary of the landscape (3-5 paragraphs).

If Zotero BibTeX was exported, include a `references.bib` snippet for direct use in paper writing.

### Step 5: Save

**5.1 — Raw retrieval dump (always, unconditional)**

Write the raw retrieved content (every paper actually fetched in Steps 1–3, before synthesis) to `<OUTPUT_DIR>/RESEARCH_LIT.md`. Default `OUTPUT_DIR` is `idea-stage/` (`mkdir -p` it if missing). This is the audit trail for **what was pulled**, not what it means — keep abstracts/intros verbatim, do not paraphrase.

Suggested file template:

```markdown
# Raw Literature Retrieval: <topic from $ARGUMENTS>

**Date**: <YYYY-MM-DD>
**Query**: <one-line from $ARGUMENTS>
**Sources scanned**: <which of mechanic-db / arXiv / S2 / Zotero / Obsidian / local / Exa / DeepXiv were actually queried; mark absent ones
**Query formulations used**:
- <query 1>
- <query 2>
- ...

---

## Retrieved Papers

### Paper 1: <Title>
- **Authors**: <author list>
- **Year**: <year>
- **Venue**: <venue or "arXiv preprint">
- **Source**: <mechanic-db / arXiv API / Semantic Scholar / Zotero / Obsidian / local PDF / WebSearch / Exa / DeepXiv>
- **Identifier**: <arXiv ID / DOI / file path>
- **URL**: <link if available>

**Abstract**:
<full abstract text, verbatim>

**Introduction / first pages** (only when available — local PDFs read first 3 pages; arXiv via WebFetch when fetched):
<intro text, verbatim>

---

### Paper 2: ...
```

Order papers by relevance to the topic (most relevant first) or by source priority (Zotero → Obsidian → local → mechanic-db results → arXiv API → WebSearch). Note papers de-duplicated across sources by listing all matched sources in the `Source` field (e.g., `Source: arXiv API + WebSearch`).

**5.2 — Synthesized landscape (always, unconditional)**

Write the Step 4 output — the structured paper table + 3-5 paragraph narrative + structural gaps — to `<OUTPUT_DIR>/LANDSCAPE.md`. This is the **digested** view: what downstream phases (idea brainstorm prompts, gap-driven idea generation) actually consume conceptually. The raw papers behind it live in `RESEARCH_LIT.md`.

Suggested file template:

```markdown
# Landscape: <topic from $ARGUMENTS>

**Date**: <YYYY-MM-DD>
**Scope**: <one-line scope, including any year cutoff; if the topic was ambiguous, lead with "Interpreted as: <disambiguated reading>" per Step 0d>
**Based on**: <N> retrieved papers — see `RESEARCH_LIT.md` for the raw retrieval dump

---

## 1. Structured Paper Table

| Paper | Venue | Method | Key Result | Relevance to Us | Source |
|-------|-------|--------|------------|-----------------|--------|

## 2. Core Landscape Narrative

<3-5 paragraphs describing the current state of the field, grouped by sub-direction / approach, with consensus and disagreements called out>

## 3. Sub-direction-Specific Work

<group by sub-direction; for each, list the most representative works with one-line takeaways and the gap it leaves>

## 4. Structural Gaps

<explicit gaps from Step 3, one per bullet, each tied to a competitive set>:
- **Gap G1** — <description> — *Competitive set*: <papers> — *Why open*: <reason>
- **Gap G2** — ...

## 5. Banlist — Failed Ideas (do not regenerate)

<paste the "Failed Ideas (avoid repeating)" entries extracted from `research-wiki/query_pack.md` in Step 0 when available, verbatim (title + why it failed). These are ideas already tried and abandoned; `/idea-creator` pastes this section into its brainstorm prompt so the generator does not re-propose them or close variants. If no prior banlist is active, write exactly: _(no prior banlist)_>
- **<failed idea title>** — <why it failed>
- ...
```

**Important — file roles differ:**

- `RESEARCH_LIT.md` is a **pure audit artifact** — never read back by any downstream skill. Only for human inspection.
- `LANDSCAPE.md` is the **canonical inter-phase data carrier**: `/idea-creator` Phase 1 reads it from disk when present, and Phase 2 pastes it into the llm-chat brainstorm prompt. Standalone `/idea-creator` calls (no prior `/msearch --pipeline-review`) run a fallback survey and write `LANDSCAPE.md` themselves using the Step 5.2 template.

**Neither file is a resume gate.** Overwriting on re-run is intended: both files always reflect the most recent retrieval. Resume protocols in upstream skills must continue keying off their own downstream deliverables (e.g. `IDEA_REPORT.md`), never off these files. Rationale: if `IDEA_REPORT.md` is missing, we have no proof the Phase 1 → Phase 2 chain completed; re-running Phase 1 to overwrite `LANDSCAPE.md` fresh is safer than trusting an interrupted run's leftovers.

**5.3 — Optional saves (only when explicitly requested)**

- Save downloaded paper PDFs to `papers/` (when `ARXIV_DOWNLOAD = true`)
- Update related work notes in project memory
- If Obsidian is available, optionally create a literature review note in the vault

## Key Rules
- Always include paper citations (authors, year, venue)
- Distinguish between peer-reviewed and preprints
- Be honest about limitations of each paper
- Note if a paper directly competes with or supports our approach
- **Never fail because a MCP server is not configured** — always fall back gracefully to the next data source
- Zotero/Obsidian tools may have different names depending on how the user configured the MCP server (e.g., `mcp__zotero__search` or `mcp__zotero-mcp__search_items`). Try the most common patterns and adapt.
