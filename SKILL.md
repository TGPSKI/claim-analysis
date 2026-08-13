---
name: claim-analysis
description: "Analyze claims in any conversational record (chat thread, email chain, meeting notes, transcript, review comments) for factual accuracy and distortion patterns. Produces a structured claim analysis table with accuracy verdicts, distortion flags, and evidence classifications, plus a meta-analysis mapping participant process against the triage framework. Use when asked to review a thread for accuracy, analyze claims, detect distortion, audit an inquiry, or produce an after-action analysis of a multi-party exchange."
license: GPL-3.0
metadata:
  author: TGPSKI
  version: "1.0"
---

# Claim Analysis

Structured post-hoc analysis of claims made in a multi-party record. The
subject matter is unconstrained — an outage thread, a design dispute, a
procurement decision, a review cycle. What the record must supply is claims
that can be checked against something.

Produces two artifacts:

1. **Claim Analysis Table** — every scrutinizable claim with accuracy verdict,
   distortion flag, and analysis
2. **Meta-Analysis Table** — the same claims mapped against the triage
   framework, evaluating each participant's reasoning process

## Framework Reference

Phase 2 maps claims against the triage framework.
[references/triage-framework.md](references/triage-framework.md) is the scoring
key: tier structure, evidence classes, the twelve activities with the signal
that identifies each in a transcript, the adherence rubric, and the evidence bar
each anti-pattern charge requires. Read it before Phase 2. Nothing outside this
repository is required.

---

## When to Use

- After a multi-party exchange that involved friction or disputed findings
- When reviewing a record for factual accuracy before escalation or documentation
- When producing an after-action review that needs to distinguish evidence from opinion
- When the user says "analyze this thread," "check these claims," or "who was right"

## Input

Two things are required:

| Input | Requirement |
|-------|-------------|
| **The record** | Conversational text with timestamps and attributable actors. Any format that preserves who said what, when. |
| **Established facts** | What is known to be true, each with its source. Without these the analysis can rank claims against each other but cannot call any of them accurate. |

If the user supplies a record without established facts, ask for them, or
derive them from the record where the evidence is self-contained (quoted
system output, attached documents, cited records) and state which facts were
derived rather than given.

---

## Phase 1: Claim Analysis

### Step 1: Extract Claims

Read the full record chronologically. For each actor, extract every claim that
is scrutinizable — assertions about what happened, what caused it, who is
responsible, what process applies, or how another actor's contribution should
be characterized.

Skip purely social messages (greetings, thanks, reactions) unless they contain
a factual assertion.

### Step 2: Classify Each Claim

For each claim, determine:

| Column | Values | Determination |
|--------|--------|---------------|
| **Accurate** | Yes / Partial / No | Does the claim match the established facts? |
| **Distortion** | Yes / No | Does the claim misrepresent evidence, reframe contributions, or attribute false causation? |

**Accuracy and distortion are independent axes:**

| Accurate | Distortion | Pattern |
|----------|------------|---------|
| Yes | No | Matches the evidence and represents it as it stands |
| Yes | Yes | A true statement carrying a false implication — the fact checks out, the inference it invites does not |
| Partial | No | Incomplete or imprecise, without misdirection |
| Partial | Yes | True elements recombined so responsibility or credit shifts |
| No | No | Honest error — a working hypothesis, corrected when contradicted |
| No | Yes | Contradicted by evidence and restated anyway |

**Key distinction:** An inaccurate claim is not a distortion if it is a working
hypothesis that gets self-corrected. A distortion is a claim that misrepresents
evidence, persists after correction, or reframes another actor's contribution.

### Step 3: Produce the Table

Group by venue — each distinct place the conversation happened, in the order
it happened. Cross-posted contexts are separate groups, because a claim's
relationship to the evidence changes when it travels to a venue where the
evidence was never posted.

```markdown
| Timestamp | Actor | Claim | Accurate | Distortion | Analysis |
|-----------|-------|-------|----------|------------|----------|
```

**Analysis column**: 1-2 sentences. State what the evidence shows and why the
accuracy/distortion verdict was reached. Cite the specific timestamp or source
when the claim contradicts an established fact.

### Step 4: Summary Statistics

Produce per-actor summary:

```markdown
| Actor | Total Claims | Accurate | Partial | Inaccurate | Distortions |
|-------|-------------|----------|---------|------------|-------------|
```

Separately note:

- **Self-corrections**: claims an actor corrected with evidence (indicates healthy process)
- **Persistent inaccuracies**: claims repeated after correction (indicates distortion pattern)

---

## Phase 2: Meta-Analysis (Framework Mapping)

### Step 1: Map Claims to Framework

Reprocess the same claims, now evaluating each against the framework in
[references/triage-framework.md](references/triage-framework.md):

```markdown
| Timestamp | Actor | Claim / Action | Framework Phase | Framework Activity | Evidence Class | Adherence | Meta-Analysis |
|-----------|-------|---------------|-----------------|-------------------|---------------|-----------|---------------|
```

**Column definitions:**

| Column | Values | Source |
|--------|--------|--------|
| Framework Phase | T1 (Tier 1) / T2 (Tier 2) / N/A | Which tier the claim belongs to |
| Framework Activity | Intake, Adversarial Review, Resolve Reader, Resolve System Path, Compare (Gate), Ground Truth, Timeline, Hypothesize, Discriminate, Narrow, Contain, Artifact | The specific activity within the tier |
| Evidence Class | DEFINITIVE / CONFIG / SOCIAL / ANECDOTAL / N/A | From the evidence hierarchy |
| Adherence | Aligned / Partial / Exemplary / Violated: AP-N | How well the claim follows the framework |

Not every message is a framework activity. Messages that address the social
dynamic rather than the subject take `N/A` for phase and activity — they are
still scored for adherence, because that is where the anti-patterns surface.

### Step 2: Anti-Pattern Detection

For each `Violated` adherence rating, cite the specific anti-pattern:

| Code | Anti-Pattern | Signal |
|------|-------------|--------|
| AP-1 | Premature convergence | Same hypothesis repeated after contradicting evidence |
| AP-2 | Code-diving bias | Deep detail analysis before assumptions verified |
| AP-3 | Coordinate system blindness | Right value checked at wrong location/layer |
| AP-4 | Social proof deference | SOCIAL claims held against DEFINITIVE evidence |
| AP-5 | Missing timelines | Hypothesis without chronological model |
| AP-6 | Evidence loss | Evidence stripped, artifact reduced, off-record redirect |

Charge a code only when the record meets the evidence bar for it in
[references/triage-framework.md](references/triage-framework.md). Being wrong is
not a violation — a hypothesis contradicted and withdrawn is the process
working.

### Step 3: Per-Actor Adherence Summary

For each actor, produce:

```markdown
| Framework Activity | Instances | Adherence | Notes |
|-------------------|-----------|-----------|-------|
```

Include:

- Count of self-corrections (indicates hypothesis-elimination process working)
- Count of anti-patterns exhibited with instance citations
- Whether the actor followed the Tier 1 → Tier 2 progression

An activity an actor never performed is itself a finding. Record the zero
rather than omitting the row.

### Step 4: Synthesis

Write a closing paragraph that connects the process to the framework.
Specifically address:

1. Did the inquiry follow the two-tier progression?
2. Where did the evidence hierarchy resolve disputed claims?
3. Were the anti-patterns the source of interpersonal friction?
4. Did the friction map to a coordinate mismatch between participants?

---

## Output

Two artifacts:

1. **Claim Analysis** — `{slug}-claim-analysis.md`
   - Claim table grouped by venue
   - Summary statistics per actor
   - Self-correction vs persistent inaccuracy breakdown

2. **Meta-Analysis** — `{slug}-meta-analysis.md`
   - Same claims mapped to the triage framework
   - Per-actor adherence summary
   - Anti-pattern detection with citations
   - Synthesis connecting process to outcome

Both artifacts should be portable — readable without the original record, with
enough context in each row to understand the claim and its verdict.

---

## Principles

- **Fair attribution**: Include every actor's inaccurate claims, including
  those of whoever commissioned the analysis. Self-correction is not a flaw —
  it is the framework working.
- **Evidence over sympathy**: Verdicts follow what the evidence shows, not who
  is sympathetic. If the evidence supports the claim, it is accurate regardless
  of who made it.
- **Distortion requires pattern**: A single inaccurate claim is not a
  distortion. A distortion misrepresents evidence, persists after correction,
  or systematically reframes another actor's contribution.
- **Structural, not social**: This measures whether claims track evidence. It
  does not measure tone, intent, or good faith. Where a verdict would require
  reading intent, report the claim and the contradicting evidence and stop.
- **Tables over prose**: Conditional reasoning belongs in tables. The analysis
  column carries the verdict rationale, not narrative.

---

## References

- [references/triage-framework.md](references/triage-framework.md) — evidence hierarchy, anti-pattern catalog, tier structure
- [templates/claim-analysis.md](templates/claim-analysis.md) — blank template for claim analysis table
- [templates/meta-analysis.md](templates/meta-analysis.md) — blank template for meta-analysis table
