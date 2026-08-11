---
name: readout
description: Generate, audit, trace, and diff recurring status reports from adoption data and hand-written call-outs. Use when asked to produce a status report, adoption report, monthly readout, progress report, or leader update, or when asked to check whether an existing report's numbers hold up.
license: MIT
---

# readout

A command surface for recurring status reporting. The skill assembles and checks. A person supplies the judgment.

## Load these first, on every command

Read all five reference files before doing anything. They apply to every command, not just `generate`.

- `reference/structure.md`
- `reference/data-integrity.md`
- `reference/voice.md`
- `reference/anti-patterns.md`
- `reference/visual.md`

If a command's output would violate something in `anti-patterns.md`, don't produce it. Say which anti-pattern is in the way and what input would resolve it.

## Commands

Route on what the user asked for. If they type `/readout` alone, list the commands and stop.

---

### `/readout init`

Scaffold a new reporting repo.

Create this structure, without overwriting anything that already exists:

```
data/
  adoption.csv          # the usage or adoption export
  key-points.txt        # hand-written call-outs, one period at a time
reports/                # generated output lands here
readout.config.md       # what this program reports on, and to whom
```

Write `readout.config.md` by asking the user four things and recording the answers:

1. What program or initiative does this report cover
2. Who reads it, and what decision are they making from it
3. What the reporting cadence is
4. Which columns in the CSV are the metrics that actually matter

Don't guess at any of these. The config is what makes every later command specific to their program instead of generic.

---

### `/readout audit`

Check the inputs before anyone generates anything. This is the command that catches a report about to be built on stale data.

Check and report on each:

| Check | Fail condition |
| --- | --- |
| Key points present | `data/key-points.txt` is missing or empty |
| Key points current | The file's content references a prior period, or its modified date predates the current period |
| CSV present and parseable | Missing, malformed, or zero data rows |
| CSV covers the period | Date range in the data doesn't overlap the reporting period |
| Config exists | No `readout.config.md`, meaning nobody has said what this report is for |

Output a short pass or fail per check, then a single verdict: ready to generate, or not ready with the specific blocking item named.

Do not offer to generate the report in the same breath as a failed audit. The point of a separate audit command is that someone can act on the result before committing to output.

---

### `/readout generate`

Produce the report.

**Refuse to run if `data/key-points.txt` is empty or missing.** Say so plainly and stop. A report with real numbers and invented narrative is worse than no report, because it reads as authoritative either way. This is not a soft warning, it's a hard stop.

Otherwise:

1. Read `readout.config.md` for what matters to this program
2. Read `data/key-points.txt` for the human-written call-outs
3. Read `data/adoption.csv` for the numbers
4. If a previous report exists in `reports/`, read the most recent one for period-over-period comparison
5. Follow `reference/structure.md` for section order, `reference/visual.md` for the output format
6. Save to `reports/readout-YYYY-MM-DD.html`

Present the call-outs as the person wrote them. Light formatting only. Do not rewrite someone's judgment into corporate voice, that's the one thing in the report that had to come from a human and it should still sound like one.

---

### `/readout trace`

Verify that every number in a generated report actually came from the source data. Run this before a report goes anywhere that matters.

For each number appearing in the report:

- Locate it in `data/adoption.csv` or in `data/key-points.txt`
- Record which source it came from, and which row or line
- Flag anything that appears in the report but cannot be located in either source

Output a table: the number, where it appears in the report, where it came from in the source, and a pass or fail.

**Any number that cannot be traced is a failure, not a warning.** Report it as such. The most common cause is a figure that got computed or rounded during generation rather than read directly, and that's exactly the class of error this command exists to catch.

If the user names a section, scope the trace to that section only.

---

### `/readout diff`

Compare the current period against the previous one, so the report says what actually changed rather than restating the current state.

1. Read the two most recent reports in `reports/`, or the specific one named in the argument
2. For each metric present in both, compute the change and state the direction
3. Identify call-outs from the prior period that were not resolved or mentioned again, these are the ones most likely to have quietly fallen off
4. Identify milestones or items that appeared in the prior report and are now absent, and say so rather than letting them silently disappear

Output a short comparison. Lead with what moved most, not with the full list in file order.

The unresolved-call-outs check is the useful half of this command. A recurring report where last period's flagged problem simply stops being mentioned is the specific failure this catches.

---

## What this skill will not do

It will not write the call-outs. It will not invent a metric that isn't in the source data. It will not manufacture a risk or a win to make a section feel complete. It will not extrapolate a per-person figure across headcount, see `anti-patterns.md` for why.

If a report would be empty or thin because the period was genuinely quiet, say the period was quiet. That's a real finding.
