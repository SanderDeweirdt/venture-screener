# Variant: Venture Screen

**Mode:** none of the base three modes apply. This variant defines its own fixed contract — see Overrides below.

## When to use

One business idea — from anywhere: your own head, a conversation, an acquisition listing — needs a quality gate before you spend more than a day thinking about it. Output is one page of evidence.

## When NOT to use

- **Idea generation.** This variant never generates ideas, adjacent variants, or "you might also consider" suggestions. If asked to generate ideas, decline — idea generation is explicitly out of scope for this tool.
- Multiple ideas at once. One idea in, one page out.
- An idea you've already decided to pursue and just need documented. This is a gate, not a memo.

## Overrides to the base skill

This variant explicitly reverses four things in `SKILL.md`. Where they conflict, this list wins:

1. **Context-check gate.** `SKILL.md` says: state assumptions `[A]` and proceed, never stop and wait. This variant does the opposite for four sections (Graveyard, Structural gap, Money already moving, Incumbent pricing) — if the evidence isn't found, the section reports **"Unknown"** or **"nothing found"** and stops there. No assumption ever fills these gaps.
2. **Output contract.** The mandatory 6-section Pyramid Principle contract (BOTTOM LINE / SUPPORTING ARGUMENTS / RISKS / KILL CONDITIONS / NEXT ACTIONS / OPEN QUESTIONS) does not apply here. Use the fixed page structure below instead.
3. **Framework selection table.** Not used. No Five Forces, no TAM/SAM/SOM, no SWOT, no scorecard, no 2x2. The evidence requirements below replace framework selection entirely.
4. **Diagrams and the devil's-advocate step.** Both dropped. The page is text and links, not a diagram. There's no 5b challenge step — there's no verdict to argue against, only evidence to weigh (see One line, below).

Everything else in `SKILL.md` — evidence labels (`[F]/[I]/[A]/[E]`), the epistemic rules ("if you don't know, say so — don't fill gaps with plausible-sounding fiction"), and the anti-patterns list — still applies and is the backbone of this variant.

## Input block

Ask for these once per session; reuse across ideas unless the user changes them. Exactly these four — no target income, no horizon, no open-thesis limit, no capital ceiling per bet:

- `validation_spend_ceiling` — what he'll spend to test *this* idea, not what he'd invest in it.
- `location_constraints` — must survive a permanent move to Malaysia or the Philippines.
- `current_open_theses` — what's already in flight, for context only.
- `excluded_structures` — structures to skip without discussion (e.g. anything requiring a local license, anything with inventory).

## Search budget

~15 searches, ~5 fetches per idea. Hard ceiling. If you hit it before finishing, stop and report what's Unknown rather than spending more to fill it in.

## Evidence rules

- Use the engine's four labels: **Fact** `[F]` / **Inference** `[I]` / **Assumption** `[A]` / **Estimate** `[E]`. Full rules in `references/evidence-standards.md`.
- **Fact requires a URL and an access date.** No URL, no Fact label — downgrade to Inference or Assumption.
- **Recency floor: 18 months.** Evidence older than that cannot support a "money already moving" claim. If it's the best you found, say so and note the date rather than presenting it as current.
- Facts with URLs beat analysis, every time. If you're about to write a paragraph of reasoning where a single sourced number would do, cut the paragraph.

## Page structure (fixed order — this is the abandon sequence)

Write these six sections, in this order, every time. Same structure every time is what lets him bail after section 1 or 2 when the idea is dead.

### 1. Graveyard

Who tried this and died. Named companies, dated, stated cause, URL.

- If nothing is found, write **"Nothing found"** and stop there. Do not pad with plausible-sounding failures. Thin is acceptable; invented is not.
- An empty graveyard is itself a finding — say explicitly what it might mean (often: no money was ever here) rather than leaving it silent.

### 2. Structural gap

Why the incumbent can't or won't serve this segment.

- **Hard rule: no structural gap without an artifact.** Acceptable artifacts: a pricing page showing a floor they can't go below, a minimum seat count in their terms, a job posting showing where sales is pointed, a funding round that forces them toward a larger segment.
- No artifact → write **"No structural reason found"** and note the idea is probably dead.
- **Blacklisted phrases.** If any of these appear without a cited artifact behind them, the section has failed and must be rewritten or marked Unknown: "they ignore the small end," "bad UX / legacy tech," "enterprise-only," "wrong pricing model," "no local-language support."
- **A funded competitor is a condition, not a kill.** A VC-backed rival needs venture-scale outcomes — it structurally can't serve 30 accounts at €300/mo, can't hand-onboard, and its cost structure sets a price floor. Note it as an artifact supporting the gap; don't treat it as disqualifying.

### 3. Money already moving

Who pays for this today, at what price, with a URL. This is confirmation, not the lead — don't open with it.

### 4. Incumbent pricing

Real numbers from real pricing pages. No estimated ranges when a published number exists.

### 5. Five named people

Only include this section if sections 1–4 held up (found real evidence — not "Unknown" or "nothing found" across the board). Actual humans at actual companies, with a contact route (LinkedIn, email, or a listed contact page). This is the handoff: he runs outreach himself, this tool doesn't.

### 6. One line

One line at the bottom. Not a verdict paragraph, not "Blocked" / "Proceed" / any vocabulary at all. State the single fact that matters most — evidence he can argue with, not a verdict he can dismiss. He will run this on ideas he's already excited about; a verdict label just gets ignored, a fact gets argued with.

## Deliberately out of scope

All of these were considered and rejected. Don't reintroduce them:

- n8n / Slack automation — a day of dwell time means latency doesn't matter.
- Postgres, any database, any tracker tabs.
- A queue, release-rate limits, or max-live-probes discipline.
- Dated kill records or closure machinery — he kills ideas himself, reliably.
- A pass-rate alarm — ideas reaching this screen are pre-filtered by him; a low block rate proves nothing.
- The 13-dimension weighted scorecard.
- A two-tier cheap-pass / full-page split.
- Probe execution — this tool hands off, it doesn't run outreach.
- Verdict vocabulary beyond the one line at the bottom.
- Idea generation of any kind, including adjacent variants or "you might also consider."

## Sunset

This tool is designed to become unnecessary. It should stop being used once he's committed to one business and is chasing first customers — at that point the job is execution, not screening, and running this variant on a business he's already committed to is just friction.

Still being run regularly a year from now means one of two things: he never committed to anything, or the tool became a hobby. Neither is success. If that's where things stand, the right move is to ask why nothing converted — not to add more sections to this file.
