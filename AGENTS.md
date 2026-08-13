# claim-analysis — Agent Instructions

[SKILL.md](SKILL.md) is the skill. Read that to *apply* claim-analysis; read
this to *change* it.

The repo is cloned into `~/.agents/skills/`, so an edit to `SKILL.md` changes
agent behavior in every workspace that has it installed, immediately. No build
step, no release gate.


## Working principles

- **SKILL.md is a live routing surface.** It is cloned into
  `~/.agent/skills/` and other agent harness locations. Loaders read the
  frontmatter `description` to decide when to route here; editing it changes
  which requests land in this skill.
- **The tables are the contract.** Every table inside a ```` ```markdown ````
  fence in SKILL.md must exist in `templates/`. Adding a column to one means
  adding it to the other in the same commit; nothing but review catches the
  mismatch.
- **The evidence hierarchy and AP codes are adapted here, not linked.**
  `references/triage-framework.md` restates abductive-triage v2.0 as a scoring
  key for a finished record, so applying the skill loads nothing outside this
  repo. The names and meanings stay the parent's; the evidence bars for each
  verdict are this repo's. The codes appear in two more places — SKILL.md's
  Step 2 table and the meta-analysis template's framework key — so a rename
  touches all three.
- **Accuracy and distortion are independent axes.** Any edit that collapses
  them into one score, or that makes an inaccurate working hypothesis
  automatically a distortion, breaks the skill's central distinction.
- **The skill is domain-neutral.** Worked examples pin it to whatever domain
  they came from and narrow what a loader routes here. Describe the shape of
  a case; do not supply the case.
- **Nothing from a real record lands in this repo.** Template rows stay blank
  or hold `{placeholder}`. A completed analysis names real people and belongs
  wherever the record's owner keeps it. Review is the only control — CI does
  not scan for it.

## Layout

```text
SKILL.md               the skill (frontmatter: name, description, license, metadata)
LINEAGE.md             what is inherited from abductive-triage vs. added here
references/            the Phase 2 scoring key; activity signals and evidence bars
templates/             blank artifacts the skill fills; must match SKILL.md's tables
```
