# Roadmap

Future work items for the DeltaSift template. Not a commitment —
a prioritized backlog.

## Now

High-priority improvements to the template itself.

### Tooling

- [ ] Add a `tools/validate` wrapper that checks KB structural integrity
  (orphan files, oversized files) — currently only
  available as the `.claude/commands/kb-audit.md` slash command, which
  requires Claude Code. Should also handle oversized files end-to-end:
  flag files over 30K chars, then offer to split them following
  `CONTENT-STYLE.md` rules (find a genuine analytical seam, create a
  `part-2` sibling, reindex, rebuild connections).

## Next

Medium-priority enhancements.

### Tooling

- [ ] Tune non-list LLM prompt — explore suppressing preamble ("no preamble,
  2–4 sentences") and stronger "direct" framing vs. current "concisely in a
  neutral analytical tone".
- [ ] Improve error messages in `kb_index.py` when `config.yaml` is missing
  or malformed (currently a raw Python traceback)
- [ ] Add `--dry-run` flag to `kb_index.py` — show which files would be
  re-indexed without actually embedding
- [ ] Add `--format json` option to `kb_search.py` for programmatic consumption
  (currently stdout-only, human-readable)

### Workflow

- [ ] Implement deferred items from `index_notes.md` (dedup workflow section):
  calibration step for score bands in AGENTS.md, and the detail-check
  decision tree in `prompts/process-input-files.md` step d

### Documentation

- [ ] **End-to-end walkthrough with screenshots** — a thorough tutorial doc
  (separate from QUICKSTART/WORKFLOW) covering a real session from start to
  finish: clone the repo → open Claude Code → ingest 2–3 sample docs
  (including a de-duplication and a rephrasing example) → run incremental
  reindex → CLI semantic search (`tools/search`) → section diagnostics
  (`tools/stats`) → start the web server → walk every UI feature (graph with
  neighborhood hover, rendered page view, `/stats` word cloud + click-to-search,
  dark mode toggle, keyboard shortcuts `s`/`a`/`f`) → Ollama Ask your KB
  end-to-end. Each step gets a screen cap. Goal: a new user can follow it
  without reading AGENTS.md first.

- [ ] Document the "Notes" pattern for capturing tried-and-failed approaches
  (see `index_notes.md` for the first example). Add guidance in the template
  so users know to record dead ends with reasoning — prevents repeating
  mistakes across sessions. Notes on embedding-only pre-scans and cheap
  LLM triage tiers are the seed content.

## Later

Lower-priority or larger-scope efforts.

### Features

- [ ] **UMAP semantic scatter** — on the `/stats` page, project chunk embeddings
  from ChromaDB to 2D via `umap-learn`, plot as a D3 scatter where each dot is
  a chunk colored by file/directory; semantically similar chunks cluster
  together, revealing the KB's topical structure; click a dot → navigate to
  that page/section. Note: `umap-learn` is a heavier dependency (~500MB with
  numpy/scipy) and projection takes a few seconds — cache the result

- [ ] Tagging or metadata system beyond file/directory structure (e.g. YAML
  front matter fields that `kb_index.py` indexes and `kb_search.py` can
  filter on)
- [ ] **`/reindex` endpoint in Flask app** — `POST` triggers incremental reindex,
  `DELETE` triggers full rebuild; both run `kb_index.py` then `connections.py`
  as a subprocess. `GET /reindex/stream` is an SSE endpoint that streams
  stdout line-by-line to the browser (a `<pre>` log panel with auto-scroll).
  Prevents concurrent runs with a lock; nav link added to base template.
- [ ] **Keyword/exact search** — `tools/grep` wrapper that searches `kb/**/*.md`
  and formats output (file, heading path, snippet) the same way as
  `kb_search.py`; fills the gap when semantic search is the wrong tool for
  known exact terms or phrases
- [ ] **Broken internal link checker** — `tools/check-links` scans all `kb/`
  markdown for `[...](*.md)` targets and reports ones that don't resolve;
  catches link rot from file renames/splits before it accumulates
- [ ] **Backlinks** — "what files explicitly link to this file?" flag on
  `connections.py --backlinks <file>`; more actionable than semantic neighbors
  when reorganizing or splitting a file
- [ ] Integration with Obsidian — detect and preserve Obsidian-style links
  (`[[wikilinks]]`) during chunking, or convert them to standard markdown
  links
- [ ] `kb_search.py --filter` flag to narrow results by directory, file
  pattern, or front matter field

### Infrastructure

- [ ] Optional PostgreSQL or SQLite backend for `kb_search.py` as an
  alternative to ChromaDB (ChromaDB works fine for small-to-medium KBs,
  but some users prefer a familiar database)
