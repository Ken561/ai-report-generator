# Examples

Real output from running the commands against the sample data in `data/`.

| File | What it shows |
| --- | --- |
| [readout-2026-08-05.html](readout-2026-08-05.html) | A generated report. Open it in a browser |
| [trace-output.md](trace-output.md) | `/readout trace` catching a number that didn't come from the source |
| [audit-output.md](audit-output.md) | `/readout audit` blocking a generate on stale inputs |

The trace example is the one worth reading. It shows the command doing the
thing it exists for, catching a figure that sounded right and wasn't.
