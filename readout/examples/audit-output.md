# `/readout audit` output

Run before generating, on a repo where the inputs weren't ready.

```
/readout audit
```

---

| Check | Result | Detail |
| --- | --- | --- |
| Key points present | PASS | `data/key-points.txt`, 34 lines |
| Key points current | **FAIL** | Content header reads "July 2026", current period is August 2026 |
| CSV present and parseable | PASS | `data/adoption.csv`, 20 rows, headers valid |
| CSV covers the period | PASS | `last_active` range extends to 2026-08-04 |
| Config exists | PASS | `readout.config.md` present |

---

## Not ready to generate

**Blocking: `data/key-points.txt` is from the previous period.**

The data is current. The call-outs are not.

Generating now would produce a report with August numbers and July narrative,
which is worse than either alone, because the two would appear to corroborate
each other. A reader has no way to see that the judgment and the data are from
different months.

**Resolution:** update `data/key-points.txt` for the current period, then re-run
audit before generating.

---

## A note on why this is a separate command

Audit exists as its own command rather than a check inside `generate` on purpose.
If the check lived inside generate, the natural response to a failure would be to
fix the minimum needed and immediately re-run, which turns a real review step into
a formality.

Separating it means somebody has to look at the result and decide, which is the
only point at which stale call-outs actually get rewritten rather than lightly
edited.
