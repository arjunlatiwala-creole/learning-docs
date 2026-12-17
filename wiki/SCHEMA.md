# Wiki Schema

## Layers
| Layer | Location | Role |
|---|---|---|
| **Runtime context** | `AGENTS.md`, `README.md`, `log.md` | Agent entrypoint, human index, timeline |
| **Source (SoT)** | `certifications/`, `projects/`, `notes/` | Authoritative raw docs, labs, logs |
| **Knowledge (derived)** | `wiki/knowledge/` | Synthesized summaries, entities, concepts, decisions |

## Frontmatter for `wiki/knowledge/` Pages
```yaml
---
type: concept | entity | decision | connection
verified: true | false
sources: [relative/path/to/source.md]
updated: YYYY-MM-DD
---
```

## Maintenance Cadence
| Trigger | Action |
|---|---|
| New project added | Add `wiki/knowledge/entities/<project>.md`, update `knowledge/index.md` & root `log.md` |
| New certification/lab | Update entity page, `knowledge/index.md`, and root `log.md` |
| Reusable pattern found | Add `wiki/knowledge/concepts/<topic>.md` and link from `knowledge/index.md` |
| Architecture/tooling choice | Add `wiki/knowledge/decisions/YYYY-MM-DD-<slug>.md` |
