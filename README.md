# Anime Edit Model

**Teaching a small model to think like an editor: shot, duration, motion, cut — beat by beat.**

A research project on generating short-form edit timelines with a compact
language/sequence model. The model does not generate video. It generates the
*edit itself* as a structured sequence — one line per scene: duration, shot
type, motion — which a renderer can execute on source footage.

```text
0.42 CU ZI
0.37 MS PN
0.85 WS ST
0.50 CU ZO
...
```

## The core idea: dense supervision

Sparse labels teach a model to average. This project labels **every cut**
with rich event-level features — beat offset, transition duration, motion
energy before/after, smoothness — so the model learns structure instead of
memorizing a template. In our experiments, dense labeling cut the
"unknown motion" class from **36.5% to 2.2%** of scenes and reached 100%
field coverage across thousands of cuts.

## Experiment log (honest version)

| Version | Change | Result |
|---|---|---|
| v1 | 0.5B model, QLoRA, 100 edits | Degenerate loop after ~6 scenes |
| v2 | Dense event-level supervision | Unknown-motion 36.5% → 2.2%; long generation still one-template |
| v3 | 1.5B model, same data | Cleaner, varied short samples; long generation metronome-locked at 0.50s (597/600 scenes) |
| v4 | 4× data (400 edits), 1,677 steps | Validation loss 0.4500 → 0.4103; long generation still collapsed (94.6% of 811 scenes one repeated line) |
| v5 | 1,000 edits, 26,805 scenes, 20,636 train samples | Dataset complete; training + sampling test are the next step |

The recurring villain is not knowledge, it is **decoding**: greedy generation
self-reinforces a repetition lock. The cheapest untried lever is sampling
with a repetition penalty — bigger models and more data improved loss and
short samples without breaking the lock.

Full write-up: [`docs/EXPERIMENTS.md`](docs/EXPERIMENTS.md)

## Notebooks (synthetic, runnable anywhere)

| Notebook | What it does |
|---|---|
| [01 — Sequence Timing Model](notebooks/01_sequence_timing_model.ipynb) | PyTorch GRU learns event rhythm from synthetic sequences; watch greedy collapse into a metronome |
| [02 — Evaluation & Collapse](notebooks/02_evaluation_and_collapse.ipynb) | Behavioral metrics that catch degenerate generation: diversity, dominance, validity |

Open in Colab:

```text
https://colab.research.google.com/github/Abdulrahman-khyry/anime-edit-model/blob/main/notebooks/01_sequence_timing_model.ipynb
```

## What is NOT in this repo (on purpose)

- ❌ No source videos, frames, audio, or extracted datasets — the research
  corpus is third-party creative work and is not redistributed
- ❌ No trained adapters or weights
- ❌ No scraping/downloading tooling

The notebooks run on **synthetic sequences generated in-notebook**, so the
method is reproducible without touching anyone's work. See
[`docs/LEGAL_AND_DATA.md`](docs/LEGAL_AND_DATA.md).

## Status

Research in progress. The dataset pipeline and evaluation harness are the
mature parts; long-form generation quality is the open problem, and this
repo documents it instead of hiding it.
