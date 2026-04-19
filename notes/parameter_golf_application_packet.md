# Parameter Golf Application Packet

Date prepared: 2026-04-19  
Repo: `/Users/yu/openAI/parameter-golf-local/parameter-golf`

This note packages the external application materials that can be used before a fresh remote rerun is available.

## Verified Official Facts

Verified on 2026-04-19 from the official OpenAI / GitHub materials:

- The challenge README says the challenge runs from **March 18, 2026 to April 30, 2026** and links both the participant form and compute grant form.
- The official challenge terms state that the participation period begins at **10:00:01 AM PST on March 18, 2026** and ends at **4:59:59 PM PST on April 30, 2026**.
- The README says the **Challenge Participant Form is not required to participate**.
- The OpenAI challenge page currently lists these compute support levels:
  - `Quick-start credits (~$25 / ~8 compute hours)`
  - `Development grant (~$500 / ~160 compute hours)`
  - `Advanced competitor grant (~$1000 / ~320 compute hours)`
- The OpenAI challenge page says the compute credits are for Runpod and are available **while supplies last**.

Primary sources:

- [Official README](https://github.com/openai/parameter-golf)
- [OpenAI Parameter Golf page](https://openai.com/index/parameter-golf/)
- [Official terms PDF](https://cdn.openai.com/pdf/d5caec5a-ee81-419d-b0d7-39f1424d819c/OpenAI%20Model%20Craft_%20Parameter%20Golf%20Challenge%20Terms%20and%20Conditions.pdf)

## Recommended External Move Order

As of 2026-04-19, the recommended order is:

1. Submit the participant form now.
2. Submit the compute grant request now.
3. Secure remote H100 access.
4. Reproduce a legal packaged run on the `submission-safe` lane first.
5. Only then decide whether to submit the packaged non-record ternary folder or move to a stronger remote result.

## Recommended Compute Grant Level

Recommended level: **Development grant**

Why this level is the best fit right now:

- the repo already contains concrete candidate folders, logs, artifact accounting, and a packaged non-record path
- the project is past the "I just want to experiment" stage
- there is not yet a fresh personally rerun 8xH100 result near the top of the official leaderboard
- this makes `Development grant` more defensible than `Quick-start`, and more honest than `Advanced competitor`

## Current Repo Positioning

Use this framing consistently in forms and emails:

- you are actively working on Parameter Golf
- you have already packaged a non-record 16MB candidate folder
- you are using the challenge to develop a serious remote reproduction and submission workflow
- your immediate blocker is remote 8xH100 access, not a lack of ideas

Concrete repo anchors you can mention:

- packaged non-record candidate:
  - `records/track_non_record_16mb/2026-04-19_Derived_Ternary_UNet_FP8_10L_8192BPE_YaRN_NeoMuon`
- compliance / audit note:
  - `notes/submission_requirements_audit.md`
- current application note:
  - `notes/parameter_golf_application_packet.md`

## Participant Form Draft

### Short research summary

Use this when the form asks what you are working on or why you are participating:

```text
I am working on efficient language modeling under the Parameter Golf constraints, with a focus on artifact-faithful evaluation rather than only optimistic training metrics. My current repo includes candidate record and non-record lanes, artifact accounting, validation-integrity review, and a packaged 16MB non-record ternary submission path. The immediate next step is to reproduce and extend these results on remote H100 hardware, starting from a submission-safe lane before moving to more aggressive attack iterations.
```

### Slightly more ambitious version

```text
I am using Parameter Golf as a constrained research environment to study which improvements survive serialization, strict artifact limits, and real evaluation rules. The repo already includes packaged candidate folders, compliance auditing, and a reproducible path toward non-record submission. My next goal is to secure remote compute, reproduce a legal baseline on H100s, and then iterate on stronger submission candidates with careful validation and artifact accounting.
```

### One-line motivation

```text
I’m participating because Parameter Golf is an unusually sharp test of research taste: not just finding a trick, but building something that survives strict size, runtime, and reproducibility constraints.
```

## Compute Grant Draft

### Recommended one-paragraph answer

Use this for a free-form "what are you building / why do you need compute" field:

```text
I am requesting a Development grant for the OpenAI Parameter Golf challenge. I already have a local research repo with tracked runs, submission auditing, and a packaged non-record 16MB candidate path, but I am currently bottlenecked on remote 8xH100 access. My immediate plan is to (1) reproduce a legal submission-safe baseline on remote hardware, (2) regenerate fresh train logs and artifact measurements for the packaged candidate folders, and (3) iterate on stronger submission lanes only after the legal baseline is stable. The compute would be used for challenge-specific reproduction and iteration, not open-ended experimentation.
```

### More technical version

```text
I am requesting a Development grant for Parameter Golf because I already have concrete candidate lanes and packaging work, but I need remote H100 access to move from local preparation to challenge-valid runs. The repo includes artifact-size auditing, validation-integrity review, and a packaged non-record 16MB ternary candidate. The immediate compute plan is to rerun a submission-safe baseline on H100s, regenerate fresh logs with the packaged scripts, verify train/eval timing and artifact bytes, and then continue with targeted iterations on stronger attack lanes. This is no longer a quick-start phase; the main blocker is challenge-valid remote compute.
```

### Short "why Development grant" answer

```text
Development grant is the right level because I already have a concrete approach, packaged candidate folders, and a clear remote execution plan, but I do not yet have enough H100 access to complete challenge-valid reruns and iterate efficiently.
```

### Very short fallback answer

```text
I have concrete candidate submissions and a clear rerun plan, but I need remote H100 access to reproduce and extend them under the official challenge conditions.
```

## Suggested Form Selections

If the form uses current official options, these are the recommended choices:

- `Current role`: choose the truthful option that best matches your actual status
- `What level of compute support are you requesting?`: **Development grant (~$500 / ~160 compute hours)**

Do not choose `Advanced competitor grant` unless you are comfortable claiming that you are already actively near the top of the leaderboard.

## Optional GitHub / Project Blurb

This version is useful if a form or email wants a short project description:

```text
Parameter Golf repo with packaged candidate lanes, artifact accounting, validation-integrity review, and a derived non-record 16MB ternary submission path, currently being prepared for fresh H100 reruns and challenge-valid packaging.
```

## Follow-up Message If Credits Are Granted

Use this as a short execution commitment note for yourself:

```text
Immediate use of awarded credits:
1. provision remote H100 environment
2. rerun submission-safe baseline first
3. regenerate canonical train.log and artifact measurements for packaged candidate folders
4. only then continue attack-lane iterations
```

## Remote Execution Checklist After Credits Land

Once compute is available, execute in this order:

1. Clone the repo onto remote local disk.
2. Confirm dataset/tokenizer availability for the intended candidate.
3. Reproduce the packaged non-record ternary run with `RUN_ID=train SEED=42`.
4. Reproduce the auxiliary seeds.
5. Recompute artifact bytes with `scripts/check_submission_artifact.py`.
6. Update README and `submission.json` only after fresh logs are in hand.

## Honesty Guardrails

Keep these statements true in every form:

- do not claim to be near the top of the leaderboard
- do not claim a personal record submission that has not been rerun on remote hardware
- do say that you already have a packaged candidate and a clear rerun plan
- do say that the current blocker is remote challenge-valid compute
