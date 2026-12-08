# Dream-Loop — Nightly Memory Ingestion + Reflection

This directory contains the ralph-knowledge dream-loop: a nightly pipeline
that ingests the last 24 hours of raw activity (Gemma lab logs, git
history, `llm-cli` transcripts, Claude Code sessions), writes them as
`memory_tier=raw` documents, and then synthesizes reflection documents by
clustering accumulated unreflected raw memories + asking the local model to
describe each cluster.

> **Reflection triggering & clustering (GH-1510).** The reflect stage no
> longer clusters a fixed 24h window with `HDBSCAN(min_cluster_size=5)` (which
> produced 0 clusters/day on a thin, diverse stream). It now:
> 1. Considers all **unreflected** raws within `window_days` (default 30) —
>    "unreflected" = not yet listed in any reflection file's `source_ids`
>    (the authoritative, DB-rebuild-proof idempotency ledger). The window is
>    always **at least** `window_days` wide, so a narrow `--since` from a
>    nightly caller auto-widens (no caller change needed).
> 2. **Accumulation-gates** the run: it synthesizes only when there are
>    enough unreflected candidates (`count >= count_trigger` OR cumulative
>    `importance >= importance_trigger`, above a `min_unreflected` floor),
>    deferring quietly otherwise so signal accumulates across quiet nights.
> 3. **Size-dispatches** clustering: LLM-as-clusterer for small batches,
>    `AgglomerativeClustering` (cosine) by default, HDBSCAN only for very
>    large batches. A non-empty batch always yields ≥1 group (degenerate
>    fallback), and lone-session singletons coalesce into one "assorted"
>    reflection rather than flooding the tier.
>
> Every threshold is a knob — see **Reflection tuning** below.

Claude Code sessions are distilled, not dumped: one raw memory per
session, holding the session title, the human prompts (deduplicated,
clipped), and the final assistant outcome. Tool I/O, file contents, and
sub-agent transcripts are never ingested, and secret-shaped tokens are
redacted with the same patterns as `remember-turn.sh`. Configure the
transcript root via `claude_code_projects` in `config.yaml` (default
`~/.claude/projects`); omit the key to disable the source.

The pipeline is three scripts:

- `ingest.py` — pulls raw memories, writes markdown under `memory_tier=raw`.
  Two independent idempotency mechanisms: the filename is a hash of
  `(source, source_id)`, so re-emitting the same memory rewrites its own
  byte-identical file; and a content hash drops memories whose body already
  exists in the raw tier under a *different* source id — including one written
  by an earlier run, read by walking the tree rather than from a sidecar index
  that could drift from it.
- `reflect.py` — clusters raw memories, writes `memory_tier=reflection` synthesis docs.
- `logrotate.sh` — caps `/tmp/dream-loop.out` and `/tmp/dream-loop.err` at 1000 lines each.

On macOS they run nightly at 03:00 via launchd using the template at
`launchd/com.dubiel.dream-loop.plist.template`. The live plist lives in
`~/Library/LaunchAgents/` and is NOT committed; only the template is
in-repo.

## Manual Run

```bash
cd /Users/dubiel/projects/ralph-hero/scripts/dream
uv run ingest.py --since 24h
uv run reflect.py            # candidate window defaults to window_days (30)
uv run reflect.py --dry-run  # preview clusters without LLM calls or writes
./logrotate.sh
```

`reflect.py --since` only *widens* the candidate window; pass e.g.
`--since 180d` for a wider single pass. A narrow value (a nightly caller's
`24h`) auto-widens to `window_days`.

## Tests

```bash
uv run --locked --extra test pytest tests/
```

CI runs the same command on every PR (and push to main) touching
`scripts/dream/**`, via the path-gated `dream-tests` workflow
(`.github/workflows/dream-tests.yml`, GH-2167). The context is advisory by
construction — path-filtered contexts must never be required checks
(GH-2057).

### Mutation testing — the stale `__pycache__` trap

Accepting a unit under this batch's mutation-testing practice means: mutate
the code, confirm the suite reddens, restore the original, confirm the suite
goes green again. On these Python modules the restore step has a false-red
trap — after restoring a mutated `.py`, a stale `__pycache__` can still serve
the **mutant's** compiled bytecode, so the suite stays red while `git status`
reports the tree clean. That reads exactly like the restore didn't take (or
worse, like a real defect that survived). If the suite doesn't go green
immediately after a restore that `git diff` shows as clean, clear the cache
before trusting the red:

```bash
find scripts/dream -name '__pycache__' -exec rm -rf {} + 2>/dev/null
```

This is scoped to Python modules under `scripts/dream/`; the TypeScript, Go
and shell suites elsewhere in this repo have no equivalent cache to go stale.

### Backfill the existing backlog

To seed reflections from the accumulated raw backlog (e.g. after first
enabling the loop, or after the GH-1510 rework), run a one-shot backfill —
it clusters the **entire unreflected** backlog in time buckets, bypassing
the accumulation gate:

```bash
uv run reflect.py --backfill                      # 90-day buckets (default)
uv run reflect.py --backfill --backfill-batch-days 60
```

It is idempotent: every reflection records the raw `source_ids` it consumed,
so a second `--backfill` run skips already-reflected raws and writes nothing.
Requires the local model to be up (it calls the LLM per cluster). Unlike the
nightly windowed pass it also picks up raws with no usable `date` — "everything
unreflected" is backfill's whole contract, and they cluster into a trailing
bucket of their own.

## Reflection tuning

Each knob resolves `env > config.yaml (reflection:) > built-in default`.

| Env var | config.yaml key | Default | Meaning |
|---------|-----------------|---------|---------|
| `RALPH_DREAM_WINDOW_DAYS` | `window_days` | `30` | Candidate look-back (always ≥ this). |
| `RALPH_DREAM_MIN_UNREFLECTED` | `min_unreflected` | `15` | Defer below this many candidates. |
| `RALPH_DREAM_COUNT_TRIGGER` | `count_trigger` | `20` | Fire when candidate count ≥ this. |
| `RALPH_DREAM_IMPORTANCE_TRIGGER` | `importance_trigger` | `40` | Fire when cumulative importance ≥ this. |
| `RALPH_DREAM_CLUSTER_THRESHOLD` | `cluster_threshold` | `0.40` | Agglomerative cosine *distance* threshold. |
| `RALPH_DREAM_ALGO_MIN` | `algo_min` | `30` | N < this → LLM-as-clusterer; ≥ → algorithmic. |
| `RALPH_DREAM_HDBSCAN_MIN` | `hdbscan_min` | `200` | N ≥ this → HDBSCAN density path. |
| `RALPH_DREAM_MIN_CLUSTER_SIZE` | `min_cluster_size` | `2` | HDBSCAN param (large-N path only). |
| `RALPH_DREAM_MIN_SAMPLES` | `min_samples` | `1` | HDBSCAN param (large-N path only). |

`cluster_threshold` was tuned against the live corpus: `0.40` keeps distinct
themes sharp; ≥`0.65` over-merges everything into one giant cluster.

## Install (launchd)

**Recommended:** run `/ralph-knowledge:setup` (or `bash scripts/dream/bootstrap.sh`
directly). The bootstrap script renders the templated plist with your
actual `$HOME` / `$USER`, writes it to `~/Library/LaunchAgents/`, and
loads it via `launchctl` — idempotent on re-run.

**Manual (deprecated; left for reference):** copy the template into the
user LaunchAgents directory and hand-edit the `__HOME__` /
`__PROJECTS_DIR__` / `__USER__` placeholders before loading it:

```bash
cp scripts/dream/launchd/com.dubiel.dream-loop.plist.template \
   ~/Library/LaunchAgents/com.$(whoami).dream-loop.plist
# Hand-edit __HOME__ → $HOME, __PROJECTS_DIR__ → $HOME/projects, __USER__ → $(whoami)
launchctl load ~/Library/LaunchAgents/com.$(whoami).dream-loop.plist
```

To trigger an immediate run (without waiting for 03:00):

```bash
launchctl start com.$(whoami).dream-loop
```

## Verify

After loading, `launchctl list` should show the agent with a PID column
(or `-` when idle) plus the label. The next scheduled fire is surfaced
by launchd; you can confirm the agent is registered via:

```bash
launchctl list | grep dream-loop
```

Expected output (column ordering: PID, last-exit-status, label):

```
-	0	com.dubiel.dream-loop
```

A `-` in the PID column means the agent is registered but not currently
running. The last-exit-status is `0` after a successful run.

## Run state (GH-2112 nightly, GH-2159 weekly)

Nobody reads a launchd exit code, and a pipeline that produced nothing
looked identical to one that had nothing to produce (GH-2110 ran for a
day that way). Two mechanisms make a bad run loud, and **both cadences
now carry them** — the weekly job fires under launchd with nobody
reading its exit code either, so GH-2110 predicted it "will fail
identically".

- **A run-state file** — written on every terminal path, with the
  healthy zeroes and the defect zero as distinct `outcome` values.
- **A standing board alarm** — only the `failed` outcome files one
  GitHub issue via `gh` (title-deduplicated: one open alarm, never one
  per run); with state-guard retired it is not adopted onto the board
  automatically (`board adopt NNN` it). Close it when the
  pipeline writes again.

|  | nightly `reflect.py` | weekly `meta_reflect.py` |
|---|---|---|
| state file | `~/.ralph-hero/dream-state.json` | `~/.ralph-hero/dream-meta-state.json` |
| override | `RALPH_DREAM_STATE_PATH` > config `state_path` | `RALPH_DREAM_META_STATE_PATH` > config `meta_state_path` |
| `mode` | `nightly` / `backfill` | `weekly` |
| counters | `candidates`, `clusters`, `written` | `reflections`, `reflections_fed`, `candidates`, `staged` |
| healthy zeroes | `empty`, `deferred` | `empty`, `deferred`, `suppressed` |
| defect zero | `failed` — clusters attempted, 0 written | `failed` — reflections cleared the gate, 0 candidates synthesized; `failure` names the cause |

Every file carries `run_at`, `mode`, `outcome`, `exit_code`, its
counters, and `reason`. `reflect.py --dry-run` writes nothing.

The state paths and alarm titles are **deliberately distinct**, because
both alarms dedup by exact title: one shared title would let an open
nightly alarm silence every weekly failure, which is the silence this
whole line of work exists to remove. One standing alarm per pipeline.

The weekly cadence has a third healthy zero the nightly does not.
`suppressed` means the model answered and the dedup gates dropped
everything it said — every candidate restated a known axiom, or was
already staged, promoted or rejected. That is a working pipeline over a
backlog that is already known; alarming on it would fire on health and
teach a reader to ignore the alarm. Only a run that cleared the
`min_reflections` gate and got nothing back is `failed` — and since
GH-2300 that branch **names its cause**. The first real alarm (#2300)
listed three likely causes and the actual one, a timeout, was none of
them; the human had to open the log. `synthesize_candidates` now returns
a typed `failure` beside its (empty) list — `timeout`, `unreachable`,
`http-status`, `payload-shape`, `unparseable`, or `model-empty` (a valid
`{"candidates": []}` answer, still `failed` because 47 reflections with
nothing durable in them is a claim worth a human's look) — and the state
file's `failure` + `reason` and the alarm body carry it verbatim.

Honest limit: a run that never fires at all — launchd silent non-fire,
an `ingest &&` short-circuit, a crash before `main()` — writes no state
and files nothing. A stale `run_at` is how that class is detected, by
whoever runs a verify pass.

Both mechanisms live in `dream_health.py`, imported by both scripts.
The rule is one rule; only the copy — path, title, marker, body —
belongs to each cadence.

## Logs

- `~/Library/Logs/ralph-dream-loop.out` — `ingest.py` + `reflect.py` stdout.
- `~/Library/Logs/ralph-dream-loop.err` — stderr (errors, warnings, Gemma fallbacks).
- `~/Library/Logs/ralph-dream-weekly.out` / `.err` — the weekly `meta_reflect.py` pass.

Logs live under `~/Library/Logs/` (persistent across reboots, more
discoverable than `/tmp/`). `logrotate.sh` runs at the end of every
launchd-invoked pipeline and caps each file at the last 1000 lines via
`tail -n 1000` + atomic rename. A single night's run typically produces
well under that; the cap guards against unbounded growth over weeks of
scheduling.

## Uninstall

```bash
launchctl unload ~/Library/LaunchAgents/com.dubiel.dream-loop.plist
rm ~/Library/LaunchAgents/com.dubiel.dream-loop.plist
```

To stop rotating logs but keep the scripts usable manually, simply
remove the `&& ./logrotate.sh` tail from the plist's `ProgramArguments`
bash string and reload.

## Environment Variables

The plist's `EnvironmentVariables` dict sets the minimum launchd needs
to reach Gemma and the knowledge config:

| Variable | Default in plist | Purpose |
|----------|------------------|---------|
| `PATH` | `/usr/local/bin:/opt/homebrew/bin:/usr/bin:/bin` | Homebrew + system binaries for `uv` |
| `RALPH_KNOWLEDGE_CONFIG` | `/Users/dubiel/.ralph/knowledge.config.json` | Roots + ignore globs for scanner |
| `RALPH_LLM_URL` | `http://localhost:12000` | OpenAI-compatible endpoint (the model gate's serving port) |

If Gemma is unreachable at fire time the pipeline fails open (empty
reflections, single warning in stderr) per the shared constraint
"fail-open LLM" from the group plan.

## Weekly meta-reflection → wiki candidates

`meta_reflect.py` is the second cadence (run weekly, not nightly). It distills
recent **reflections** (not raws) into higher-order **wiki candidates** — the
salient cross-cutting patterns worth promoting to the canonical personal-wiki
tier — and stages them at `<wiki_dir>/_candidates.jsonl`:

```bash
uv run meta_reflect.py                         # last 7 days of reflections
uv run meta_reflect.py --window-days 14 --min-reflections 8
```

**Scheduling is the gate's, not ours** (GH-1519). Like the nightly loop, the
weekly cadence is owned by the sibling **model-gate** repo so ralph-hero stays
gate-agnostic: `model-gate/bin/dream-weekly` brings the model up and invokes
this script with the gate-resolved `served_id` as `--model`, and
`launchd/com.dubiel.dream-weekly.plist.template` fires it Sundays 04:00 — after
the nightly `dream-now`, so the week's last reflections are already in the DB.
Passing `--model` explicitly matters: `DEFAULT_LLM_MODEL` here is a hardcoded
name that a differently-loaded gate would 404 on, and fail-open means such a run
stages nothing. Since GH-2159 that run is no longer silent: it records
`outcome: failed` and files the standing weekly alarm (see
[Run state](#run-state-gh-2112-nightly-gh-2159-weekly)), and `main()` exits 1.

It **never writes the wiki tier**. Candidates are staged for the human-gated
`/ralph-knowledge:curate` skill (a sibling of curate's `_rejected.jsonl`),
which reads them as pre-distilled suggestions and still runs each through its
full gate. Idempotent: a candidate already staged (by normalized-axiom hash) is
skipped, so weekly re-runs don't pile up — as is one already **promoted** (an
axiom matching a wiki entry's H1) or **rejected** (a claim in `_rejected.jsonl`),
so a disposition the human already made is not put back in front of them. The
same predicate prunes consumed entries out of `_candidates.jsonl` at the start
of every run, keeping it a queue of pending candidates rather than a log. That
match is exact (whitespace + case only), so a **paraphrase** of a pending or
dispositioned axiom is a fresh hash and used to stage again — two back-to-back
runs over the same 44 reflections restaged one restatement of an already-pending
candidate (measured 2026-08-15), which under the weekly schedule accrued
near-duplicates until someone ran curate. A second gate now sits in front of
staging (GH-1967): the same local model that wrote the candidates is shown the
known axioms — pending first, then promoted, then rejected — and names which
new ones restate a known claim. No embedding space of its own is needed, and a
model too unhealthy to answer is one that synthesized nothing to de-duplicate.
It **fails open** in every direction — an unreachable model, a non-200, an
unparseable verdict, an out-of-range index all keep every candidate — because
dropping a real axiom is unrecoverable while a staged duplicate costs one line
of attention at the human gate that already exists. The comparison set is
capped at `RALPH_META_DEDUP_MAX_EXISTING` (150); truncation drops the least
likely match first and can only stage a duplicate. Honest limit: this is a
model judgment, not a metric — it will miss some restatements and could drop a
candidate it misreads, so curate's human gate remains the backstop. The per-week
ceiling is **enforced, not requested**: the prompt asks the model for at most
N, and `synthesize_candidates` truncates the parsed list to N (warning when it
does) at the single boundary every staging path crosses — so an over-producing
model cannot widen the bound, and since dedup only ever removes more, weekly
growth stays ≤ N. Fail-open: if the local model is
offline it stages nothing. Knobs: `RALPH_META_WINDOW_DAYS` (7),
`RALPH_META_MIN_REFLECTIONS` (5), `RALPH_META_MAX_CANDIDATES` (3),
`RALPH_META_DEDUP_MAX_EXISTING` (150), `RALPH_META_MAX_REFLECTIONS` (60),
`RALPH_META_LLM_TIMEOUT_S` (600).

**The synthesis call is bounded on both sides (GH-2300).** It is ONE
completion over the whole window, so its wall time grows with the week —
and it ran under the nightly's `RALPH_DREAM_LLM_TIMEOUT_S` (180 s, sized
for an 8-member cluster). Measured on qwen3.6-27b: 42 reflections took
111 s, 45 took 119 s, and 47 timed out at 180 s (2026-08-30) — the
budget was at ~65 % on the good weeks, and one busier week crossed it.
Two bounds replace the shared constant: only the newest
`RALPH_META_MAX_REFLECTIONS` (60; `--max-reflections`, 0 = uncapped)
reach the prompt, so the input is a function of the cap rather than of
the week, and the call gets its own `RALPH_META_LLM_TIMEOUT_S` (600;
`--llm-timeout`) sized to that cap. The nightly's knob no longer governs
this script. A capped run records both numbers — `reflections` is the
window, `reflections_fed` is what the model saw — so a run that dropped
the week's oldest 20 never reads like one that saw everything. Honest
limit: the cap drops the OLDEST reflections first, a choice about
recency rather than salience; a week whose durable pattern lives in its
first days is under-served by it, and curate's human gate remains the
backstop.

**Every suppression leaves a record** (GH-2040). Both gates above used to drop
a candidate silently, and `prune_candidates` then deleted the consumed entry —
so a lexical dedup hit and a semantic near-miss were equally invisible, and
neither could be distinguished from a genuine first staging. Each suppressed
axiom is now appended to `<wiki_dir>/_suppressed.jsonl` with `matched` naming
which set it collided with (`staged` / `promoted` / `rejected` / `batch` for a
repeat inside one run / `paraphrase` for the LLM gate) and `seen_count`, the
number of times that axiom has now been suppressed — so re-proposal churn is
readable straight off the file rather than reconstructed. It changes nothing
about what gets staged, and it is **best-effort by construction**: an
unwritable log warns and returns 0 rather than costing a staging run. This is the
hierarchy level that finally seeds the wiki tier and resolves the
reflection→wiki catch-22.

**Paraphrase churn is measured, not remembered** (GH-2259). #1965 defers
embedding-similarity dedup on a trigger nothing counted: curate sessions
"start seeing re-proposed paraphrases of entries already in `wiki/*.md` or
`_rejected.jsonl`". That reasoning is right — a similarity threshold picked
without measured churn silently suppresses distinct axioms — but the trigger
could only fire if a human happened to notice a paraphrase across weekly runs
and remembered the earlier one, so churn and no churn rendered identically and
the deferral could never lift on its own evidence.

`_suppressed.jsonl` is not that measurement, in three ways. It records only
what was **dropped**, so a near-neighbour the paraphrase gate judged distinct
leaves no trace; it carries no similarity and does not name **which** known
axiom the candidate resembles, so there is nothing to calibrate against; and
the gate feeding its `paraphrase` rows fails open, so a week with the local
model offline records nothing while looking exactly like a week with no churn.

Every run now appends to `<wiki_dir>/_near_misses.jsonl`. For each **raw**
synthesized candidate — read before any filter, which is what makes it
provable that a recorded candidate still reaches the paraphrase gate and the
human gate behind it — the nearest known axiom is found and, at or above
`RALPH_META_NEAR_MISS_MIN` (0.3), recorded with the candidate text, the
neighbour it resembles, that neighbour's source, and the similarity. Exact
`_candidate_hash` matches are excluded: those are not this churn, and
`log_suppressions` already has them.

Four properties carry it:

- **It records; it never filters.** Nothing in the pipeline branches on the
  count. Choosing a threshold and suppressing on it is #1965's job and stays
  deferred until this produces the data. `RALPH_META_NEAR_MISS_MIN` is
  deliberately low and over-inclusive because it selects what is *written
  down*, never what is dropped; a value outside `(0, 1]` warns and uses the
  default.
- **Zero is stated, never implied.** Every run writes one `kind: "scan"`
  record even when it finds nothing, so an absent file means *not
  instrumented* and `near_misses: 0` means *ran and found none*. That includes
  the runs that never reach the candidate stream — `empty`, `deferred` and the
  `failed` defect-zero all record a `candidates: 0` scan, because those are the
  common weekly outcomes and without them a quiet month reports NOT
  INSTRUMENTED. The scan also carries `compared_against`, because zero
  near-misses against zero known axioms is arithmetic rather than evidence.
- **A zero from an incomplete corpus is not certified.** `_promoted_titles`
  warns and skips a `*.md` it cannot read, so a candidate matching the skipped
  entry would go uncounted. The scan records `corpus_complete` and names what
  it could not read, and `--near-miss-report` then refuses the "trigger has not
  fired" wording for that window — it says the zero answers nothing either way
  and points at the unreadable entries. The hits it *did* find are still
  recorded; withholding them would lose real evidence. A scan record with no
  flag at all (written before this existed) counts as incomplete, since it
  cannot vouch for its corpus either.
- **A zero from scans that compared nothing is not certified either.** The
  `candidates: 0` scans above prove the instrument *ran*; they cannot prove
  the corpus has no churn, and the first live fire (GH-2283, 2026-08-30: LLM
  timed out, zero candidates, one scan) was exactly that shape. The summary
  counts `evidence_scans` — scans that compared at least one candidate
  against at least one known axiom — and `--near-miss-report` refuses the
  "trigger has not fired" wording until there is one; the same NOT
  CERTIFIABLE reading as the incomplete-corpus case.
- **The metric is named in the record.** `token-jaccard-v1` is lexical bag-of-
  words overlap, deliberately not embedding cosine — an unlabelled `0.42`
  would invite exactly the confusion a #1965 calibration pass must avoid. The
  durable calibration data is the recorded **pairs**; the number is the index
  into them.
- **Best-effort.** An unwritable log warns and returns `None` — **never `0`**,
  which is reserved for "wrote a scan and found nothing" — rather than costing
  a run. `main()` reflects that `None` into `dream-meta-state.json`'s
  `near_misses` field and warns via `dream_health.warn_if_uninstrumented`
  (GH-2283): a third reading, distinct from the file being wholly absent
  (never instrumented, possibly a prior run) and from a real `0` (this run
  ran clean and found nothing). Advisory only — a missing datum never fails
  the weekly run.

Read it with `uv run meta_reflect.py --near-miss-report`, which prints the
accumulated count and exits without running. Curate reads the same file at its
candidate-hunt step. Knob: `RALPH_META_NEAR_MISS_MIN` (0.3).
