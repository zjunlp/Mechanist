---
name: msearch
description: "Search academic literature across local and external sources. Use for standalone surveys, Research landscape reports or focused searches for alternative methods, datasets and models."
argument-hint: "[--pipeline-review|--focused] [query]"
allowed-tools: Bash(*), Read, Glob, Grep, WebSearch, WebFetch, Write, Agent, AskUserQuestion, mcp__zotero__*, mcp__obsidian-vault__*
---

# msearch — One-Shot Multi-Source Literature Search

Parse only an explicit leading option from $ARGUMENTS. Use the remaining query and source options as $ARGUMENTS in the selected instructions.

- `--pipeline-review`: follow [Research literature review](../../research-skills/discovery/literature-review.md) and stop after its handoff.
- `--focused`: use [the shared search protocol](search-protocol.md) for the requested gap only. Limit the candidate pool to six papers, return citations and evidence to the caller and skip report generation.
- Otherwise follow the standalone steps below.

Search query: $ARGUMENTS

## Constants

- **REVIEWER_BACKEND = `llm-chat`** — Default: model-consultation CLI (defer to `LLM_MODEL` env). Override with `— reviewer: oracle-pro` via Oracle MCP.
- **PAPER_LIBRARY** — Local PDF collection, organized as **two channels** that are both globbed at retrieval time (Step 0c):
  1. **`literature/`** — *user-curated channel*. PDFs the user manually places here (reading list, must-cite references, annotated copies). **Read-only** — never auto-written or deleted, so anything dropped here is safe and always considered.
  2. **`papers/`** — *machine-managed channel*. Auto-downloaded arXiv PDFs land here (only when `ARXIV_DOWNLOAD = true`, or when the query is an arXiv URL). Regenerable scratch — safe to delete and re-fetch.
  3. Optionally, a custom path the user sets in `CLAUDE.md` under `## Paper Library`.

  **Precedence**: when the same paper appears in both channels (matched by normalized title), the `literature/` copy wins.
- **MAX_LOCAL_PAPERS = 20** — Maximum number of local PDFs to scan (read first 3 pages each). If more are found, prioritize by filename relevance to the topic.
- **ARXIV_DOWNLOAD = false** — When `true`, download top 3-5 most relevant arXiv PDFs to PAPER_LIBRARY after search. When `false` (default), only fetch metadata (title, abstract, authors) via arXiv API — no files are downloaded.
- **ARXIV_MAX_DOWNLOAD = 5** — Maximum number of PDFs to download when `ARXIV_DOWNLOAD = true`.
- **OUTPUT_DIR = `msearch/`** — Standardized home for every run's output (created with `mkdir -p` if missing); override with `— output-dir: <path>`. Each run writes its files under a **per-query subfolder** `msearch/<slug>/` (slug derived deterministically from the query), so multiple searches coexist without clobbering each other. Step 5 writes **two files unconditionally** at the end of every run:
  1. `msearch/<slug>/RESEARCH_LIT.md` — raw retrieval dump (per-paper abstracts/intros + provenance). Audit artifact: what was pulled, before synthesis.
  2. `msearch/<slug>/LANDSCAPE.md` — synthesized landscape (structured paper table + 3-5 paragraph narrative + structural gaps). The digested, human-facing report.
  Both are convenience/audit artifacts only — **never read back by another skill, never a resume gate.**

> 💡 Overrides:
> - `/msearch "topic" — paper library: ~/my_papers/` — custom local PDF path
> - `/msearch "topic" — extra: semantic-scholar` — also run Semantic Scholar API (published venue papers)
> - `/msearch "topic" — extra: deepxiv` — also run DeepXiv progressive retrieval
> - `/msearch "topic" — extra: exa` — also run Exa broad web search
> - `/msearch "topic" — extra: semantic-scholar, deepxiv` — combine multiple extras
> - `/msearch "topic" — arxiv download: true` — download top relevant arXiv PDFs
> - `/msearch "topic" — arxiv download: true, max download: 10` — download up to 10 PDFs

## Workflow

### Step 0: Load Prior Context (if available)

**Skip this step entirely if `research-wiki/` does not exist.** If a prior research wiki is present, use it to seed the search with known context and to flag already-tried dead ends in the synthesized landscape.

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

Read and execute [the shared search protocol](search-protocol.md) for Steps 0a through 3, then resume below.

### Step 4: Output
Present as a structured literature table:

```
| Paper | Venue | Method | Key Result | Relevance | Source |
|-------|-------|--------|------------|-----------|--------|
```

Plus a narrative summary of the landscape (3-5 paragraphs).

If Zotero BibTeX was exported, include a `references.bib` snippet for direct use in paper writing.

### Step 5: Save

Pass the original query as data in the shell variable QUERY. Use the selected output root (default msearch) for both files below. Stop if directory creation fails.

```bash
DEST=$(python3 - "$QUERY" "${OUTPUT_DIR:-msearch}" <<'PY'
import hashlib
from pathlib import Path
import re
import sys
import unicodedata

query = unicodedata.normalize("NFC", sys.argv[1].strip())
if not query:
    raise SystemExit("Missing search query")
label = re.sub(r"[\W_]+", "_", query.lower())[:56].strip("_") or "query"
digest = hashlib.sha256(query.encode()).hexdigest()[:12]
directory = Path(sys.argv[2]) / f"{label}-{digest}"
directory.mkdir(parents=True, exist_ok=True)
print(directory)
PY
) || exit 1
```

Use DEST as the resolved path for every `msearch/<slug>` reference.

**5.1 — Raw retrieval dump (always, unconditional)**

Write the raw retrieved content (every paper actually fetched in Steps 1–3, before synthesis) to `msearch/<slug>/RESEARCH_LIT.md`. This is the audit trail for **what was pulled**, not what it means — keep abstracts/intros verbatim, do not paraphrase.

Suggested file template:

```markdown
# Raw Literature Retrieval: <query from $ARGUMENTS>

**Date**: <YYYY-MM-DD>
**Query**: <one-line from $ARGUMENTS>
**Interpreted as**: <the disambiguated reading from Step 0d, or the default assumption if unambiguous / non-interactive>
**Sources scanned**: <which of mechanic-db / arXiv / S2 / Zotero / Obsidian / local / Exa / DeepXiv were actually queried; mark absent ones>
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

Write the Step 4 output — the structured paper table + 3-5 paragraph narrative + structural gaps — to `msearch/<slug>/LANDSCAPE.md`. This is the **digested**, human-facing report. The raw papers behind it live in `RESEARCH_LIT.md`.

Suggested file template:

```markdown
# Landscape: <query from $ARGUMENTS>

**Date**: <YYYY-MM-DD>
**Scope**: <one-line scope, including any year cutoff; if the query was ambiguous, lead with "Interpreted as: <disambiguated reading>" per Step 0d>
**Based on**: <N> retrieved papers — see `RESEARCH_LIT.md` for the raw retrieval dump

---

## 1. Structured Paper Table

| Paper | Venue | Method | Key Result | Relevance | Source |
|-------|-------|--------|------------|-----------|--------|

## 2. Core Landscape Narrative

<3-5 paragraphs describing the current state of the field, grouped by sub-direction / approach, with consensus and disagreements called out>

## 3. Sub-direction-Specific Work

<group by sub-direction; for each, list the most representative works with one-line takeaways and the gap it leaves>

## 4. Structural Gaps

<explicit gaps from Step 3, one per bullet, each tied to a competitive set>:
- **Gap G1** — <description> — *Competitive set*: <papers> — *Why open*: <reason>
- **Gap G2** — ...

## 5. Prior Dead Ends (if any)

<paste the "Failed Ideas (avoid repeating)" entries extracted from `research-wiki/query_pack.md` in Step 0 when available, verbatim (title + why it failed). If no prior banlist is active, write exactly: _(no prior banlist)_>
- **<failed idea title>** — <why it failed>
- ...
```

Then print a short terminal summary: # papers per source (or "skipped"), total unique papers, the disambiguated reading used, and the two output paths.

**5.3 — Optional saves (only when explicitly requested)**

- Save downloaded paper PDFs to `papers/` (when `ARXIV_DOWNLOAD = true`)
- If Obsidian is available, optionally create a literature review note in the vault

## Key Rules
- Always include paper citations (authors, year, venue)
- Distinguish between peer-reviewed and preprints
- Be honest about limitations of each paper
- Note if a paper directly competes with or supports a given approach
- **Never fail because a MCP server is not configured** — always fall back gracefully to the next data source
- Zotero/Obsidian tools may have different names depending on how the user configured the MCP server (e.g., `mcp__zotero__search` or `mcp__zotero-mcp__search_items`). Try the most common patterns and adapt.
- The `msearch/` folder is the standardized output home; do not scatter results elsewhere.
