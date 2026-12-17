# AGENTS.md — Knowledge Base Navigation & Rules

> **Purpose:** Tells any AI agent how to navigate, query, and maintain `learning-docs` without blind repo-wide grepping.
> Adapted from the 3-layer LLM Wiki pattern.

---

## Agent Load Order

Load files in this order before answering questions or adding new learnings:

1. **`AGENTS.md`** *(this file)* — conventions, source-of-truth order, and update rules.
2. **`log.md`** — append-only timeline of recent sessions, completions, and decisions.
3. **`wiki/README.md`** & **`wiki/knowledge/index.md`** — derived catalog of synthesized knowledge, entities, and concepts.
4. **Authoritative sources (Layer 1):**
   - `certifications/<cert-name>/` — labs, assessments, and session transcripts
   - `projects/<project-name>/` — project architecture, learnings, and troubleshooting
   - `notes/<topic>/` — reusable TILs and reference notes

### Authority Order

1. **`certifications/`, `projects/`, `notes/`** — authoritative raw records (source of truth).
2. **`log.md`** — operational timeline and recent context.
3. **`wiki/knowledge/`** — derived index and synthesized summaries. If `wiki/` disagrees with Layer 1, **Layer 1 wins**; update `wiki/` to match.

### Hard Rules

- **Do not** grep the entire repository as your primary lookup—read `wiki/knowledge/index.md` and `log.md` first, then jump directly to the relevant folder.
- **Keep raw conversation logs immutable** unless explicitly asked to append new turns.
- **Update the index on every addition:** when adding a new project, certification, or note, update `wiki/knowledge/index.md`, `log.md`, and `README.md`.
- **Cite exact file paths** when referencing facts or configurations from this repo.

---

## Repository Architecture

```text
learning-docs/
├── AGENTS.md                        # Layer 0: Agent instructions & load order
├── README.md                        # Layer 0: Human overview & top-level links
├── log.md                           # Layer 0: Append-only chronological log
│
├── certifications/                  # Layer 1: Certifications, badges & exam labs
│   └── aws-partner-fde/             # AWS Partner: FDE Validated (labs + logs + images)
│
├── projects/                        # Layer 1: Per-project learnings & troubleshooting
│   └── <project-name>/
│       ├── README.md                # Overview, stack, status
│       ├── architecture.md          # Key design decisions
│       └── troubleshooting.md       # Issues hit & fixes
│
├── notes/                           # Layer 1: Topic-based TILs & reusable snippets
│   ├── aws/
│   ├── kubernetes/
│   ├── devops/
│   └── ai-agents/
│
└── wiki/                            # Layer 2: Derived agent retrieval layer
    ├── README.md                    # How agents use the wiki
    ├── SCHEMA.md                    # Frontmatter & maintenance cadence
    └── knowledge/
        ├── index.md                 # Master catalog of synthesized pages
        ├── log.md                   # Knowledge-base update log
        ├── concepts/                # Cross-cutting concepts (e.g. pgvector, MCP, IAM)
        ├── entities/                # Pointers & summaries for certifications/projects
        └── decisions/               # Dated architecture & tooling decisions
```

---

## Adding New Content

### Adding a New Project (`projects/<project-name>/`)
1. Create `projects/<project-name>/README.md` (overview, stack, repo links), `architecture.md`, and `troubleshooting.md` (as needed).
2. Add an entity pointer in `wiki/knowledge/entities/<project-name>.md` with YAML frontmatter (see `wiki/SCHEMA.md`).
3. Update `wiki/knowledge/index.md`, `README.md`, and append an entry to `log.md`.

### Adding a New Certification or Badge (`certifications/<slug>/`)
1. Store lab trackers, notes, and screenshots inside `certifications/<slug>/`.
2. Add an entity summary in `wiki/knowledge/entities/<slug>.md`.
3. Update `wiki/knowledge/index.md`, `README.md`, and `log.md`.

### Adding a Reusable Note (`notes/<topic>/<note>.md`)
1. Place topic-specific learnings in `notes/aws/`, `notes/kubernetes/`, `notes/devops/`, or `notes/ai-agents/` (add new topic folders as needed).
2. Link notable cross-project concepts in `wiki/knowledge/concepts/`.
