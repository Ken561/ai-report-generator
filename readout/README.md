# readout

The reporting discipline that keeps your AI-generated status reports honest.

**Quick start:** copy the `readout/` skill folder into your agent's skills directory, then run `/readout init` inside your AI coding tool. Install paths per tool are below.

---

Every model will happily write you a status report. Skip the guidance and you get the same handful of tells every single time:

- A risk manufactured to fill an empty "needs attention" section
- Usage numbers with no workflow behind them
- Extrapolated time-saved figures nobody can actually defend
- A confident narrative the underlying data doesn't support
- Every period's report reading exactly like the last one, because nothing in the format forces anyone to say what actually changed

Readout is a shared vocabulary for recurring status reporting. One skill, five commands, and a set of reference files that get loaded on every command so the same rules apply whether you're generating, auditing, or comparing.

## What it actually does

It generates a self-contained HTML report from three inputs: a CSV of adoption or usage data, a plain text file of hand-written call-outs, and the previous period's report for comparison. The generation part is the easy part. The reason this exists is everything around it, the audit that catches stale inputs before you generate, the trace that verifies every number came from real source data, and the diff that forces the report to say what actually changed.

The rule underneath all of it: **the skill assembles, a person supplies the judgment.** It will refuse to generate a report if the human-written call-outs are missing, because a report with real numbers and invented narrative is worse than no report at all. It reads as authoritative either way.

## Commands

Every command runs through the single `/readout` skill.

```
/readout init       # Scaffold the folders and config in a new repo
/readout audit      # Check inputs are fresh and complete before you generate
/readout generate   # Produce the report
/readout trace      # Verify every number in a report traces to source data
/readout diff       # Compare this period against last
```

Type `/readout` alone to see the command list.

Most commands accept an optional argument to focus on something specific:

```
/readout audit key-points
/readout trace the metrics section
/readout diff against 2026-07
```

## Reference files

Five domain files, loaded on every command:

| File | What it governs |
| --- | --- |
| [reference/structure.md](readout/reference/structure.md) | Section order, and why it's fixed |
| [reference/data-integrity.md](readout/reference/data-integrity.md) | What a number has to prove before it goes in a report |
| [reference/voice.md](readout/reference/voice.md) | How a report should read, and who it's written for |
| [reference/anti-patterns.md](readout/reference/anti-patterns.md) | The specific tells that make a report untrustworthy |
| [reference/visual.md](readout/reference/visual.md) | HTML and styling constraints for the output |

The anti-patterns file is the one worth reading first. It's the curated list of things that make status reports bad, and most of them are things a model will do enthusiastically unless told not to.

## Install

The skill folder is `readout/`. Copy it into whichever directory your tool watches.

**Claude Code**

```bash
# Project-level, committed and shared with your team
cp -r readout .claude/skills/

# User-level, available across all your projects
cp -r readout ~/.claude/skills/
```

Claude Code picks up changes to `SKILL.md` within the session, no restart needed. If you create the skills directory for the first time mid-session, restart so it starts watching.

**GitHub Copilot**

```bash
cp -r readout .github/skills/
```

Copilot activates the skill once the folder is on the repository's default branch and the folder is trusted. This one is committed, so it's shared by the Copilot CLI and the cloud agent both.

**Cursor**

```bash
# Project-level
cp -r readout .cursor/skills/

# User-level
cp -r readout ~/.cursor/skills/
```

Cursor also reads `.claude/skills/`, so if you've already installed there you may not need a second copy.

**Anything else that reads SKILL.md**

The format is the same everywhere. Copy the `readout/` folder into whatever directory your agent watches, start a new session, and it should appear.

## Where this came from

Anthropic's own skills format is the foundation, this is a SKILL.md skill like any other.

The packaging approach, one skill with a command surface rather than a scatter of separate skills, plus reference files loaded on every command, is borrowed from [pbakaus/impeccable](https://github.com/pbakaus/impeccable), which does the same thing for frontend design. Different domain, same structural idea, and worth crediting directly.

The reporting discipline itself, particularly the rules in `data-integrity.md` about what a number has to prove, comes from running recurring adoption reporting for an enterprise AI enablement program and getting it wrong a few times first.

## License

MIT for code, CC BY-SA 4.0 for documentation.
