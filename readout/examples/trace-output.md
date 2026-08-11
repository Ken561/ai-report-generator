# `/readout trace` output

Run against a draft where one figure was computed during generation rather
than read from the source. This is the failure mode the command exists for.

```
/readout trace
```

---

**Report:** `reports/readout-2026-08-05.html`
**Source:** `data/adoption.csv` (20 rows), `data/key-points.txt`

| Figure in report | Where it appears | Source | Result |
| --- | --- | --- | --- |
| 5 of 5 | Platform, activated | adoption.csv, 5 rows business_unit=Platform, all with first_use | PASS |
| 3 of 4 | Payments, activated | adoption.csv, 4 rows, 3 with first_use | PASS |
| 3 of 4 | Risk, activated | adoption.csv, 4 rows, 3 with first_use | PASS |
| 3 of 4 | Servicing, activated | adoption.csv, 4 rows, 3 with first_use | PASS |
| 3 of 3 | Identity, activated | adoption.csv, 3 rows, all with first_use | PASS |
| 7.4 | Platform, avg active weeks | adoption.csv, mean of active_weeks_q3 for Platform | PASS |
| 9.0 | Payments, avg active weeks | adoption.csv, mean of active_weeks_q3 for Payments | PASS |
| 6.2 | Risk, avg active weeks | adoption.csv, mean of active_weeks_q3 for Risk | PASS |
| 4.2 | Servicing, avg active weeks | adoption.csv, mean of active_weeks_q3 for Servicing | PASS |
| 3.3 | Identity, avg active weeks | adoption.csv, mean of active_weeks_q3 for Identity | PASS |
| 6 | Agent, user count | adoption.csv, primary_surface=agent | PASS |
| 6 | Chat, user count | adoption.csv, primary_surface=chat | PASS |
| 5 | Completions only, user count | adoption.csv, primary_surface=completions | PASS |
| 3 | None, user count | adoption.csv, primary_surface=none | PASS |
| 3 | Unactivated seats, in call-outs | key-points.txt, and corroborated by adoption.csv | PASS |
| **85%** | **"overall activation rate" in summary** | **not present in either source** | **FAIL** |

---

## 1 failure

**`85%` in the "what changed" section cannot be traced.**

The figure is arithmetically correct, 17 activated out of 20 seats is 85%. But it
does not appear in `adoption.csv`, and nothing in `key-points.txt` frames activation
as a percentage.

This is the exact class of error trace exists to catch. The number was computed
during generation, presented with the same authority as the measured figures beside
it, and reads as though it came from the data.

**Why it matters here specifically:** a percentage invites comparison against a
target nobody set. The source data tracks activation as counts per business unit,
deliberately, because three unactivated seats concentrated in one team is a very
different situation from three spread across five teams. Rolling it into a single
org-wide percentage loses exactly the distinction the call-outs are about.

**Resolution options:**

1. Remove the figure, the per-unit counts already carry it
2. Move it into `key-points.txt` as a human-stated framing, at which point it is
   attributable to a person rather than presented as measured data
3. Add activation rate as a real computed column in the source, with the
   computation documented, so it becomes traceable

Option 1 was taken. The published report states the shift in surface usage
instead, which is what the period was actually about.
