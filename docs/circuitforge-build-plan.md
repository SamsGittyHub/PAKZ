# CircuitForge — Linux Desktop App Build Plan

> **Audience:** Claude Code. Work through this plan phase by phase. Each task has acceptance criteria and a verification command. Do not start a phase until the previous phase's checks pass.

## 1. What we are building

A Linux desktop app where Claude designs shorter quantum circuits than standard compilers produce, every candidate is **proven equivalent** before it counts, and the winners are run on **real IBM quantum hardware** to measure whether shorter actually means less noise.

Two research questions drive every feature:

1. **Compiler question:** can Claude find circuits with fewer 2-qubit gates / lower depth than Qiskit (opt level 3), tket and BQSKit for known tasks?
2. **Hardware question:** on real chips, does the shorter circuit actually produce higher-fidelity results — and which layouts/qubits perform best?

### Non-goals (v1)
- No circuit drag-and-drop editor (circuits come from benchmarks or Claude, shown read-only).
- No providers other than IBM Quantum + local simulators (Braket/Azure come later, behind the same interface).
- No multi-user / cloud sync.

## 2. Tech stack (decided — do not substitute)

| Concern | Choice | Why |
|---|---|---|
| Language | Python 3.12 | Qiskit ecosystem is Python-native |
| GUI | PySide6 (Qt 6) | Native Linux desktop, one language, mature |
| Plots | matplotlib embedded via `FigureCanvasQTAgg` | Qiskit's circuit/histogram drawers output matplotlib |
| Quantum | `qiskit`, `qiskit-aer`, `qiskit-ibm-runtime` | Circuits, noisy sim, IBM hardware |
| Baselines | `pytket`, `bqskit` | Competing compilers |
| Benchmarks | `mqt.bench` | Standard task circuits |
| Equivalence | `mqt.qcec` + exact unitary compare for ≤10 qubits | Proof that Claude's circuit is correct |
| LLM | `anthropic` Python SDK | Claude API |
| Storage | SQLite via stdlib `sqlite3` + plain dataclasses | Simple, file-based, inspectable |
| Secrets | `keyring` (Secret Service / GNOME Keyring / KWallet) | Never store API keys in plaintext |
| Async work | `QThreadPool` + `QRunnable` workers | Keep the UI responsive |
| Tests | `pytest`, `pytest-qt` | Headless with `QT_QPA_PLATFORM=offscreen` |
| Lint/format | `ruff`, `mypy --strict` on `core/` | |
| Packaging | `uv` for env, PyInstaller → AppImage; Flatpak manifest in Phase 7 | |

## 3. Architecture

```
┌──────────────────────── ui/ (PySide6) ────────────────────────┐
│ MainWindow: sidebar nav + stacked pages                        │
│  Benchmarks │ Optimize │ Hardware │ Experiments │ Settings     │
└───────────────┬───────────────────────────────────────────────┘
                │ signals/slots, workers (QRunnable)
┌───────────────▼──────────────── core/ (no Qt imports) ─────────┐
│ benchmarks.py   load tasks from MQT Bench / QASM files          │
│ baselines.py    run Qiskit O3 / tket / BQSKit on a task         │
│ verify.py       equivalence check (unitary or QCEC)             │
│ score.py        2q-gate count, depth, after routing to backend  │
│ claude_opt.py   Claude proposal loop (propose→verify→score)     │
│ backends.py     list/describe IBM backends + local Aer          │
│ budget.py       IBM minutes ledger + hard limits                │
│ runner.py       submit/poll jobs, interleaved A/B scheduling    │
│ calibration.py  snapshot backend properties at run time         │
│ stats.py        Hellinger fidelity, bootstrap CIs               │
│ store.py        SQLite persistence                              │
└────────────────────────────────────────────────────────────────┘
```

**Rule:** `core/` must never import Qt. Everything in `core/` is testable without a display and usable from a CLI (`python -m circuitforge.cli`).

### Repository layout
```
circuitforge/
  pyproject.toml
  src/circuitforge/
    __main__.py            # launches GUI
    cli.py                 # headless entry point (same core)
    core/  (modules above)
    ui/
      main_window.py
      pages/{benchmarks,optimize,hardware,experiments,settings}.py
      widgets/{circuit_view,histogram_view,log_view}.py
      workers.py
    resources/icons/, circuitforge.desktop
  tests/
    core/ ui/ fixtures/
  packaging/{appimage,flatpak}/
  .github/workflows/ci.yml
```

## 4. Data model (SQLite)

```
tasks(id, name, family, n_qubits, qasm, source)                      -- benchmark circuits
candidates(id, task_id, origin, qasm, created_at)                    -- origin: qiskit_o3|tket|bqskit|claude
verifications(candidate_id, method, equivalent BOOL, detail, ms)
scores(candidate_id, backend, twoq_count, depth, total_gates, layout_json)
claude_sessions(id, task_id, model, effort, prompt_hash, tokens_in, tokens_out, cost_usd)
experiments(id, name, hypothesis TEXT, created_at, preregistered BOOL)
runs(id, experiment_id, candidate_id, backend, shots, job_id, status, submitted_at, finished_at, qpu_seconds)
calibrations(run_id, snapshot_json)                                  -- backend.properties() at run time
results(run_id, counts_json, hellinger_fidelity)
budget_ledger(id, ts, qpu_seconds, note)
```

Migrations: a `schema_version` table + numbered SQL files in `core/migrations/`.

## 5. Claude integration (core/claude_opt.py)

**Before writing this module, load the `claude-api` skill** and follow it for exact SDK usage.

- Model: `claude-opus-5-5` (configurable in Settings). Effort: set explicitly, default `high`.
- Thinking: leave adaptive (omit the param). Do **not** send `budget_tokens` or `thinking: disabled` — both 400 on this model.
- Do **not** use forced `tool_choice` (`any`/`tool`) — it 400s. Get structured output with structured outputs (`output_config.format` / `client.messages.parse`) using this schema:
  ```json
  { "candidates": [ { "qasm": "OPENQASM 3.0; ...", "rationale": "string" } ] }
  ```
- Enable server-side refusal fallback by default (`fallbacks: "default"` with the `server-side-fallback-2026-07-01` beta). Always check `stop_reason` before reading content.
- Use streaming for requests with large `max_tokens`.
- Use prompt caching: the stable system prompt + backend coupling map + gate set go first with `cache_control`; the per-iteration feedback goes last.

### Proposal loop
```
for round in 1..R (default 5):
    send: task circuit, target backend basis gates + coupling map,
          best score so far, previous candidates' verifier/score feedback
    receive: up to K candidates (default 4)
    for each: parse QASM → verify → score
    feed failures back verbatim (parse error / not equivalent / score)
stop early if no improvement for 2 rounds
```
- Every candidate is persisted, including failures (they are data).
- Track tokens and cost per session; show running cost in the UI.
- The API key comes from `keyring`; fall back to SDK default credential resolution (env var / `ant auth login` profile).

## 6. Safety & budget rules (hard requirements)

1. **Nothing reaches real hardware without an explicit confirmation dialog** showing backend, shots, number of circuits, estimated QPU seconds, and remaining monthly budget.
2. `budget.py` refuses submission if estimated usage would exceed the user-set monthly cap (default: 8 of IBM Open Plan's 10 minutes).
3. Only verified-equivalent candidates (or ones explicitly flagged "approximate" with a stated fidelity threshold) may be submitted.
4. Tests must never call IBM or Anthropic for real — use fakes (`qiskit_ibm_runtime.fake_provider` backends, a stub Anthropic client).
5. Secrets never touch disk, logs, or the SQLite file.

## 7. Phases

### Phase 0 — Scaffold (½ day)
- `uv init`, `pyproject.toml` with deps above, `src/` layout, ruff + mypy + pytest config.
- Empty `MainWindow` with sidebar and five placeholder pages; `.desktop` file.
- CI: GitHub Actions on `ubuntu-latest` running ruff, mypy, pytest (offscreen).

**Accept:** `uv run circuitforge` opens a window; `QT_QPA_PLATFORM=offscreen uv run pytest` passes; CI green.

### Phase 1 — Benchmarks, baselines, scoring (2 days)
- `benchmarks.py`: load ~15 tasks from MQT Bench (QFT 3–6q, GHZ, Grover 3–4q, adder, QAOA small, W-state, Deutsch-Jozsa) + import custom `.qasm`.
- `baselines.py`: produce Qiskit O3, tket (`FullPeepholeOptimise` + routing), BQSKit candidates for a chosen fake backend.
- `score.py`: 2q-gate count and depth **after** transpiling to the backend's basis + coupling map (same routing for all origins, so comparison is fair).
- UI **Benchmarks page:** task list → circuit diagram → table of baseline scores.

**Accept:** unit tests show deterministic scores for fixed seeds; Benchmarks page displays all three baselines for every task.

### Phase 2 — Verifier (1 day)
- `verify.py`: ≤10 qubits → `Operator(a).equiv(Operator(b))` (up to global phase); otherwise `mqt.qcec`. Timeout → result `unknown` (never `equivalent`).
- Approximate mode: report process fidelity, accept if ≥ threshold.

**Accept:** tests with known-equivalent, known-wrong, and phase-only-different circuits; a deliberately broken circuit is always rejected.

### Phase 3 — Claude optimizer (2–3 days)
- Implement section 5. Stub client for tests replays recorded responses from `tests/fixtures/claude/`.
- UI **Optimize page:** pick task + backend → "Run Claude" → live log of rounds, candidate table (status, 2q count, depth, Δ vs best baseline), circuit diff view, running token cost, Stop button.

**Accept:** with the stub client the loop runs end-to-end, persists all candidates, stops early correctly; with a real key (manual check) at least one verified candidate is produced for GHZ-4.

### Phase 4 — Noisy simulation triage (1 day)
- Aer simulation with the fake backend's noise model; compute Hellinger fidelity vs ideal for every verified candidate + baselines.
- Pick finalists: top-N by simulated fidelity per task.

**Accept:** Experiments can be created from finalists; noisy-sim fidelities stored and charted.

### Phase 5 — Real hardware runs (2 days)
- `backends.py`: list real IBM backends (queue length, qubits, median 2q error) via `qiskit-ibm-runtime`.
- `runner.py`: submit **interleaved** batches (A,B,A,B… within one Sampler job where possible), poll status in a worker, store counts.
- `calibration.py`: snapshot `backend.properties()` + chosen physical layout for every run.
- `budget.py` + confirmation dialog (section 6).
- UI **Hardware page:** backend cards, budget meter, job queue with live status.

**Accept:** against a fake backend the full submit→poll→store path works in tests; budget refusal path tested; confirmation dialog cannot be bypassed.

### Phase 6 — Analysis & reporting (2 days)
- `stats.py`: Hellinger fidelity, bootstrap 95% CIs (resample shots), paired comparison per task, correlation of 2q-count vs fidelity.
- Experiments must store a **pre-registered hypothesis** before hardware runs (field is locked once runs start).
- UI **Experiments page:** per-task bar chart (ideal / noisy-sim / hardware for each origin with CIs), scatter of 2q-count vs fidelity, calibration drift view.
- Export: CSV of raw counts + calibrations, and a Markdown report summarizing wins **and** losses.

**Accept:** report generated from fixture data matches golden file; CIs verified against a known-distribution test.

### Phase 7 — Packaging & polish (1–2 days)
- PyInstaller one-dir build → AppImage (`packaging/appimage/`), plus Flatpak manifest.
- Settings page: API keys (keyring), model/effort, monthly QPU cap, default shots, theme (follow system light/dark).
- Crash-safe: in-flight job IDs persisted so jobs resume polling after restart.

**Accept:** AppImage launches on a clean Ubuntu 24.04 container; restart mid-job resumes polling.

## 8. Testing strategy
- `core/` ≥ 85% line coverage; every module has unit tests.
- `ui/` smoke tests with `pytest-qt`: each page constructs, primary button triggers its worker, results render.
- Fakes only: `FakeSherbrooke`-style backends, stub Anthropic client, temp SQLite DB per test.
- Run before every commit: `uv run ruff check . && uv run mypy src/circuitforge/core && QT_QPA_PLATFORM=offscreen uv run pytest`.

## 9. Working rules for Claude Code
- One phase per branch/PR; keep PRs reviewable.
- Write the test first for `verify.py`, `score.py`, `budget.py`, `stats.py` — correctness there is the whole point of the project.
- Never weaken the verifier or budget guard to make a test pass.
- If a dependency version conflicts (e.g. BQSKit vs Qiskit), pin and note it in `docs/DECISIONS.md` rather than dropping the baseline.
- Keep `core/` Qt-free; run `grep -r "PySide6" src/circuitforge/core` in CI and fail if it matches.

## 10. Definition of done (v1)
- From a clean install, a user can: pick a benchmark → see baselines → run Claude → see verified shorter candidates (if any) → triage in noisy sim → confirm and run finalists on IBM hardware within budget → get a report with CIs, wins and losses, and exportable raw data.
