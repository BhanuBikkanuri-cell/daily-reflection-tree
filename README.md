# The Daily Reflection Tree

An end-of-day deterministic reflection tool — no LLM at runtime. Built for the DT Fellowship Assignment.

---

## Repository Structure

```
/tree/
  reflection-tree.json     ← Part A: Full tree as structured data (28 nodes)
  tree-diagram.md          ← Part A: Visual diagram (Mermaid)
/agent/
  index.html               ← Part B: Runnable web agent (open in any browser)
/transcripts/
  persona-1-transcript.md  ← External / Entitled / Self-centric path
  persona-2-transcript.md  ← Internal / Contributing / Altrocentric path
write-up.md                ← Design rationale (Part A)
README.md                  ← This file
```

---

## How to Run the Agent (Part B)

The agent is a single self-contained HTML file. No server, no build step, no dependencies to install.

```bash
open agent/index.html
```

Or just drag `agent/index.html` into any modern browser.

**Requirements:** Modern browser (Chrome, Firefox, Safari, Edge). No internet connection required after loading.

---

## How to Read the Tree (Part A)

The tree is in `tree/reflection-tree.json`. Every node has:

| Field | Meaning |
|-------|---------|
| `id` | Unique node identifier |
| `type` | `start`, `question`, `decision`, `reflection`, `bridge`, `summary`, `end` |
| `text` | Displayed text. `{NODE_ID}` is replaced with the employee's earlier answer. |
| `options` | Fixed choices shown to the employee. Empty for non-interactive nodes. |
| `signal` | What this node writes to state (e.g. `axis1:internal`) |
| `next` | Default next node ID |
| `routes` | For decision nodes — conditional routing rules |
| `routeOn` | Which answer to use for routing (by node ID) |
| `routeOnSignal` | Route based on accumulated signal tally for an axis |

### Tracing a Path

To trace the "victim/entitled/self-centric" path manually:

```
START → A1_OPEN (Stormy)
→ A1_D1 [routes to A1_Q_AGENCY_LOW]
→ A1_Q_AGENCY_LOW (Wait and see)
→ A1_D2_LOW [routes to A1_Q_FOLLOW_EXT]
→ A1_Q_FOLLOW_EXT [signal: axis1=external]
→ A1_D3 [signal axis1=external → A1_R_EXT]
→ A1_R_EXT → BRIDGE_1_2 → A2_OPEN (hoping for smooth)
→ A2_D1 [routes to A2_Q_ENTIT]
→ A2_Q_ENTIT [signal: axis2=entitlement]
→ A2_Q_FOLLOW → A2_D2 [signal axis2=entitlement → A2_R_ENTIT]
→ A2_R_ENTIT → BRIDGE_2_3 → A3_OPEN (just me)
→ A3_D1 [routes to A3_Q_SELF]
→ A3_Q_SELF [signal: axis3=self]
→ A3_Q_FOLLOW → A3_D2 [signal axis3=self → A3_R_SELF]
→ A3_R_SELF → SUMMARY → END
```

See `/transcripts/` for both full paths rendered as readable conversations.

---

## The Three Axes

| Axis | Spectrum | Psychology |
|------|----------|------------|
| Locus | Victim ↔ Victor | Rotter's Locus of Control (1954) + Dweck's Mindset (2006) |
| Orientation | Entitlement ↔ Contribution | Campbell et al. (2004) + Organ's OCB (1988) |
| Radius | Self-Centric ↔ Altrocentric | Maslow's Self-Transcendence (1969) + Batson's Perspective-Taking (2011) |

---

## Key Design Decisions

1. **No free text.** Every node produces a fixed signal. This forces the questions to hold the full spectrum.

2. **State accumulates signals, not scores.** The tree doesn't compute a number. It routes on the most recently set signal per axis. This keeps the conversation feeling like a conversation, not a test.

3. **Interpolation, not generation.** `{A1_OPEN}` in a reflection node gets replaced with the employee's exact earlier answer. The tree never generates text — it assembles it from templates and the employee's own words.

4. **Non-moralizing reflections.** Both branches of each axis receive a thoughtful reflection. The "victim" reflection doesn't shame; the "external" reflection doesn't lecture. The tone is a wise colleague, not a manager.

5. **The axes connect.** Bridge nodes transition by referencing the previous axis's theme: from *how you moved* → *what you brought* → *who you brought it for*. The progression is psychological, not arbitrary.
