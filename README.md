<!-- Copyright (c) 2026 Jean-Francois Brisson (Spark AI NLP) -->
<!-- SPDX-License-Identifier: AGPL-3.0-only -->
# Hold Steady — The Self-Observing Calibrator Game

You are the calibrator. A ring of 48 oscillators holds a thought; noise tears at it.
Watch it through your own noisy observation, apply the bounded correction, and hold
it steady — wave after wave, as the noise climbs the measured ladder.

Play it: open `index.html` in any browser. No build, no server, no install.

## How to play

- **The ring** is the thought: 48 oscillators around a golden honeycomb eye.
  Gold dots are where the thought should be; cyan dots are where it is.
- **Noise waves:** six waves on the measured sigma ladder —
  0.05, 0.10, 0.15, 0.20, 0.30, 0.40. Each wave is harder than the last.
- **Gain chips:** pick your correction gain, 0.25 to 8.0. The measured curve
  flattens at gain 4.0 — more gain past that buys almost nothing.
- **Two levers:** the gold anchor pad corrects drift; the cyan couple pad
  fights spread. One correction on both levers stabilizes the thought by
  8.4%, against 4.4% for either lever alone — the measured v0.2.0 result.
- **Score and streaks:** hold the thought high and the streak grows.
  Beat the machine's measured score if you can.

## The measured science behind the game

The game is built on the self-observing calibrator toy
([sparkainlp-x/self-observing-calibrator](https://github.com/sparkainlp-x/self-observing-calibrator)),
measured and pushed through v0.2.0:

- **v0.1.0 — 4/6 claims PASS.** The loop stabilizes the thought by 2.1%,
  just under the frozen 2.5% bar; it holds the target precisely.
- **v0.1.1 — 5/5 PASS.** Gain sweep: variance ratios
  0.988 → 0.979 → 0.967 → 0.959 for gains 0.25 → 0.5 → 1.0 → 2.0.
- **v0.1.2 — 5/5 PASS.** The curve flattens at gain 4.0 (ratio 0.956);
  gain 8.0 buys only another 0.0007. Ceiling about 0.955.
- **v0.2.0 — 5/6 PASS.** One correction on anchor *and* coupling:
  ratio 0.916, an 8.4% stabilization — the ceiling was a one-lever limit.
  The two levers act on independent variance components: drift for the
  anchor, spread for the coupling.

The one failure is kept in the record: the preregistration predicted the
coupling lever would help most at low noise. Measured, it helps most where
noise is worst. The prediction was backwards; the bar was not moved.

## What this is — and what it is not

- A **classical toy**: a ring of phase oscillators, geometric overlap,
  bounded corrections. D is geometric overlap, not consciousness.
- **Not** a claim about real minds, real brains, or living organisms.
- **Not** quantum mechanics, and not evidence about nature.

The framework behind it is published here:
<https://zenodo.org/records/24784428>

## Licence

Copyright (c) 2026 Jean-Francois Brisson (Spark AI NLP).
SPDX-License-Identifier: AGPL-3.0-only. See `LICENSE`.
