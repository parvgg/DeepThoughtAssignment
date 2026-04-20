# Design Rationale — The Daily Reflection Tree

## Why These Questions

The central challenge in designing this tool was not writing questions — it was writing questions that feel like a conversation, not an audit. A tired employee at 7pm will abandon a survey. They might stay with a wise colleague.

### Axis 1: Locus of Control

The opening question — *"How would you describe today in one word?"* — is borrowed from the clinical practice of narrative therapy. It asks the employee to frame the whole day before they've been asked to analyze it. The four options (Productive, Challenging, Mixed, Frustrating) split cleanly into two registers: days that felt cooperative and days that felt resistant. This split drives the first branch.

The follow-up questions were designed around a key insight from Rotter (1954): locus of control is not about optimism — it's about *attribution*. An internal person doesn't believe good things always happen to them; they believe their choices shape outcomes. So the questions don't ask "did things go well?" but "what made them happen?" and "where did you have a choice?". This distinction matters because someone with a fixed external locus will rationalize their way through an optimistic question. They cannot easily rationalize attribution.

Growth Mindset (Dweck, 2006) informed the reflection nodes. The internal reflection doesn't say "good job" — it names the *habit* of looking for agency. The external reflection doesn't shame; it plants a seed ("somewhere in today, you made a call") without demanding the employee agree.

### Axis 2: Orientation

The entitlement literature (Campbell et al., 2004) is striking on one point: people with high entitlement scores don't perceive themselves as entitled. They perceive themselves as *correctly assessing their worth*. This means questions that directly probe entitlement will fail — the entitled person will simply disagree and move on.

The design solution: ask about *behavior* before asking about *belief*. The opening question ("Think about one interaction…") captures what the employee actually did. The follow-up then probes motivation (contribution path) or duration (entitlement path). Only the closing question ("What does work owe you?") asks about belief — and by then, the employee has already anchored on their behavior, making the belief question harder to deflect.

The Organizational Citizenship Behavior framework (Organ, 1988) shaped the "contribution" options: helping outside one's job description, volunteering without being asked. These are OCB's hallmarks. Options were written to be *honest* — "I hoped it would be noticed" is a contribution option with an entitlement edge, acknowledging that contribution and ego are not mutually exclusive.

### Axis 3: Radius of Concern

Maslow's 1969 self-transcendence paper is underread. His argument: self-actualization alone is insufficient for peak mental health. The highest-functioning humans orient *beyond* themselves. Batson's (2011) perspective-taking research gives this operational form: it's not enough to *feel* for others (sympathy); you need to *model* their experience (empathy-as-understanding).

The radius axis uses a spatial metaphor — *who comes to mind?* — because perspective-taking is cognitively spatial. The options literally expand in scope: just me → my team → a specific colleague → the end user. This is not subtle, but in a 5-minute reflection tool, some scaffolding helps employees notice the difference between narrow and wide focus.

The final question ("Did you act on that awareness?") is the most important in the axis. Awareness without action is where well-meaning employees stall. The question names the gap without judgment.

---

## How the Branching Was Designed

The tree has two structural commitments:

**1. Branch on behavior, converge on reflection.** Questions branch based on what the employee said they did (or felt). Reflections converge — both the internal and external path eventually reach the same bridge to Axis 2. This prevents the tree from becoming a morality tale where "good" answers get rewarded and "bad" answers get lectured.

**2. The axes are connected, not parallel.** The bridge nodes are not just transitions — they're micro-reframes. "Now let's shift from how you handled things — to what you gave." This sentence links agency (Axis 1) to generosity (Axis 2). The second bridge ("Now let's widen the lens — who else was in your day?") links contribution (Axis 2) to perspective (Axis 3). A tree that asked all three axes independently would feel like a survey. These connectors make it a conversation.

**Trade-off made:** The tree currently has one main branch per axis (two forks). A richer version would branch on motivation within the contribution path and on the *type* of external locus (circumstantial vs. interpersonal) within the victim path. This was cut to keep the session under 5 minutes and the tree readable.

---

## State and Signal Design

State accumulates through `signal` tags on nodes — `axis1:internal`, `axis2:contribution`, etc. The `getDominant()` function compares tallies per axis and returns the leading pole. This drives two things: axis indicator UI (the colored dots), and the summary key (e.g., `internal_contribution_altrocentric`).

Eight summary templates cover all combinations of the three axes. They were written to be specific enough to feel personalized (they reference the combination directly) but general enough to be honest (they don't overclaim what a 5-minute tree can know about someone).

---

## What I'd Improve with More Time

1. **A fourth node type: `prompt`** — a short, open-ended journaling invitation at the very end. Not analyzed by the tree; just offered. "One sentence about tomorrow." The tree can't act on free text, but the human can.

2. **Session history across days.** If the tree stored the dominant pole per axis per day, it could surface patterns: "Three of the last five days you've leaned external on Axis 1. What's been happening?" This would require a backend but would transform the tool from reflection to genuine longitudinal insight.

3. **Richer branching on Axis 2.** The motivation sub-question ("what was driving it?") currently routes both paths to the same closing question. With more time, the "I hoped it would be noticed" response would open a dedicated branch about contribution-under-expectation — a psychologically distinct space from genuine entitlement.

4. **Tone testing with real users.** Every reflection node was written to avoid moralizing, but whether it succeeds is an empirical question. I would run the tree with 5–10 people across different personality types and revise any reflection that made someone feel judged.

---

*Sources: Rotter, J.B. (1954). Social Learning and Clinical Psychology. Dweck, C. (2006). Mindset: The New Psychology of Success. Organ, D.W. (1988). Organizational Citizenship Behavior. Campbell, W.K., Bonacci, A.M., Shelton, J., Exline, J.J., & Bushman, B.J. (2004). Psychological Entitlement. Maslow, A. (1969). The Farther Reaches of Human Nature. Batson, C.D. (2011). Altruism in Humans.*
