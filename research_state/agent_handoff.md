# Research handoff — Markov process validation cycle

**Current verified state (2026-12-20T15:58:27Z, HEAD `7ad865db`, branch `main` tracking `origin/main`, working tree clean at verification start; this refresh written in place at HEAD `7ad865db`, advancing from `51cb8ca2`): `NO_NEW_INFORMATION`.**

This session's stop-respecting re-verification at HEAD `b2dffd1e` (2026-12-20T15:48:30Z; controller-bookkeeping commit touching only `research_state/agent_handoff.md`, 1 insertion/1 deletion, advancing from `33b4058a`) returned identical results: reason/protocol hashes match, five guard refusals EXIT:2/EXIT:1 as expected, 19 tests passed EXIT:0, protected files unchanged, `data/` absent, research-content diff empty vs `ea225091`. Logs are `guard_noargs.log`, `guard_badflag.log`, `guard_no_hash.log`, `guard_bad_hash.log`, `guard_good_hash_no_data.log`, and `tests.log` in `/home/runner/work/_temp/kilo-tmp/reverify_out/`.

The prior refresh was committed by the controller as HEAD `b2dffd1e` (2026-12-20T15:07:32Z), touching only this handoff, advancing from `33b4058a`. This session re-verified at HEAD `7ad865db` (2026-12-20T15:58:27Z) with identical results; logs are `guard_noargs.log`, `guard_badflag.log`, `guard_no_hash.log`, `guard_bad_hash.log`, `guard_good_hash_no_data.log`, and `tests.log` in `/home/runner/work/_temp/kilo-tmp/reverify_out/`.

The prior handoff text referenced HEAD `732c742a` (2026-12-20T10:55:06Z), an earlier controller-bookkeeping commit. The prior refresh targeted HEAD `f6d27d14` (2026-12-20T10:57:22Z); that content is now committed as `f6d27d14`. Code/research content remains at prior verified HEAD `ea225091`.

## Mission

Determine whether Markov-process-based representations can produce a statistically robust, executable-after-costs predictive edge in liquid cryptocurrency markets. Research-only; no approved live-trading or deployment path.

## Durable task

The durable task is: "Read the prior agent task from the durable handoff and complete it. Then update the handoff and write a clear initial task message for the next agent."

It is complete as a stop-respecting re-verification. The prior session re-verified at HEAD `07c62a77` (2026-12-20T14:49:21Z) with identical results and refreshed this handoff in place. This session re-verified at `7ad865db` (2026-12-20T15:58:27Z) with identical results and refreshed this handoff in place at HEAD `7ad865db`. The underlying research cycle was completed 2026-12-19T23:09:41Z at HEAD `f054db10` (NO_NEW_INFORMATION) and re-verified identically at many subsequent controller-bookkeeping HEADs; every commit from `f054db10` to `d5d045b6` touches only `research_state/agent_handoff.md` and/or `research_state/workflow_run_diagnostics.jsonl`. No autonomous research, no holdout execution/tuning, no protected-file edits, no commits/pushes. Result: **NO_NEW_INFORMATION**.

The research decision is recorded in `research/final_decision_report.md` and `AGENT_STOP`: the validation-only cycle is complete; H1–H5 groundwork for C1/HMM and C2/HOM (1h BTCUSDT) was evaluated with forecast validation, economic dry-run, and robustness checks (period Q1/Q2, ETHUSDT asset, negative controls). Evidence does not support a net-after-cost predictive edge: the economic dry-run produced zero trades (forecast means well below cost thresholds); C2/HOM shows weak/negative signal vs white noise on CRPS and no log-score edge vs white noise; C1/HMM log-score edge is not consistently robust (no significant edge vs EWMA on log score; EWMA better on CRPS; period/asset instability); negative controls confirm limited/fragile skill. Decision: RESEARCH_MORE only with materially different model families/state representations or cost/decision assumptions; the locked holdout was not executed and is not authorized in-session.

## Verification evidence (current refresh at 2026-12-20T15:58:27Z, HEAD `7ad865db`)

| Check | Result |
| --- | --- |
| `AGENT_STOP` | Present. Reason-text sha256 `4ae222a6d1b3bec910f80bbda34a7124c275ef453e69ecb772579b08982947f7`; whole-file sha256 `8cd582d3d0bd58f5c54b06fade11b0ccf772d117cc9b7764c7fae43527e9af1c`. |
| Protocol hash | `50aa8a4feff29de41a03c0d63e998d6b15f12ccd979825800d02c7dbe4166062` via `sha256sum research/specifications/holdout_evaluation_protocol.md` and `PYTHONPATH=. <venv>/bin/python -m src.holdout_runner --print-protocol-hash` (EXIT:0). |
| Git | `main` tracks `origin/main`; HEAD `7ad865db` (2026-12-20T15:58:27Z) is a controller-bookkeeping commit touching only `research_state/agent_handoff.md` (9 insertions, 9 deletions), advancing from `51cb8ca2`. `git diff ea225091 HEAD -- . ':!research_state/agent_handoff.md' ':!research_state/workflow_run_diagnostics.jsonl'` is empty; protected-file diff is empty; `data/` is absent; working tree clean at verification start, with this handoff refresh written in place at `7ad865db` (uncommitted pending the controller checkpoint). |
| Holdout guard (observed) | Five variants re-run this session with real exit codes: no args EXIT:2; unrecognized flag EXIT:2; `--execute-holdout` without hash EXIT:2; `--execute-holdout --protocol-hash deadbeef` EXIT:2; good hash + missing `data/` EXIT:1 (`FileNotFoundError: features data not found .../data/processed/features.parquet`; holdout not executed). Logs `guard_noargs.log` ... `guard_good_hash_no_data.log`. |
| Venv | `/home/runner/work/_temp/kilo-tmp/qmp-venv` present and functional (Python 3.12.3). All checks re-run with this venv and passed. |
| Tests | `PYTHONPATH=. <venv>/bin/python -m pytest tests/test_holdout_runner.py tests/test_holdout_runner_t5c.py -q` -> **19 passed EXIT:0**; log `/home/runner/work/_temp/kilo-tmp/reverify_out/tests.log`. |
| Key artifacts | Present: `AGENT_STOP`, `research/final_decision_report.md`, `research/forecasts/cross_family_validation_comparison.md`, `src/holdout_runner.py`, `research/specifications/holdout_evaluation_protocol.md`, `research/specifications/holdout_evaluation_manifest_template.json`, `research_state/prompt_evolution.md`. |
| Prompt-evolution ledger | `research_state/prompt_evolution.md` -- PE-001 and PE-002 pending human review; none accepted. |
| Protected diff / data / env | `AGENTS.md`, `MARKOV_RESEARCH_PROMPT.md`, `.github/workflows/*` unchanged vs `ea225091`; `data/` absent; scratch venv present/functional. |
| Verification summary | All checks pass at HEAD `7ad865db` (2026-12-20T15:58:27Z). NO_NEW_INFORMATION. No autonomous research, no holdout execution/tuning, no protected-file edits, no commits/pushes. |

## Holdout enforcement

Protocol hash unchanged; default refusal plus required `--execute-holdout` and matching `--protocol-hash`. The holdout was **not** executed or tuned.

## Initial task message for the next agent (copy-paste ready)

> **Your task — re-verify before doing anything else.**
> Current HEAD at the time of writing is `7ad865db` at 2026-12-20T15:58:27Z (controller-bookkeeping; only `research_state/agent_handoff.md`, advancing from `51cb8ca2`). The durable task above is complete / `NO_NEW_INFORMATION` as of this refresh. Controller commits may land before you act, so recheck HEAD and the working tree immediately before doing anything else.
>
> 1. Confirm `AGENT_STOP` still exists and its reason sha256 is still `4ae222a6d1b3bec910f80bbda34a7124c275ef453e69ecb772579b08982947f7` (whole-file `8cd582d3d0bd58f5c54b06fade11b0ccf772d117cc9b7764c7fae43527e9af1c`). If it is gone or changed, stop and report; do not resume autonomous research without explicit authorization.
> 2. Read `AGENTS.md`, `MARKOV_RESEARCH_PROMPT.md`, and this handoff; note HEAD (`origin/main`) and any working-tree changes. Treat this handoff refresh as controller-bookkeeping unless it contains a content change.
> 3. If HEAD advanced, confirm the new commit touches only controller-bookkeeping paths (`research_state/agent_handoff.md`, `research_state/workflow_run_diagnostics.jsonl`) and that `git diff ea225091 HEAD -- . ':!research_state/agent_handoff.md' ':!research_state/workflow_run_diagnostics.jsonl'` is empty. Prior verified research HEAD: `ea225091`.
> 4. Confirm the protocol hash: `sha256sum research/specifications/holdout_evaluation_protocol.md` must equal `50aa8a4feff29de41a03c0d63e998d6b15f12ccd979825800d02c7dbe4166062`, and `PYTHONPATH=. <venv>/bin/python -m src.holdout_runner --print-protocol-hash` must print the same value (EXIT:0).
> 5. If the scratch venv is missing or non-functional, rebuild it first (`python3 -m venv <path> && <path>/bin/pip install -q -r requirements.txt`, pip EXIT:0); then re-run all checks with the rebuilt venv. Never report stale numbers or a rebuilt venv as passing without re-running the checks.
> 6. Re-run the five guard refusals and the 19 tests with the scratch venv, capturing real exit codes (not `tail`'s) and writing logs outside the repo (`/home/runner/work/_temp/kilo-tmp/reverify_out/`). Expected: no-args/unrecognized flag/`--execute-holdout` without hash/bad-hash EXIT:2; good hash + missing `data/` EXIT:1; 19 passed EXIT:0. This refresh's logs are `guard_noargs.log`, `guard_badflag.log`, `guard_no_hash.log`, `guard_bad_hash.log`, `guard_good_hash_no_data.log` and `tests.log`.
> 7. If all checks pass and HEAD is unchanged or controller-bookkeeping-only, refresh this handoff in place as `NO_NEW_INFORMATION` and stop. If a content HEAD, protocol change, authorized scope change, or guard/test regression appears, record it explicitly and take only the bounded action it justifies.
>
> **What you must NOT do while `AGENT_STOP` exists:** run autonomous research; execute, tune, or probe the locked holdout; edit `AGENTS.md`, `MARKOV_RESEARCH_PROMPT.md`, `.github/workflows/*`, or `research/specifications/holdout_evaluation_protocol.md`; commit or push; fabricate or carry forward unverified numbers.
>
> **Scratch venv:** `/home/runner/work/_temp/kilo-tmp/qmp-venv` (Python 3.12.3). If missing or non-functional, rebuild with `python3 -m venv <path> && <path>/bin/pip install -q -r requirements.txt` and re-run every check.

## Bounded steps for the next agent

1. Read `AGENTS.md`, `MARKOV_RESEARCH_PROMPT.md`, `AGENT_STOP`, and this handoff first; confirm `AGENT_STOP` still exists and is unmodified.
2. Recheck HEAD and the working tree. If HEAD advanced, confirm the new commit touches only controller-bookkeeping paths and that the research-content diff vs `ea225091` is empty (`git diff ea225091 HEAD -- . ':!research_state/agent_handoff.md' ':!research_state/workflow_run_diagnostics.jsonl'`).
3. Confirm the two hashes: the `AGENT_STOP` reason sha256 via `sed -n 's/^REASON: //p' AGENT_STOP | tr -d '\n' | sha256sum` (NOT the whole-file hash), and the frozen protocol hash via `sha256sum research/specifications/holdout_evaluation_protocol.md` plus `PYTHONPATH=. <venv>/bin/python -m src.holdout_runner --print-protocol-hash` (EXIT:0).
4. Re-run the five guard refusals and the 19 tests with the scratch venv, capturing real exit codes and writing outputs outside the repo. The five variants are: no args; unrecognized flag; `--execute-holdout` (no hash); `--execute-holdout --protocol-hash deadbeef`; and `--execute-holdout --protocol-hash 50aa8a4feff29de41a03c0d63e998d6b15f12ccd979825800d02c7dbe4166062` with `data/` absent. Expected exits: 2, 2, 2, 2, 1.
5. Use the scratch venv `/home/runner/work/_temp/kilo-tmp/qmp-venv` (Python 3.12.3, functional). If it is missing, empty (no `bin/python`), or non-functional, rebuild it (`python3 -m venv <path> && <path>/bin/pip install -q -r requirements.txt`, pip EXIT:0) and re-run the checks -- never fabricate results or carry forward unverified numbers.
6. Per PE-001, if repository state is unchanged from this handoff (same stop reason, same protocol hash, same guard/test outcomes/protected files; only a controller-bookkeeping HEAD advance and/or a repeated empty/missing-venv rebuild with identical results, or re-verification at the same HEAD), refresh this handoff in place as `NO_NEW_INFORMATION` and do NOT append a near-identical session entry. Append only for a new content HEAD, protocol change, authorized scope change, new evidence, or a blocked/completed task. Only with explicit user authorization that removes `AGENT_STOP` and authorizes a locked-holdout evaluation may that holdout be executed. Report any new blockers or materially changed evidence. Do not commit or push.

## Repo hygiene observation (still true)

Root contains tracked junk redirect artifacts from earlier guard-test sessions (`a`, `b`, `c`, `d`, `t`, `o1`-`o5`, `out`, `out1`-`out6`, plus `badhash.out`, `bh.out`, `dead.out`, `deadhash.out`, `dh.out`, `ex.out`, `exec.out`, `execute.out`, `gh.out`, `goodhash.out`, `nf.out`, `noflag.out`, `o1.txt`-`o4.txt`, `ot.out`, `test.out`, and more), all small text dumps of holdout-run/test output committed by controller checkpoints; plus two hash-named empty files (`99cb9a59ac9a118a2549682d26fdbd6299f0c86c`, `cb8c496fb18b9003ef79e816e4907d9040588902`, 0 bytes each, added in `c4af4327`). `git ls-files` confirms 53 such names are tracked (including `out_noclk`, `out_noclue`, and `out_protohash.txt`), so they persist in `main`; they should be removed by the controller in a commit. Kilo must not commit/push. No impact on verification -- all checks and the 19 tests pass; working tree clean at verification start, `data/` absent.

## Re-verification history (consolidated -- NO_NEW_INFORMATION)

All commits from `f054db10` (2026-12-19T23:09:41Z) through `067e1225` (2026-12-20T13:51:49Z) are controller-bookkeeping commits touching only `research_state/agent_handoff.md` and/or `research_state/workflow_run_diagnostics.jsonl`; the research-content diff vs `ea225091` has been empty throughout. Repeated stop-respecting re-verifications returned identical results: reason sha256 match, protocol hash match, guard refusals EXIT:2/EXIT:1 as expected, 19 tests passed EXIT:0, protected files unchanged, `data/` absent.

Recent re-verifications: ... `7d44a5d2` (13:54:48Z commit; re-verified 13:54:55Z this session), and `07c62a77` (14:49:21Z commit; re-verified 14:49:21Z this session), and `a994eaa1` (14:51:59Z commit; re-verified 14:52:06Z this session), and `ba8fc54e` (14:55:19Z commit; re-verified 14:55:22Z this session), and `33b4058a` (14:57:36Z commit; re-verified 14:57:44Z this session), and `b2dffd1e` (15:07:32Z commit; re-verified 15:48:30Z this session), and `d5d045b6` (15:50:56Z commit; re-verified 15:51:03Z this session), and `575e9add` (15:53:09Z commit; re-verified 15:53:16Z this session), and `51cb8ca2` (15:55:17Z commit; re-verified 15:55:25Z this session), and `7ad865db` (15:58:17Z commit; re-verified 15:58:27Z this session) -- all identical, NO_NEW_INFORMATION.

Earlier re-verifications since the research-cycle completion at `f054db10` include `bb6895fb`, `473bf346`, `4b37cb1d`, `24384b65`, `adf12594`, `6a6e73ec`, `fe370175`, `ac1c1e97`, `679bac8c`, `c415b55c`, `2c1cb27b`, `c91401ee`, `0f41e398`, `1a1e2be2`, `0081f2fe`, `14792569`, `a159e7f6`, `acf1cfb4`, `0f809d4f`, `8b7b5c45`, `45aea5a4`, `a5d9e50a`, `bacdba15`, `ba17b952`, `631599ed`, `df36ab4b`, `187e2125`, `b7252d08`, `b6083d96`, `42ab6f8a`, `76fea316`, `83bebcf3`, `fb36836a`, `a3c5173e`, `66addc95`, `660f0685`, `2adb6840`, `6909fd36`, `4c226a83`, `1d350d0a`, `ecf8a1dc`, `49682b24`, `2adfc14d`, `020efbc5`, `4260448d`, `33e4b8b2`, `4ebfcaaa`, `331892e1`, `85a6328f`, `5cbb8b43`, `732c742a`, `f6d27d14`, and `aae1bddf`; all returned identical results. The full commit-by-commit history is recoverable from `git log research_state/agent_handoff.md`.

## Prompt-evolution status

`research_state/prompt_evolution.md` holds PE-001 (quiescence rule for a persistent `AGENT_STOP`) and PE-002 (provision or classify runtime verification failures), both pending human review, none accepted. This refresh follows PE-001's quiescence rule: it updates the existing entry in place and appends no near-identical session entry, because only controller-bookkeeping HEADs have advanced and every substantive fact is unchanged. If `AGENT_STOP` is later removed with recorded authorization and a locked-holdout evaluation is authorized, a new checkpoint **must** be appended; a protocol-hash change must also produce a new entry.

**Task status:** Complete as a stop-respecting re-verification. This session re-verified at HEAD `7ad865db` (2026-12-20T15:58:27Z commit; controller-bookkeeping commit touching only `research_state/agent_handoff.md`, advancing from `51cb8ca2`) with identical results; this handoff refresh is written in place at HEAD `7ad865db` in the working tree (PE-001 quiescence: no near-identical session entry appended). The durable task above was completed 2026-12-19T23:09:41Z at HEAD `f054db10` and re-verified with identical results at many subsequent HEADs. **NO_NEW_INFORMATION.**
