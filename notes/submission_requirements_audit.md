# Parameter Golf Submission Requirements Audit

Date: 2026-04-19  
Repo audited: `/Users/yu/openAI/parameter-golf-local/parameter-golf`  
Git branch / commit: `main` / `50390d6`  
Official standard used: OpenAI `parameter-golf` README on GitHub, checked 2026-04-19. Current official leaderboard SOTA observed there: `1.0810` on 2026-04-09.

## Executive Summary

Current classification: **NOT_READY_YET**

Strictly applying the official README, this local project is **not** ready for record submission and is also **not yet packaged cleanly enough** for a new non-record submission.

The main reasons are:

1. There is **no new submission-ready folder** added under the appropriate `records/...` subfolder for the current local worktree.
2. The best inspected 10-minute evidence in this repo (`1.11888882` / Track B best seed) is **far from the current official SOTA `1.0810`**, so record readiness fails on score before any p-value argument.
3. The latest 2026-03-24 candidate folders are **not in official required filenames** (`submission_ternary.json`, `train_gpt_cuda_ternary.py`, `binary_log.txt`, etc.), so they are not submission-ready as-is.
4. Dependency/setup documentation is inconsistent: some candidate folders have no `requirements.txt`, while others rely on setup scripts that download dependencies.
5. The current local MLX research path contains a **training-data-derived n-gram cache path** that would require extra compliance review before any official submission claim.

## Requirement Table

| Requirement | Status | Evidence | Risk | Required fix / next check |
|---|---|---|---|---|
| 1. Artifact size requirement | UNKNOWN | Exact measured historical artifacts are under 16,000,000 bytes for several inspected folders: Track A `15,612,308`, Track B `15,990,006`, 4h non-record `15,810,161`, ternary `15,993,853`, binary `15,670,651`. Measurements came from `scripts/check_submission_artifact.py` against the candidate script plus run log / submission JSON. | No new current submission folder exists, so there is no single current artifact to certify. Track B and ternary are very close to the cap. | Pick one intended submission folder, freeze exact files, rerun artifact measurement on that folder only, and record the exact bytes in `submission.json` and README. |
| 2. Self-contained / no external access | UNKNOWN | No network/download calls were found in inspected train/eval scripts. However, setup scripts in 2026-03-24 folders download dependencies, and some READMEs/logs reference `/tmp`, `/root/code`, and local worktree paths. Root MLX research code can build an `ngram_cache` from training files. | Medium. Code paths inspected do not show direct eval-time HTTP calls, but current project packaging is not tight enough to prove self-contained evaluation for a fresh submission. | For the chosen candidate, document exact allowed runtime inputs, confirm eval requires no downloads or outside files, and prove no training-data-derived lookup survives into eval unless paid inside the artifact. |
| 3. Training time requirement (`<=10 min` on 8xH100 SXM) | UNKNOWN | Historical evidence exists, but not for a fresh current candidate. Track A logs show `599.986s` on 8xH100 SXM. Track B logs show `600.110s` to `600.128s` and therefore miss the cap. Ternary logs show `599.128s` to `599.652s`. Binary non-record is `7,763.355s`. | Medium. There is timing evidence for historical folders, but not for the current worktree as a submission candidate. | Create the exact candidate folder first, then run its exact command on 8xH100 SXM and save the produced `train.log`. |
| 4. Evaluation time requirement (`<=10 min` on 8xH100 SXM) | UNKNOWN | Historical logs show Track A eval `72.659s`, Track B legal TTT eval `407.984s`, ternary eval `429.311s`, binary eval `768.782s` which exceeds 10 minutes. | Medium. Some historical candidates pass, one fails, but there is no fresh candidate folder to certify. | Freeze the exact candidate and rerun on 8xH100 SXM; keep the final eval line and wallclock in the saved log. |
| 5. Correct validation behavior | UNKNOWN | Track B TTT code is explicitly score-first and trains on a chunk only after scoring it. Root MLX code can optionally build `memory_bias` from `args.train_files`. Validation loaders in inspected scripts read `fineweb_val_*.bin` as expected. | Medium. Track B’s TTT path looks intentionally legal, but the current repo also contains research-only train-data-derived cache machinery that would need careful exclusion or justification. | For the chosen candidate, prove the active config does not use research-only memory/cache features, and do a line-by-line review of validation token flow and `val_bpb` computation. |
| 6. Score and statistical significance for record claim | FAIL | Current official README SOTA observed: `1.0810`. Best inspected local 10-minute score: Track B seed 2025 `1.11888882`; 3-seed mean `1.11937967`, sample std `0.00058043`. Track A mean is `1.12503176`. None beat SOTA; record threshold would require roughly `<=1.0760`. | High for record ambitions. No amount of extra statistical framing rescues a score that is materially worse than current SOTA. | Stop treating the current project as record-ready. If submitting now, target non-record only after packaging compliance is fixed. |
| 7. Submission folder structure | FAIL | `git status` shows no new `records/.../<new-folder>` addition for the current worktree. Latest 2026-03-24 folders use nonstandard names such as `submission_ternary.json`, `submission_binary.json`, `train_gpt_cuda_ternary.py`, `train_gpt_cuda_binary.py`, `ternary_log_42.txt`, `binary_log.txt`. Track B lacks a top-level canonical `train.log`. | High. This alone blocks submission acceptance under the README’s stated process. | Create one new folder under the appropriate `records` track with exact required filenames: `README.md`, `submission.json`, `train.log`, `train_gpt.py`, plus dependencies/setup notes. |
| 8. Dependency and package compliance | FAIL | Track A, Track B, and the 4h non-record folder do not contain `requirements.txt`. Inspected scripts import `torch` and `sentencepiece`; the 2026-03-24 folders include `requirements.txt` and `setup.sh`, but those setup scripts download dependencies from the network. | Medium. Dependency expectations are not consistently documented at the folder level. | Add a precise folder-local `requirements.txt` and setup notes for the actual chosen candidate, and avoid any implication that evaluation depends on internet access. |
| 9. Record vs non-record recommendation | FAIL as ready-state check | Record claim fails on score. Non-record / unlimited-compute submissions are not yet packaged cleanly enough under official folder rules for this current project state. | High. Current repo contains research evidence and historical folders, but not a clean, new, ready-to-submit package. | Build exactly one official submission folder for the intended track, then rerun this audit on that folder only. |

## Record-Submission Readiness

Result: **No**

Why:

- Current official SOTA from the README is `1.0810` on 2026-04-09.
- The best inspected local 10-minute score in this repo is Track B seed `2025` at `1.11888882`.
- That is worse than current SOTA by `+0.03788882`.
- The README requires a new SOTA record to beat the existing SOTA by at least `0.005` nats and show enough logs for `p < 0.01`.
- Therefore this repo is **not record-ready**.

## Non-Record Readiness

Result: **Not ready yet**

Why:

- There is no new current submission folder prepared under `records/.../<new-folder>`.
- The latest 2026-03-24 folders are close in spirit to non-record submissions but fail the README’s exact required filenames.
- Some candidate folders also have incomplete dependency documentation.

Closest paths:

- **16MB non-record path:** the 2026-03-24 ternary folder is under the size cap and has 8xH100 timing evidence, but the folder structure is malformed for official submission.
- **Unlimited-compute non-record path:** the 2026-03-24 binary folder and the 2026-03-18 4h folder show unlimited-compute style evidence, but current packaging/doc consistency is still not strict enough.

## Artifact-Size Calculation

Method used:

- Official rule from README: artifact = `train_gpt.py` code bytes + compressed model bytes, with decimal limit `16,000,000` bytes.
- Measured using:

```bash
python3 scripts/check_submission_artifact.py --train-script <candidate train script> --log <candidate log> --json
```

Measured historical examples:

| Folder | Measured bytes | Computation | Command result |
|---|---:|---|---|
| `records/track_10min_16mb/2026-03-21_11L_XSA4_EMA_PartialRoPE_LateQAT_1.1248` | `15,612,308` | `67,617` code + `15,544,691` model | PASS under cap |
| `records/track_10min_16mb/2026-03-23_LeakyReLU_LegalTTT_ParallelMuon` | `15,990,006` | `89,458` code + `15,900,548` model | PASS under cap, only `9,994` bytes margin |
| `records/track_non_record_16mb/2026-03-18_Quasi10Bfrom50B_SP1024_9x512_KV4_4h_pgut3` | `15,810,161` | `47,642` code + `15,762,519` model | PASS under cap |
| `records/track_10min_16mb/2026-03-24_74M_Ternary_UNet_FP8_10L_8192BPE_YaRN_NeoMuon` | `15,993,853` | from `submission_ternary.json` + script size | PASS under cap, but folder naming malformed |
| `records/track_non_record_16mb/2026-03-24_106M_Binary_Asymmetric_UNet_FP8_15L_8192BPE_YaRN_NeoMuon_Smear` | `15,670,651` | from `submission_binary.json` + script size | PASS under cap, but folder naming malformed |

Audit judgment for the current project: **UNKNOWN**, because there is no single new submission folder to certify.

## Training-Time Evidence

Official rule checked: reproducibly under `10 minutes` on `8xH100 SXM`.

Historical evidence inspected:

| Folder / log | Wallclock evidence | Hardware | Measured or estimated | Status |
|---|---|---|---|---|
| Track A `train_seed2025.log` | `599.986s` | 8xH100 SXM | measured from log | PASS for that historical folder |
| Track B `train_seed2025.log` | `600.110s` | 8xH100 SXM | measured from log | FAIL for strict `<=600s` |
| Track B `train_seed42.log` | `600.128s` | 8xH100 SXM | measured from log | FAIL |
| Track B `train_seed1337.log` | `600.128s` | 8xH100 SXM | measured from log | FAIL |
| Ternary `ternary_log_42.txt` | `599.652s` | 8xH100 SXM | measured from log | PASS for that folder’s run |
| Binary `binary_log.txt` | `7,763.355s` | 8xH100 SXM | measured from log | FAIL for 10-minute track |

Audit judgment for the current project: **UNKNOWN**, because the current worktree does not yet identify one exact new candidate folder to certify.

Exact command that would need to be run on 8xH100 SXM to confirm a fresh candidate:

```bash
cd /path/to/records/<chosen-track>/<new-candidate-folder>
torchrun --standalone --nproc_per_node=8 train_gpt.py
```

Because that folder does not exist yet for the current project, no more specific confirmation command is available.

## Evaluation-Time Evidence

Official rule checked: reproducibly under `10 minutes` on `8xH100 SXM`, separate from training.

Historical evidence inspected:

| Folder / log | Eval evidence | Hardware | Measured or estimated | Status |
|---|---|---|---|---|
| Track A `train_seed2025.log` | `72.659s` final sliding eval | 8xH100 SXM | measured from log | PASS |
| Track B `train_seed2025.log` | `407.984s` legal TTT eval | 8xH100 SXM | measured from log | PASS |
| Ternary `ternary_log_42.txt` | `429.311s` sliding eval | 8xH100 SXM | measured from log | PASS |
| Binary `binary_log.txt` | `768.782s` sliding eval | 8xH100 SXM | measured from log | FAIL |

Audit judgment for the current project: **UNKNOWN**, because no fresh current submission folder is frozen.

Exact command that would confirm a fresh candidate:

```bash
cd /path/to/records/<chosen-track>/<new-candidate-folder>
torchrun --standalone --nproc_per_node=8 train_gpt.py
```

Then read the final eval lines in the produced `train.log`.

## Leakage / Validation-Integrity Review

Overall status: **UNKNOWN**  
Leakage risk level: **medium**

Code paths inspected:

- `records/track_10min_16mb/2026-03-23_LeakyReLU_LegalTTT_ParallelMuon/train_gpt.py:1080-1228`
- `records/track_10min_16mb/2026-03-23_LeakyReLU_LegalTTT_ParallelMuon/train_gpt.py:1445-1453`
- `train_gpt_mlx.py:1410-1483`
- `records/track_non_record_16mb/2026-03-18_Quasi10Bfrom50B_SP1024_9x512_KV4_4h_pgut3/train_gpt.py:207-267`

Findings:

- Track B’s TTT path appears intentionally **score-first**: it assigns windows to chunks, scores them under `torch.inference_mode()`, and only then trains on the already-scored chunk. That is the right shape for legal TTT.
- Track B loads validation from `fineweb_val_*.bin` and computes `val_bpb` from token bytes, which is consistent with the challenge metric.
- The root MLX research path supports `memory_hybrid` / `ngram_cache` and builds `memory_bias` from `args.train_files`. If that path were ever active in a submission, it would need extra proof that it does not amount to unpaid training-data side information carried into evaluation.
- I did not find direct evidence of validation-set downloads or explicit validation leakage in the inspected candidate scripts.

Recommended next check:

1. Freeze the intended candidate config.
2. Verify that any research-only cache / memory features are disabled.
3. Re-audit `val_bpb` and any tokenizer/dataset modifications for that exact folder only.

## Required Files Checklist

### Current worktree as submission

- `records/.../<new-folder>`: **missing**
- `README.md`: **missing for a new current candidate**
- `submission.json`: **missing for a new current candidate**
- `train.log`: **missing for a new current candidate**
- `train_gpt.py`: **missing for a new current candidate**
- `requirements.txt` / setup notes: **missing for a new current candidate**

### Historical reference folders inspected

| Folder | README.md | submission.json | train log | train_gpt.py | requirements.txt | Notes |
|---|---|---|---|---|---|---|
| Track A `2026-03-21_11L_XSA4_EMA_PartialRoPE_LateQAT_1.1248` | yes | yes | yes | yes | no | historical folder only; not new |
| Track B `2026-03-23_LeakyReLU_LegalTTT_ParallelMuon` | yes | yes | only per-seed logs | yes | no | no top-level `train.log` |
| 4h non-record `2026-03-18_Quasi10Bfrom50B_SP1024_9x512_KV4_4h_pgut3` | yes | yes | yes | yes | no | README command uses `/tmp` and `/root/code` |
| Ternary `2026-03-24_74M_Ternary_UNet_FP8_10L_8192BPE_YaRN_NeoMuon` | yes | **no** (`submission_ternary.json`) | **no** (`ternary_log_*.txt`) | **no** (`train_gpt_cuda_ternary.py`) | yes | malformed filenames |
| Binary `2026-03-24_106M_Binary_Asymmetric_UNet_FP8_15L_8192BPE_YaRN_NeoMuon_Smear` | yes | **no** (`submission_binary.json`) | **no** (`binary_log.txt`) | **no** (`train_gpt_cuda_binary.py`) | yes | malformed filenames |

## Statistical-Significance Status

Status: **FAIL** for record purposes

Evidence:

- Official README currently shows SOTA `1.0810`.
- Best inspected local 10-minute score is Track B seed `2025` at `1.11888882`.
- Track B 3-seed mean / sample std: `1.11937967 ± 0.00058043`.
- Track A 3-seed mean / sample std: `1.12503176 ± 0.00021536`.
- None of these runs improve on SOTA at all, so the record threshold of `>=0.005` nat improvement is not met.
- Therefore a `p < 0.01` win claim is not even in reach for the current inspected scores.

Record-ready or only non-record-ready?

- **Not record-ready**
- **Not yet non-record-ready either**, because packaging / structure / dependency compliance still needs work

## Top 5 Blockers

1. No new current candidate folder exists under `records/.../<new-folder>`.
2. Best inspected 10-minute score is far worse than current official SOTA, so record submission is out.
3. Latest candidate folders use nonstandard filenames and would not satisfy the README’s exact submission file requirements.
4. Dependency documentation is inconsistent; multiple candidate folders lack `requirements.txt`.
5. Current root MLX research code includes a train-data-derived cache path that would need a stricter compliance story before submission use.

## Next Single Action

Create **one** fresh candidate folder under the intended track and package the exact files you want audited:

- If your goal is the fastest path, make it a **non-record** folder, not a record attempt.
- Use official filenames exactly: `README.md`, `submission.json`, `train.log`, `train_gpt.py`, plus `requirements.txt` if needed.
- Then rerun this audit against that folder only.

## Files Inspected

- `README_LOCAL.md`
- `results/summary.md`
- `results/runs.csv`
- `notes/april_leaderboard_attack_matrix.md`
- `notes/non_record_pr_skeleton.md`
- `train_gpt.py`
- `train_gpt_mlx.py`
- `scripts/check_submission_artifact.py`
- `scripts/run_official_eval_wrapper.sh`
- `records/track_10min_16mb/2026-03-21_11L_XSA4_EMA_PartialRoPE_LateQAT_1.1248/*`
- `records/track_10min_16mb/2026-03-23_LeakyReLU_LegalTTT_ParallelMuon/*`
- `records/track_non_record_16mb/2026-03-18_Quasi10Bfrom50B_SP1024_9x512_KV4_4h_pgut3/*`
- `records/track_10min_16mb/2026-03-24_74M_Ternary_UNet_FP8_10L_8192BPE_YaRN_NeoMuon/*`
- `records/track_non_record_16mb/2026-03-24_106M_Binary_Asymmetric_UNet_FP8_15L_8192BPE_YaRN_NeoMuon_Smear/*`

## Commands Executed

Representative audit commands:

```bash
find /Users/yu/openAI/parameter-golf-local/parameter-golf/records -maxdepth 2 -mindepth 2 -type d | sort
python3 -m py_compile <inspected train scripts>
python3 scripts/check_submission_artifact.py --train-script <script> --log <log> --json
rg -n "requests|urllib|wget|curl|hf_hub|socket|subprocess|os\\.system|http://|https://" <paths>
rg -n "validation|fineweb_val|TTT|val_bpb|tokenizer|DATA_PATH|TOKENIZER_PATH|open\\(" <paths>
git -C /Users/yu/openAI/parameter-golf-local/parameter-golf status --short
```

## Final Classification

**NOT_READY_YET**

Why:

- **A. official 10-minute 16MB leaderboard record submission:** no
- **B. non-record 16MB submission:** not yet
- **C. unlimited-compute non-record submission:** not yet
- **D. current repo state:** **NOT_READY_YET**

The strict blocking issue is not just score; it is that the current local project does not yet present one clean, official-format submission folder that can be judged end-to-end under the README rules.
