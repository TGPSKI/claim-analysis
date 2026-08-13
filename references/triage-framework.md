# Triage Framework — Scoring Key

The framework Phase 2 maps claims against, adapted for reading a finished
record. Adapted from abductive-triage v2.0 (GPL-3.0, TGPSKI), which runs
forward during an investigation and instructs the investigator. This file runs
backward and instructs the analyst: for each activity it gives the signal that
identifies it in a transcript, and the evidence that supports or refuses an
adherence verdict.

Nothing outside this repository is needed to apply it.

---

## What the Record Can Support

The analyst sees messages, not work. An actor who verified a path and never
said so is indistinguishable in the record from one who guessed.

| Rule | Consequence |
|------|-------------|
| An activity is credited only when evidenced in the record | A described check counts; an assumed one does not |
| Absence of evidence is a finding, not a gap | Record the zero in the per-actor summary rather than omitting the row |
| Verdicts describe the record, not the actor | "No timeline appears in the thread," not "did not build a timeline" |
| Off-record work invalidates nothing | If an actor cites work done elsewhere, score the citation and its evidence class, not the work |

Anti-patterns are charged against messages, never inferred from silence. A
quiet actor scores no anti-patterns.

---

## Evidence Class

Assign by what backs the claim **in the record at the moment it was made** —
not by whether it later proved true. An ANECDOTAL claim that turned out correct
is still ANECDOTAL; that is the point of the axis, and it is what makes
Phase 1's `Accurate=Yes` on a low-class claim a legible result rather than a
contradiction.

| Class | Backed by | Looks like in a record | Trust |
|-------|-----------|------------------------|-------|
| **DEFINITIVE** | System output — CLI result, log line, API response, timestamp | Pasted output, a screenshot with the command visible, a linked run with an ID | Trustworthy — safe to act on |
| **CONFIG** | Deployment configuration — settings, specs, infrastructure-as-code | A quoted config block, a link to a spec, a named setting and its value | What SHOULD happen, not what did |
| **SOCIAL** | Multiple humans agreeing | "We all know X," three +1s, "the team confirmed" | Hypothesis only — not evidence |
| **ANECDOTAL** | One human's recollection | "I believe," "I think," "last time I checked," "it's always been" | Unreliable — needs verification |
| **N/A** | Nothing factual asserted | Scheduling, tone, process complaints, thanks | Not scored on this axis |

Assignment rules:

- **Class the strongest support actually shown.** "The export failed, I saw the
  log" is ANECDOTAL until the log line appears. A description of evidence is not
  the evidence.
- **A link is DEFINITIVE only if the record shows what it contained.** An
  unquoted link that other actors did not open is ANECDOTAL at the point of use.
- **Class travels with the claim, not the venue.** When a claim is cross-posted
  to a venue where its backing was never pasted, it re-enters as ANECDOTAL or
  SOCIAL there, and is scored again in that venue's group. This is the same
  boundary Phase 1 uses for venue grouping.
- **Agreement does not promote.** Five actors repeating an ANECDOTAL claim
  produce SOCIAL, never CONFIG or DEFINITIVE.
- **Precedence in disputes.** DEFINITIVE > CONFIG > SOCIAL > ANECDOTAL. Human
  consensus is a shared hypothesis. When a SOCIAL claim is held against
  DEFINITIVE evidence already in the record, that is AP-4.

---

## Framework Phase

| Value | Meaning | Assign when |
|-------|---------|-------------|
| **T1** | Fast path — intake and coordinate resolution | The message establishes what was reported, what was checked, or where the system operates |
| **T2** | Deep investigation | The message reasons about cause, sequence, or mechanism |
| **N/A** | Not a framework activity | The message addresses the social dynamic, process, or scheduling |

The ordering rule the tiers encode: **coordinates before cause.** T1 asks
whether the reporter looked in the right place; T2 asks why the system behaved
as it did. In the source methodology, coordinate mismatches — the reporter
checked the wrong path, environment, or identifier — are the largest single
class of root cause, which is why T2 is gated behind a coordinate check rather
than run first.

T2 reasoning that appears before any T1 coordinate check is in the record is
scored `Violated: AP-2`, and `AP-3` as well if the eventual resolution was a
coordinate mismatch.

`N/A` messages are still scored for adherence. That is where the anti-patterns
concentrate — deference, evidence stripping, and repetition after correction
are social moves about a technical subject.

---

## Activity Catalog

The `Framework Activity` column takes one of these twelve values, or `N/A`.

### Tier 1 — Intake and Coordinate Resolution

| Activity | What it is | Signal in the record | Exemplary | Violated |
|----------|-----------|---------------------|-----------|----------|
| **Intake** | Capturing the symptom as reported, separating stated fact from inference | The first report; any message restating the problem | Separates what was observed from what it is assumed to mean | Presents an inference as a quoted fact |
| **Adversarial Review** | Asking what would make an inference wrong, and what missing fact would close the case | "What if it's actually…", "do we know whether…" | Names the single missing fact that would resolve it, and gets it | Elaborates a theory while a decisive fact is still unasked |
| **Resolve Reader** | Establishing what the reporter actually checked | "What command did you run?", a pasted command, "I checked X and saw Y" | Asks for the methodology before theorizing | Substitutes what the system is configured to do for what the reporter did |
| **Resolve System Path** | Establishing where the system actually reads or writes, from configuration | A quoted config, a named path or endpoint with its source | Cites the config rather than recalling it | States the path from memory as if configured |
| **Compare (Gate)** | Putting reporter path and system path side by side | Any message that contrasts the two, explicitly or in effect | Prints both and names the verdict: mismatch or verified | Declares the system broken without ever comparing |
| **Ground Truth** | A non-destructive live read confirming the config-derived conclusion | Pasted current state, a metadata timestamp, a read of both paths | Checks live state before closing | Closes on configuration alone when a live read was available |

### Tier 2 — Investigation

| Activity | What it is | Signal in the record | Exemplary | Violated |
|----------|-----------|---------------------|-----------|----------|
| **Timeline** | A chronological model with a source per event | Ordered timestamps, "this happened before that" with citations | Sources every event; corrects the order when a new timestamp lands | Argues cause from adjacency with no chronology (AP-5) |
| **Hypothesize** | At least two competing explanations, evidence labeled by confidence | "Either X or Y", a hypothesis table, an alternative offered | Offers a competing explanation against their own preferred one | States one cause and treats it as settled |
| **Discriminate** | Naming the cheapest check that eliminates the most hypotheses | "If we check X, that tells us which" | Picks the check that splits the field, and says what each outcome would mean | Proposes an expensive check that distinguishes nothing |
| **Narrow** | Running the check and collapsing the eliminated hypotheses | A result posted, a hypothesis withdrawn | Withdraws their own hypothesis on contradicting evidence | Keeps a hypothesis the posted result eliminated (AP-1) |
| **Contain** | Minimum action to stop damage while preserving evidence | "I've disabled X", "capturing logs before restart" | Preserves evidence before acting; sets an expiry on the stopgap | Restarts or clears the system, destroying the evidence (AP-6) |
| **Artifact** | The durable, portable record of findings and evidence | A doc, ticket, or summary produced from the thread | Writes evidence and eliminated hypotheses into a record that outlives the thread | Leaves the conclusion in chat, or strips evidence from the summary (AP-6) |

**Self-correction** is not an activity. It is a `Narrow` executed against the
actor's own hypothesis, and it is counted separately in the per-actor summary
because it is the clearest signal the process is working.

---

## Adherence

Judge the message against the activity it performs, not against the outcome.

| Verdict | Criteria |
|---------|----------|
| **Exemplary** | Performs the activity and pays a cost for it — withdraws their own position, pastes evidence that weakens their case, asks the question that could close the case against them |
| **Aligned** | Performs the activity as the framework describes |
| **Partial** | Performs the activity incompletely — the right move, the wrong class of evidence, or a step skipped that did not change the result |
| **Violated: AP-N** | Contradicts the framework. Always cite the code |

Being wrong is not a violation. A hypothesis offered, contradicted, and
withdrawn is `Aligned` — that is hypothesis elimination working. What earns a
violation is the process failure: holding the hypothesis after contradiction,
skipping the coordinate check, stripping the evidence.

Adherence and Phase 1's distortion flag are independent. Adherence scores
process; distortion scores representation. A well-run investigation can carry a
distortion, and a badly-run one can be free of them.

---

## Anti-Pattern Catalog

Charge a code only when the record contains what the code requires. The
"minimum evidence" column is the bar.

| Code | Anti-pattern | Signal in the record | Minimum evidence to charge |
|------|-------------|---------------------|---------------------------|
| **AP-1** | Premature convergence | Same hypothesis restated after contradicting evidence | The contradicting evidence appears in the record *before* the restatement, in a venue the actor was present in |
| **AP-2** | Code-diving bias | Deep mechanism analysis before basic assumptions are verified | T2 reasoning with no T1 coordinate check anywhere earlier in the record |
| **AP-3** | Coordinate system blindness | Right value checked at the wrong location, layer, environment, or time window | The record shows both the checked location and the system's actual one, and they differ |
| **AP-4** | Social proof deference | Consensus held against system evidence | A SOCIAL claim maintained after DEFINITIVE or CONFIG evidence contradicting it was posted |
| **AP-5** | Missing timelines | Causal claim with no chronological model | A cause asserted from correlation while the relevant timestamps are absent or unordered |
| **AP-6** | Evidence loss | Evidence stripped, artifact reduced, discussion moved off-record | A summary, cross-post, or redirect that drops evidence present in the source venue |

Distinctions that decide close calls:

- **AP-1 vs. an honest error.** A hypothesis is not premature convergence until
  it is repeated *after* the contradiction is on the record. First statements
  are hypotheses. Repetitions are positions.
- **AP-3 vs. a wrong answer.** A coordinate error is checking the right thing
  in the wrong place. Checking the wrong thing is an ordinary mistake.
- **AP-4 vs. reasonable deference.** Deferring to a colleague when no system
  evidence is present is not AP-4. The charge requires contradicting evidence
  already in the record.
- **AP-6 vs. summarizing.** Compression is not evidence loss. Dropping the
  evidence that decided the question is, and so is moving the exchange to a
  venue where it cannot be cited.

---

## Participant Coordinate Mismatch

The source methodology applies coordinate mismatch to a reporter and a system.
The same shape appears between two actors, and it is the fourth synthesis
question.

Two participants argue past each other while both are right about what they
checked. Signals in a record:

- Each cites evidence the other never disputes, and neither pair matches
- The disagreement survives evidence being posted, because the evidence answers
  different questions
- One is describing a different environment, time window, layer, or identifier
  than the other, and neither has said which
- Agreement arrives the moment someone states a coordinate explicitly

When the record shows this, the friction was structural, not interpersonal, and
the synthesis should say so — including which single unstated coordinate would
have resolved it, and at which timestamp it could have been stated.

---

## Synthesis Inputs

The four closing questions and what answers them:

| Question | Answered from |
|----------|---------------|
| Did the inquiry follow T1 → T2? | The phase column in timestamp order — where T2 entries precede any T1 gate |
| Where did the evidence hierarchy resolve disputed claims? | Timestamps where a DEFINITIVE or CONFIG entry is followed by a withdrawal or a correction |
| Were the anti-patterns the source of the friction? | Whether AP citations cluster at the timestamps where the tone changed |
| Did the friction map to a coordinate mismatch between participants? | The signals above |

---

## Provenance

Adapted from [abductive-triage](https://github.com/TGPSKI/abductive-triage)
v2.0 (GPL-3.0, TGPSKI). The tier structure, activity names, evidence classes,
and the six anti-patterns are the parent's and keep their meaning; a rename
upstream is a change here.

What this adaptation changes: every activity is restated as a signal the
analyst can find in a transcript, with the evidence bar for each verdict.
What it drops: the instructions for running an investigation — workflow
generation, router and phase-file conventions, artifact templates, and the
directives aimed at an investigator who can still go run a check.
