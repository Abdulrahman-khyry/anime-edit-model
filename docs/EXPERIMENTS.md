# Experiment Log

Measurements from the private research runs. Numbers only — no source
material, frames, or datasets are included in this repository.

## Setup

- Task: predict the next scene line (duration, shot type, motion code) from
  a window of previous scenes.
- Models: Qwen2.5-Coder family (0.5B → 1.5B), QLoRA fine-tuning on a single
  T4-class GPU in Colab.
- Splits are by source video (train/validation/test), never by scene, so
  near-duplicate scenes cannot leak across splits.
- Every generated sequence is checked by a format parser (validity) and by
  behavioral metrics: unique durations, top-line share, code diversity.

## Versions

### v1 — baseline (100 edits)
- 2,997 scenes / 2,897 cuts; windowed examples, 100% parser-valid.
- Result: degenerate repetition loop after roughly 6 scenes in long
  generation. Short samples looked plausible; long ones did not.

### v2 — dense supervision
- Every cut labeled with beat offset, transition duration in frames,
  smoothness score, and motion energy before/after (optical-flow measured).
- Unknown-motion class: **36.5% → 2.2%** (1,095 → 65 of 2,997 scenes).
- 100% field coverage; validation loss best at epoch 1 (0.470), then rose —
  early stopping matters more than epochs.

### v3 — bigger model (1.5B, same data)
- Validation loss 0.4500 (best epoch), short samples genuinely varied.
- Long raw generation: metronome-locked — **0.50s in 597/600 scenes**.
  Capacity helped diversity locally, not rhythm globally.

### v4 — 4× data (400 edits)
- 1,677 steps, ~1h17m on T4. Validation loss **0.4103** vs v3's 0.4500.
- Long test still collapsed: 811 scenes, **94.6%** the identical line.
  The metronome got faster (0.37s) and motion locked to zoom-in; only the
  first ~18 seconds showed real variety.

### v5 — dataset complete (1,000 edits)
- 26,805 scenes / 25,805 cuts, 100% dense-field coverage.
- Train 20,636 / validation 2,742 / test 2,427 samples (2.35× v4).
- Training and the sampling-with-repetition-penalty test are next.

## Lessons

1. **Loss ≠ behavior.** Every version improved validation loss while long
   generation stayed collapsed. Behavioral metrics are the real scoreboard.
2. **Greedy decoding is a trap.** It self-reinforces the single most likely
   line. Sampling + repetition penalty is the cheapest untried lever.
3. **Dense labels beat sparse labels.** Labeling every event richly removed
   the unknown-class flood that sparse labeling created.
4. **Missing layers matter.** Shot *selection* (which source moment to use)
   is a separate problem from shot *timing*; this model only does timing.
5. **Data scale helps loss, not locks.** 4× data moved loss and short-sample
   variety; the repetition lock did not care.
