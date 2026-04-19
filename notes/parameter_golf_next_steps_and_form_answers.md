# Parameter Golf: Next Steps and Form Answers

Date prepared: 2026-04-19  
Repo: `/Users/yu/openAI/parameter-golf-local/parameter-golf`

This note answers three practical questions:

1. What should be submitted **right now**
2. What should **not** be submitted yet
3. What exact wording can be used for the participant form and compute grant request

Official references checked on 2026-04-19:

- [Official README](https://github.com/openai/parameter-golf)
- [OpenAI Parameter Golf page](https://openai.com/index/parameter-golf/)
- [Official terms PDF](https://cdn.openai.com/pdf/d5caec5a-ee81-419d-b0d7-39f1424d819c/OpenAI%20Model%20Craft_%20Parameter%20Golf%20Challenge%20Terms%20and%20Conditions.pdf)

## Executive Answer

Submit **these two things now**:

1. the **Challenge Participant Form**
2. the **Compute Credit Request Form** with **Development grant**

Do **not** submit a leaderboard PR yet.

Why:

- participant form is optional but useful now
- compute grant is the current blocker
- a leaderboard PR should wait until a fresh remote 8xH100 rerun exists

## What To Submit Right Now

### A. Challenge Participant Form

Purpose:

- introduce yourself as an active participant
- create visibility with OpenAI
- establish that you are working seriously on the challenge

What you should have ready:

- your real name
- email tied to your ChatGPT / OpenAI account
- GitHub username
- a short research summary
- a short motivation statement

### B. Compute Credit Request Form

Purpose:

- unlock remote H100 execution
- move from packaging / local prep into challenge-valid reruns

Recommended selection:

- **Development grant (~$500 / ~160 compute hours)**

What you should have ready:

- the same account email
- GitHub username
- country of residence
- truthful current role
- a short justification for why you need compute
- a short explanation of what you will do with the credits

## What Not To Submit Yet

Do not submit a leaderboard PR until all of the following are true:

- packaged candidate folder exists under `records/...`
- tokenizer / dataset provenance is confirmed
- packaged `train_gpt.py` has been rerun on remote 8xH100 SXM
- `train.log` is freshly regenerated from the packaged script
- artifact bytes, train time, and eval time are refreshed from that rerun

Current packaged candidate folder:

- [2026-04-19_Derived_Ternary_UNet_FP8_10L_8192BPE_YaRN_NeoMuon](/Users/yu/openAI/parameter-golf-local/parameter-golf/records/track_non_record_16mb/2026-04-19_Derived_Ternary_UNet_FP8_10L_8192BPE_YaRN_NeoMuon)

## Recommended Order Of Operations

### Phase 1: Today

1. Submit the participant form.
2. Submit the compute grant form.
3. Create or confirm your Runpod account and SSH setup.

### Phase 2: As Soon As Credits Or Remote Access Land

1. Start from the `submission-safe` lane, not the attack lane.
2. Reproduce one legal packaged run first.
3. Regenerate `train.log` and the auxiliary seed logs.
4. Recompute artifact size with `scripts/check_submission_artifact.py`.

### Phase 3: Only After A Clean Rerun

1. Update README and `submission.json` with fresh values.
2. Recheck artifact / timing / dependency / provenance gates.
3. Decide whether to submit the packaged non-record ternary candidate or a stronger remote result.

## Participant Form: Recommended English Answers

Use the version below if the form asks what you are working on:

```text
I am working on efficient language modeling under the Parameter Golf constraints, with a focus on artifact-faithful evaluation rather than only optimistic training metrics. My current repo includes packaged candidate folders, artifact accounting, validation-integrity review, and a non-record 16MB submission path. The immediate next step is to reproduce and extend these results on remote H100 hardware, starting from a submission-safe lane before moving to more aggressive attack iterations.
```

Shorter version:

```text
I am using Parameter Golf as a constrained research environment to study which improvements survive serialization, strict artifact limits, and real evaluation rules. I already have packaged candidates and compliance work in place, and my next step is to secure remote compute and rerun them under challenge-valid conditions.
```

One-line motivation:

```text
I’m participating because Parameter Golf is an unusually sharp test of research taste: not just finding a trick, but building something that survives strict size, runtime, and reproducibility constraints.
```

## Compute Grant Form: Recommended English Answers

### Recommended grant level

Choose:

```text
Development grant (~$500 / ~160 compute hours)
```

### Main justification

```text
I am requesting a Development grant for the OpenAI Parameter Golf challenge. I already have a local research repo with tracked runs, submission auditing, and a packaged non-record 16MB candidate path, but I am currently bottlenecked on remote 8xH100 access. My immediate plan is to (1) reproduce a legal submission-safe baseline on remote hardware, (2) regenerate fresh train logs and artifact measurements for the packaged candidate folders, and (3) iterate on stronger submission lanes only after the legal baseline is stable. The compute would be used for challenge-specific reproduction and iteration, not open-ended experimentation.
```

### Slightly more technical version

```text
I am requesting a Development grant for Parameter Golf because I already have concrete candidate lanes and packaging work, but I need remote H100 access to move from local preparation to challenge-valid runs. The repo includes artifact-size auditing, validation-integrity review, and a packaged non-record 16MB ternary candidate. The immediate compute plan is to rerun a submission-safe baseline on H100s, regenerate fresh logs with the packaged scripts, verify train/eval timing and artifact bytes, and then continue with targeted iterations on stronger attack lanes.
```

### Why Development grant

```text
Development grant is the right level because I already have a concrete approach, packaged candidate folders, and a clear remote execution plan, but I do not yet have enough H100 access to complete challenge-valid reruns and iterate efficiently.
```

### Very short fallback

```text
I have concrete candidate submissions and a clear rerun plan, but I need remote H100 access to reproduce and extend them under the official challenge conditions.
```

## What To Enter In Common Form Fields

### Email

Use:

- the email tied to your ChatGPT / OpenAI account

### GitHub username

Use:

- your real GitHub username

### Current role

Choose the truthful option closest to your real status:

- `Undergrad`
- `Grad`
- `Industry`
- `Other`

Do not optimize this field for strategy. Just answer honestly.

## Clean Positioning To Use Everywhere

Use these claims consistently:

- you are actively working on Parameter Golf
- you already have packaged candidate folders
- your current blocker is remote challenge-valid compute
- you want to reproduce a legal baseline first, then iterate

Do not claim these yet:

- that you are near the top of the leaderboard
- that you already have a personal record-quality remote rerun
- that your packaged candidate is already submission-complete without rerun

## What The Final PR Should Eventually Contain

When the remote rerun is done, the eventual PR should add exactly one new folder under the appropriate `records` subfolder. For the current packaging path, that means a folder like:

- `records/track_non_record_16mb/<final-folder-name>`

Minimum required contents:

- `README.md`
- `submission.json`
- `train.log`
- `train_gpt.py`
- `requirements.txt` if needed

The PR should not be opened until the packaged folder has fresh remote evidence.

## Immediate Copy-Paste Checklist

Today:

- open the participant form
- paste the participant summary from this note
- submit it
- open the compute grant form
- choose `Development grant`
- paste the compute justification from this note
- submit it

After that:

- wait for credit / remote access
- run the packaged non-record candidate remotely
- refresh `train.log`
- refresh artifact numbers
- then revisit PR submission

## Suggested Answers For The Current Form Fields

These answers are aligned with the repo state as of 2026-04-19:

- packaged non-record candidate exists locally
- remote 8xH100 rerun is still pending
- no personal leaderboard PR should be claimed yet

### 1. Approach Overview

Recommended English answer:

```text
I am taking a compliance-first approach to Parameter Golf. My current work is centered on a packaged 16MB non-record submission path derived from a ternary UNet / BitNet-style model with FP8 QAT, base-3 plus LZMA compression, an 8192 BPE tokenizer, and stride-16 sliding evaluation. Rather than claiming a record prematurely, I am first making the candidate submission-safe: normalizing the folder structure, canonicalizing the train script and logs, checking artifact bytes, documenting dependencies, and reviewing validation integrity, provenance, and evaluation behavior against the official README requirements. The next step is to reproduce the packaged candidate on remote 8xH100 hardware, regenerate fresh logs, and confirm train time, evaluation time, artifact size, and score under challenge-valid conditions. After that legal baseline is stable, I plan to iterate on stronger variants. This project is less about optimistic local metrics and more about identifying ideas that still hold up under strict serialization, runtime, and reproducibility constraints.
```

### 2. What Have You Done So Far?

Recommended English answer:

```text
I have already packaged and audited a local 16MB non-record candidate, normalized its submission files, checked artifact size, reviewed validation integrity, and prepared it for a fresh remote H100 rerun.
```

### 3. PR Submission Links

Recommended honest entry right now:

```text
N/A yet - preparing a compliant non-record 16MB submission folder locally; remote rerun and leaderboard PR are pending.
```

If the form rejects non-URL text, use your own fork or repo URL instead of someone else's PR. Do not paste another participant's PR as if it were your own work.
