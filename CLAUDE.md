# LLM Wiki Schema — Momo Viral

## Purpose

Knowledge base for going viral on X (Twitter), product launches, and growth strategies.
Tracks proven templates, audience building techniques, and launch mechanics.

## Directory Structure

Following Karpathy's LLM Knowledge Base pattern:

- **raw/** — source documents (immutable, never edited by LLM)
  - Each source gets its own directory: `raw/source-name/`
  - `source.md` — the clipped article or document
  - `images/` — images referenced by or related to the source
  - Keep sources organized by topic or type

- **wiki/** — LLM-compiled and maintained knowledge base
  - `index.md` — root catalog of all pages
  - `log.md` — chronological record of ingests and queries
  - `summaries/` — one-page summaries of source documents
  - `overviews/` — synthesis and current understanding
  - `concepts/` — strategies, frameworks, and tactics
  - `entities/` — platforms, products, people, communities
  - `analyses/` — multi-source synthesis and comparisons
  - `research/` — exploratory investigations
  - `graph.json` — knowledge graph of interconnected concepts

## Wiki Conventions

### Page Format

- YAML frontmatter: `type`, `created_at`, `last_updated`, `source_count`,
  `tags`, `related_pages`
- Markdown body with clear sections
- Internal links using `[[page-name]]` syntax (Obsidian compatible)
- External links with citations

### Page Types

1. **entity** — a person, platform, product, or community (e.g., "X Platform",
   "Momo", "Founders Inc")
2. **concept** — a strategy, tactic, or framework (e.g., "Viral Hooks", "Demo
   Video Structure", "Content Warming")
3. **summary** — one-page summary of an ingested source document
4. **analysis** — synthesis of multiple sources, comparison, or deep dive into a
   topic
5. **research** — exploratory page investigating a question or gap; may be
   incomplete
6. **overview** — current synthesis and understanding across all sources
   (usually one per domain)

### Frontmatter Format

```yaml
type: [entity|concept|summary|analysis|research|overview]
created_at: YYYY-MM-DD
last_updated: YYYY-MM-DD
source_count: N
tags: [tag1, tag2]
related_pages:
    - page: concepts/viral-hooks
      relation: defines
    - page: entities/x-platform
      relation: exemplifies
```

#### Relationship Types

- `defines` — page defines or is foundational to target
- `exemplifies` — page is an example of target
- `relates_to` — general connection
- `contradicts` — page disputes or challenges target
- `expands_on` — page elaborates on target
- `influenced_by` — page was shaped by target
- `part_of` — page is part of target (composition)
- `precursor_to` — page preceded or led to target

**Graph queries:** With typed relationships in frontmatter, you can:

- Generate knowledge graphs with edge labels
- Find "concept hubs" (pages with many connections)
- Detect contradictions or tensions
- Trace idea lineages and influences

### Naming

- Lowercase with hyphens: `viral-hooks.md`, `demo-video-structure.md`
- One concept per page
- Plural for collections: `viral-templates.md`, `growth-stages.md`

### Images & Assets

- **Store in `raw/`** alongside source documents
- Don't duplicate in wiki; reference from raw/
- Link syntax: `![Description](../raw/path/to/image.jpg)`
- When ingesting a source with images, keep them in raw/ with the source
- The LLM reads and references them during ingest, not duplicated

## Ingest Workflow

When you add a source to `raw/`:

1. Read and summarize the source
2. Identify key entities, concepts, and claims
3. Create/update relevant wiki pages
4. Update `index.md` (add or modify page entries)
5. Update `overview.md` if synthesis changes
6. Append entry to `log.md`
7. Discuss takeaways with you

## Query Workflow

When you ask a question:

1. Read `index.md` to identify relevant pages
2. Read those pages
3. Synthesize an answer with citations
4. If the answer is valuable and novel, file it as a wiki page
5. Optionally append to `log.md`

## Lint Workflow

Periodically (e.g., after every 5–10 ingests):

1. Check for contradictions between pages
2. Identify orphan pages (not linked from anywhere)
3. Look for stale or superseded claims
4. Suggest missing pages or new sources to investigate
5. Report to you with specific recommendations

## Notes

- You curate sources; I maintain the wiki
- The wiki is version-controlled (git) — history is preserved
- Pages are written in markdown for portability and easy viewing in Obsidian or
  any editor
- Start small, grow incrementally
