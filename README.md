# loom
A tiny coding harness. A model (Haiku 5.5) works in a throwaway copy of a task repo with four tools: read, write, edit and bash. It cannot declare itself done: when it stops, the harness runs the visible tests. All green ends the run, more passing tests than before takes a snapshot, and a drop or two stalls in a row rolls back to the best snapshot. Every step, tool call, token and dollar goes to `runs/*.jsonl`.

Setup: `uv sync`, then copy `.env.example` to `.env` and fill in `ANTHROPIC_API_KEY` and `LOOM_MODEL`. Tests: `uv run pytest -q`.
One run: `uv run python -m loom run evals/tasks/dau`. Progress goes to stderr, and a single JSON summary line to stdout.
Evals: `uv run python -m evals.run -k 3`. Add `--no-gate` for the A/B, or `--check-solutions` to check the tasks without calling the model. The runner launches loom as a subprocess and grades with hidden tests only after the run ends.

Results on 3 "certified metrics" tasks (dau, net_revenue, d7_retention), k=3: pass@1 = pass@3 = 1.00 both with the gate and without it, at about $0.002 per run.
Why the delta is 0: Haiku finds METRICS.md on its own and gets the definition right on its first stop in all 18 runs, so the gate never has a failure to send back. A gate only helps when first attempts are sometimes wrong, and these tasks are too small for that.

Not built: no Docker (bash runs on the host in a temp dir, so a model could reach outside it), no context compaction (runs are a few steps long), no todo tool, no prompt caching.

## Demo commands
Run these in order from the `loom` folder.

**1. Run loom on the DAU bug** (about 10-15 seconds)
```bash
uv run python -m loom run evals/tasks/dau
```
Look for `gate 1: 4 passed, 0 failed -> green`. The number of steps varies, and an `ERR` line is fine: a tool refused a bad call and the model tried again.

**2. See what the model changed** (`<` is the old code, `>` is the new code)
```bash
diff evals/tasks/dau/repo/analytics/metrics.py "$(ls -td /tmp/loom-ws-* | head -1)/analytics/metrics.py"
```

**3. Show that rollback works**
```bash
uv run pytest -v tests/test_gate.py
```

**Backup, if the API or wifi is down:** a saved run (`runs/` is local only), then the correct fix.
```bash
jq -r 'select(.event=="gate") | "\(.passed) passed, \(.failed) failed -> \(.action)"' runs/20261117-180511-dau-113114.jsonl
```
```bash
diff evals/tasks/dau/repo/analytics/metrics.py evals/tasks/dau/solution/analytics/metrics.py
```
