# The Daily Reflection Tree

A deterministic end-of-day reflection tool. No LLM at runtime. Pure decision tree.

## Structure

```
/tree/
  reflection-tree.json    ← Part A: the full tree data (34 nodes)
  tree-diagram.md         ← Part A: visual Mermaid diagram
/agent/
  index.html              ← Part B: runnable web agent (open in any browser)
/transcripts/
  persona-1-transcript.md ← Victim / Entitled / Self-Centric path
  persona-2-transcript.md ← Victor / Contributing / Altrocentric path
write-up.md               ← Design rationale (Part A)
README.md                 ← This file
```

## How to Run

**Part B — Web Agent:**
Just open `agent/index.html` in any browser. No server needed. No dependencies. No API calls.

The tree data is embedded directly in the HTML file (copied from `tree/reflection-tree.json`). The agent:
- Loads the tree from the embedded JSON
- Walks each node type correctly
- Branches deterministically based on selected answers
- Accumulates per-axis signals (internal/external, contribution/entitlement, altrocentric/self)
- Interpolates earlier answers into later questions
- Produces a personalized summary from 8 pre-written templates

## How to Read the Tree

Open `tree/reflection-tree.json`. Each node has:

| Field | Description |
|---|---|
| `id` | Unique node identifier |
| `parentId` | Parent in the tree hierarchy |
| `type` | `start`, `question`, `decision`, `reflection`, `bridge`, `summary`, `end` |
| `text` | What the employee sees. `{A1_OPEN.answer}` is interpolated at runtime. |
| `options` | For questions: array of fixed strings. For decisions: array of `{match, next}` routing rules. |
| `target` | Override: jump to this node ID instead of following children. |
| `signal` | State tag accumulated when this node is reached. Format: `axis:pole` |

**Decision nodes** are invisible to the employee. They inspect the last question's answer against `match` arrays and route to `next`. No code beyond a simple lookup.

**Signal tallies** drive the summary key. Example: if `axis1:internal` fires twice and `axis1:external` fires once, the dominant pole for Axis 1 is `internal`.

## Tree Statistics

| Metric | Count |
|---|---|
| Total nodes | 34 |
| Question nodes | 10 |
| Decision nodes | 8 |
| Reflection nodes | 6 |
| Bridge nodes | 2 |
| Summary nodes | 1 |
| Start/End nodes | 2 |
| Axes covered | 3 (Locus, Orientation, Radius) |
| Summary templates | 8 (all axis-pole combinations) |

## Psychological Grounding

| Axis | Framework | Source |
|---|---|---|
| Locus (Victim ↔ Victor) | Locus of Control | Rotter, 1954 |
| Locus (Victim ↔ Victor) | Growth Mindset | Dweck, 2006 |
| Orientation (Entitlement ↔ Contribution) | Psychological Entitlement | Campbell et al., 2004 |
| Orientation (Entitlement ↔ Contribution) | Organizational Citizenship Behavior | Organ, 1988 |
| Radius (Self-Centric ↔ Altrocentric) | Self-Transcendence | Maslow, 1969 |
| Radius (Self-Centric ↔ Altrocentric) | Perspective-Taking | Batson, 2011 |

## Design Principles

1. **No moralizing.** Both poles of each axis receive non-judgmental reflections. The external/entitlement/self-centric path doesn't lecture — it plants a seed.
2. **Behavior before belief.** Questions ask what the employee *did* before asking what they *think*. This reduces rationalization.
3. **Axes are connected, not parallel.** Bridge nodes link the insight from one axis to the framing of the next.
4. **Same answers → same path. Always.** The tree is fully deterministic. Given identical inputs, the output is identical.
