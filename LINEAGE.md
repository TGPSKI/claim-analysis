# Lineage

`claim-analysis` descends from
[abductive-triage](https://github.com/TGPSKI/abductive-triage), and is the precursor to
[`friction-report`](https://github.com/TGPSKI/friction-report).

```text
abductive-triage
├── evidence hierarchy (DEFINITIVE > CONFIG > SOCIAL > ANECDOTAL)
├── anti-pattern catalog (AP-1 through AP-6)
├── tier structure (T1 fast path, T2 deep investigation)
│
└── claim-analysis — post-hoc claim table + framework mapping
    │
    └── friction-report — the same signals, read while the record grows
        │
        └── friction-indicator — real-time streaming implementation of friction-report
            ▲
            └── prior art: flow-indicator — micro TUI scoring operator <> agent conversational flow
```
`friction-indicator` and `flow-indicator` are currently unreleased.

## Inherited from abductive-triage

The parent defines the reasoning model. This repo restates it in
`references/triage-framework.md` as a scoring key for a finished record —
every activity given the signal that identifies it in a transcript, and the
evidence bar each verdict requires — rather than linking out, so applying the
skill loads nothing external. Names and meanings stay the parent's; the parent
remains the source of changes to them.

| Inherited | Used for |
|-----------|----------|
| Evidence hierarchy | Assigning each claim an evidence class, and resolving disputes between claims of different classes |
| Anti-pattern catalog (AP-1 … AP-6) | The `Adherence` verdict in the meta-analysis table |
| Tier structure (T1, T2) | Placing each claim in the phase of inquiry it belongs to |

## Added by claim-analysis

abductive-triage runs forward in real-time during an investigation. claim-analysis runs backward
against a record of a finished conversation.

- **Accuracy and distortion as independent axes.** The parent classifies
  evidence; this skill scores claims against established facts and separately
  against how those facts are represented. A true statement can carry a false
  implication, and that combination is the one the parent has no cell for.
- **Per-actor accounting.** Claim counts, self-corrections, persistent
  inaccuracies. An activity an actor never performed is recorded as a zero
  rather than omitted.
- **Venue as a scoring boundary.** A claim's relationship to the evidence
  changes when it travels to a context where the evidence was never posted.
  Cross-posted contexts are scored separately for that reason.

## Relationship to friction-report

`claim-analysis` asks what was true and who represented it faithfully.
`friction-report` asks whether the thread is working, and never rules on
whether a claim was true.

|  | `claim-analysis` | `friction-report` |
|--|------------------|-------------------|
| Needs established facts | Yes — without ground truth it can rank claims against each other but cannot call any of them accurate | No — the record alone is enough |
| Timing | Post-hoc, record complete | During, record still growing |
| Scored unit | The claim | What happens to a claim after contradiction |
| Output | Claim table + framework mapping | One report, one score |
| Aggregates | Per-actor counts, no index | Yes, 0-10 |

## Scope

None of these measures tone, politeness, or emotional valence. They measure
whether participants follow the evidence hierarchy, update hypotheses when
contradicted, and preserve the evidence trail across contexts. A friction score
is a structural metric, not a social one.
