# Derived Non-record 16MB Candidate: 73.7M Ternary U-Net Transformer

This folder repackages the historical ternary BitNet b1.58 candidate from `records/track_10min_16mb/2026-03-24_74M_Ternary_UNet_FP8_10L_8192BPE_YaRN_NeoMuon` into the official file layout for a **non-record 16MB submission candidate**.

This is **not** a record claim. The official README checked on 2026-04-19 shows a current leaderboard SOTA of `1.0810`, so this candidate is being prepared as a **unique / interesting non-record submission** rather than a new record attempt.

## Status

- Track: `non-record 16MB`
- Package goal: official `records/...` submission layout with canonical `README.md`, `submission.json`, `train.log`, `train_gpt.py`, and `requirements.txt`
- Score owner: **Ciprian-Florin Ifrim** (`CiprianFlorin-Ifrim`)
- Packaging / reproduction / compliance preparation: current repo maintainer
- Fresh 8xH100 SXM rerun: **still required before an actual PR**

## Why This Is Still Worth Submitting

This candidate is interesting even though it does not beat the leaderboard:

- ternary BitNet b1.58 parameterization under the 16MB artifact cap
- 73.7M parameters packed into a 16MB-class artifact
- FP8 storage for non-ternary tensors
- base-3 plus LZMA compression
- 8192-token SentencePiece vocabulary
- stride-16 sliding evaluation with temperature scaling

The value of this folder is to preserve a reproducible, standards-aligned non-record package for a distinctive compression-oriented architecture.

## Results

Historical 3-seed evidence from the source candidate on 8xH100 SXM:

| Seed | Steps | Train Time | Sliding BPB (s16) | Chunked BPB | Roundtrip BPB | Artifact |
|---|---:|---:|---:|---:|---:|---:|
| 42 | 6,530 | 599.652s | **1.1565** | 1.1816 | 1.1837 | 15,993,853 bytes |
| 1337 | 6,520 | 599.128s | 1.1568 | 1.1825 | 1.1839 | 15,995,705 bytes |
| 7 | 6,530 | 599.602s | 1.1578 | 1.1823 | 1.1850 | 15,992,753 bytes |
| Mean | 6,527 | 599.461s | **1.1570** | 1.1821 | 1.1842 | n/a |
| Std | 5 | 0.287s | **0.0007** | 0.0005 | 0.0007 | n/a |

Canonical packaged score in this folder:

- canonical seed: `42`
- canonical `train.log`: copied from the historical seed-42 run
- canonical `val_bpb`: `1.1565`
- canonical `val_loss`: `2.9869`

## Artifact Size

Current packaged artifact accounting for this folder:

- compressed model bytes: `15,923,000`
- current `train_gpt.py` code bytes: `72,187`
- current total artifact bytes: `15,995,187`

The packaged artifact remains under the official decimal cap of `16,000,000` bytes.

Important note:

- `train.log` is a historical source log from the original seed-42 run
- after this derived packaging, the exact code byte count changes slightly
- before an actual PR, a fresh 8xH100 rerun must regenerate `train.log` with the packaged `train_gpt.py`

## Architecture Summary

- 10 transformer layers, model dim `768`, `8` attention heads, `4` KV heads
- ternary weights `{-1, 0, +1}` with groupwise scaling
- 4x `relu2` MLP
- factored tied embedding with `EMBED_DIM=254`
- U-Net encoder / decoder skip structure
- YaRN positional encoding, max length `2048`
- FP8 storage for non-ternary tensors
- FlashAttention-3 kernels
- base-3 plus LZMA compression for the final artifact

## Canonical Run Command

Run from inside this folder:

```bash
cd records/track_non_record_16mb/2026-04-19_Derived_Ternary_UNet_FP8_10L_8192BPE_YaRN_NeoMuon

RUN_ID=train \
SEED=42 \
ATTN_PROJ_TYPE=standard \
LOGIT_HEAD_TYPE=standard \
TVERSKY_MEMBERSHIP=sigmoid \
TVERSKY_NUM_FEATURES=0 \
TVERSKY_FEATURE_POOLS=0 \
VOCAB_SIZE=8192 \
BITNET_GROUP_SIZE=128 \
BIGRAM_HASH=0 \
EMBED_DIM=254 \
TRAINING_DEPTH_RECURRENCE=0 \
EVAL_DEPTH_RECURRENCE=0 \
NUM_LAYERS=10 \
MODEL_DIM=768 \
NUM_KV_HEADS=4 \
NUM_HEADS=8 \
DIFF_ATTN=0 \
MLP_MULT=4 \
MLP_GROUPS=0 \
MATRIX_OPTIMIZER=muon \
ADAM_LR=0.05 \
ADAM_WD=0.05 \
MUON_BACKEND_STEPS=3 \
MUON_MOMENTUM=0.95 \
MUON_MOMENTUM_WARMUP_START=0.85 \
MUON_MOMENTUM_WARMUP_STEPS=500 \
MUON_WD=0.0 \
MATRIX_LR=0.04 \
SCALAR_LR=0.02 \
TIED_EMBED_LR=0.02 \
WARMDOWN_FRACTION=0.2 \
LOGIT_SOFTCAP=10 \
QK_GAIN_INIT=2.25 \
ROPE_TYPE=yarn \
YARN_MAX_LEN=2048 \
ROPE_BASE=5000 \
BATCH_TOKENS_START=0 \
BATCH_SCHEDULE_FRACTION=0.33 \
TRAIN_BATCH_TOKENS=524288 \
SEQ_LEN_START=0 \
SEQ_SCHEDULE_FRACTION=0.0 \
TRAIN_SEQ_LEN=1024 \
SMEAR=0 \
ITERATIONS=10000 \
WARMUP_STEPS=5 \
MAX_WALLCLOCK_SECONDS=599 \
VAL_LOSS_EVERY=0 \
TRAIN_LOG_EVERY=1000 \
CHURN_LOG_EVERY=0 \
VAL_MAX_TOKENS=0 \
TIE_EMBEDDINGS=1 \
UNTIE_AT_FRACTION=0.00 \
HEAD_LR=0.02 \
CORR_WEIGHT_LR=0.02 \
ACTIVATION=relu2 \
SOFTCAP_TYPE=poly \
MTP_HEADS=0 \
REFINER=0 \
REFINER_KERNEL=3 \
SLIDING_EVAL=1 \
SLIDING_EVAL_STRIDE=16 \
SLIDING_BATCH_SIZE=256 \
TEMP_SCALING=1 \
FP_STORAGE=FP8 \
OMP_NUM_THREADS=1 \
torchrun --standalone --nproc_per_node=8 train_gpt.py
```

Default path behavior in this packaged script:

- if `DATA_PATH` is unset, `train_gpt.py` uses repo-local `data/datasets/fineweb10B_sp8192`
- if `TOKENIZER_PATH` is unset, `train_gpt.py` uses repo-local `data/tokenizers/fineweb_8192_bpe.model`
- if those files are not present, the script fails with an explicit missing-path error

## Additional Reproduction Commands

Recreate the historical three-seed set with packaged log names:

```bash
RUN_ID=train SEED=42 torchrun --standalone --nproc_per_node=8 train_gpt.py
RUN_ID=train_seed1337 SEED=1337 torchrun --standalone --nproc_per_node=8 train_gpt.py
RUN_ID=train_seed7 SEED=7 torchrun --standalone --nproc_per_node=8 train_gpt.py
```

## Dependencies

Direct Python dependencies used by `train_gpt.py` are listed in `requirements.txt`.

Additional runtime note:

- `flash_attn_interface` is imported by the training script
- for the official CUDA evaluation environment, FlashAttention-3 is expected to be available already
- for self-setup outside that environment, install a compatible FlashAttention-3 package before running the script

## Validation / Integrity Notes

- no test-time training is used in this candidate
- no network calls are used in the evaluation path of `train_gpt.py`
- no external downloads are required during evaluation
- the metric used here is sliding-window `val_bpb` with stride `16`

## Tokenizer Provenance Note

This derived candidate intentionally preserves the historical tokenizer family used by the source ternary run:

- tokenizer family: SentencePiece 8192 BPE
- expected repo-local path for reruns: `data/tokenizers/fineweb_8192_bpe.model`
- expected dataset family for reruns: `data/datasets/fineweb10B_sp8192`

Before an actual PR, confirm that:

1. the repo-local `fineweb_8192_bpe.model` matches the historical source run
2. the `fineweb10B_sp8192` export used for reruns is the intended challenge dataset export
3. the recomputed `val_bpb` remains directly comparable to the historical score

## Authorship and Attribution

Original model / result attribution:

- original ternary candidate author: **Ciprian-Florin Ifrim**
- GitHub ID: **CiprianFlorin-Ifrim**
- source folder: `records/track_10min_16mb/2026-03-24_74M_Ternary_UNet_FP8_10L_8192BPE_YaRN_NeoMuon`

This folder’s contribution:

- derived packaging into the official non-record file layout
- repo-root-safe `train_gpt.py` path handling
- canonical `train.log` / `train_seed*.log` naming
- dependency trimming and submission metadata cleanup
- compliance preparation before a fresh rerun

This folder should not be treated as a new score ownership claim by the current repo maintainer.

## Remaining Pre-submit Gates

This package is close to submission-ready, but an actual PR should wait for:

1. provenance confirmation for tokenizer / dataset pairing
2. a fresh 8xH100 SXM rerun using this packaged `train_gpt.py`
3. regeneration of `train.log` and `train_seed*.log`
4. final synchronization of README and `submission.json` with fresh rerun bytes and timings
