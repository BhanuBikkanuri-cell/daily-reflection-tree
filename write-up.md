# Design Rationale: The Daily Reflection Tree

## Why These Questions

The hardest constraint in this assignment is the ban on free text. Every question must hold the full spectrum of a psychological axis inside three to five choices — not a Likert scale, not a label, but a *real moment* an employee can recognise themselves in.

### Axis 1 — Locus of Control

Rotter's work (1954) distinguished between people who attribute outcomes to their own actions versus external forces. The mistake most tools make is framing this as "do you take responsibility?" — which is leading and moralistic. Nobody selects "no" to that.

Instead, the opening question uses indirect framing: **weather metaphors**. Weather is something that *happens to you*. By asking "if today were a weather report", we reveal a prior assumption — the employee is already narrating the day in terms of environmental conditions. Only then do we ask where *they* were in that picture.

The follow-up diverges: employees who selected positive/adaptive weather get asked *why things worked*, surfacing whether they credit preparation (internal) or timing (external). Employees who selected negative weather get asked what their first instinct was — surfacing whether they sought control or waited.

**Branching trade-off**: I chose two follow-up tracks rather than four, collapsing the four starting options into two groups. The cost is some precision; the gain is a conversation that doesn't feel like a flowchart to the employee.

### Axis 2 — Contribution vs Entitlement

Campbell et al. (2004) described entitlement as a *stable trait* — a belief that one deserves more regardless of contribution. The challenge: entitled people don't experience themselves as entitled. They experience themselves as *wronged*.

The opening question probes *morning orientation* — before anything went right or wrong. "What did I come in ready for?" is harder to rationalise post-hoc than "what did I do today?". This borrows from Organ's (1988) OCB framing: discretionary effort is a posture, not a transaction.

The critical design choice was making the entitlement options *genuinely honest, not shameful*. "I felt my effort wasn't seen" is a real, understandable feeling. The tree doesn't judge it — it names it, then moves.

**Branching trade-off**: Contribution and entitlement share a follow-up question before the reflection. This creates a natural pause regardless of path — preventing the "I got the good branch" effect where some paths feel like praise and others like criticism.

### Axis 3 — Radius of Concern

Maslow's 1969 paper, "Theory Z", proposed a tier above self-actualization: self-transcendence, the orientation toward something beyond the self. Batson's (2011) work on perspective-taking operationalises this concretely — it's not a feeling of warmth, it's a cognitive act of holding another's position.

The key question asks "who was in the picture with you?" on a spectrum: just me → team → specific colleague → customers/mission. This directly maps to Batson's concentric model of concern. The options are honest — a day that was "just me, heads-down" is not bad, it's just narrow. The tree reflects that neutrally.

**Branching trade-off**: Axis 3 has the fewest decision branches because by this point, the employee has already been moved through two axes. Over-branching here risks making the session feel long. The third axis is deliberately lighter — two paths, two reflections — to end with resonance rather than exhaustion.

---

## How the Branching Works

Each axis follows the same architecture:

1. **Open** — indirect framing, emotionally honest options  
2. **Route** — internal decision node, invisible to employee  
3. **Follow-up** — different question per branch, deepens the axis  
4. **Signal tally** — options are tagged; signals accumulate in state  
5. **Reflection** — non-moralistic reframe, references their earlier answer  
6. **Bridge** — transitional statement connecting the axes thematically  

The axes are designed to build: someone who recognises their agency (Axis 1) is naturally primed to ask *what they did with it* (Axis 2). Someone who reflects on what they gave is naturally primed to ask *who they gave it for* (Axis 3). The progression mirrors the psychological literature: internal locus → prosocial orientation → transcendent concern.

---

## Psychological Sources

- Rotter, J.B. (1954). *Social learning and clinical psychology.*  
- Dweck, C. (2006). *Mindset: The New Psychology of Success.*  
- Campbell, W.K., Bonacci, A.M., Shelton, J., Exline, J.J., & Bushman, B.J. (2004). Psychological entitlement: Interpersonal consequences and validation of a self-report measure. *Journal of Personality Assessment, 83*(1).  
- Organ, D.W. (1988). *Organizational Citizenship Behavior: The Good Soldier Syndrome.*  
- Maslow, A.H. (1969). Theory Z. *Journal of Transpersonal Psychology, 1*(2).  
- Batson, C.D. (2011). *Altruism in Humans.*  

---

## What I'd Improve With More Time

1. **Longitudinal state.** Right now each session is independent. With persistence, the tree could notice patterns: "Last Tuesday you also felt stuck waiting — three times in a row. Is there a pattern here?" That's where deterministic tools become powerful.

2. **Finer branching on Axis 2.** The entitlement/contribution axis deserves more follow-up depth — particularly around the "I held back" response on A2_Q_FOLLOW, which could branch into a distinct reflection about discretionary withholding vs genuine capacity limits.

3. **A fourth axis: recovery.** What did the employee do to restore themselves? The psychology of recovery (Sonnentag, 2012) suggests that *how* people detach from work matters as much as what they did during it. A fourth axis asking about evening recovery routines would complete the picture.

4. **Tone testing with real users.** The hardest thing to test without real humans is whether the reflections land as "wise colleague" or "corporate wellness app". That line is narrow, and I'd spend significant iteration on the specific wording of every reflection node.
