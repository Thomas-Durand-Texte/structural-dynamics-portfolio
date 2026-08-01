# Plate Vibration: Simulation, Impulse Response Estimation, and Modal Analysis

A three-part project on the dynamics of vibrating plates — a physics simulator built from
scratch, and two inverse problems solved twice each: once with established signal-processing
methods, once with a neural network trained from scratch on synthetic data.

This repository is the **write-up**: the method, the figures, and an honest account of where
each approach wins and where it doesn't. The implementation lives in private repositories.

> **Work in progress.** Sections marked *planned* have no results behind them yet; *in
> progress* means code exists and is tested but the headline results are not final. Every
> number produced by a non-converged run is tagged `[PROVISIONAL]` and the tag is removed only
> when the result is locked. Live status: [`ROADMAP.md`](ROADMAP.md).

---

## The three parts

### 1. FDTD simulation of a vibrating plate — *planned*

An explicit finite-difference time-domain solver for the Kirchhoff–Love thin plate equation,
written from scratch and validated where an exact answer exists.

```
ρh ∂²w/∂t² + D ∇⁴w = f(x, y, t)
```

**What makes this a real validation rather than a plausibility check:** the simply supported
rectangular plate has closed-form modal frequencies, so the simulated FRF can be compared
against an exact answer, mode by mode, and the error can be shown to converge at the expected
rate under grid refinement. Clamped and free boundaries — which have no closed form — are
checked against published tabulated frequency parameters. Free edges are the hardest case and
the most likely to expose a scheme error.

The same scheme is implemented twice, in **C** (driven from Python) and in **PyTorch**, and
benchmarked head to head. The hypothesis going in: the biharmonic stencil is a fixed
convolution kernel, so PyTorch should dominate on *batched* generation across many plate
configurations, while C should win single-run latency and memory. If that holds, the answer is
"use both, for different jobs".

### 2. Impulse response estimation — *planned*

Recovering an impulse response from a measured excitation/response pair, with a twist: the
target is not just the **linear** IR but the first **2–3 nonlinear (Hammerstein) kernels**.

This makes the comparison unusually clean. Novak's **synchronized swept-sine** method
*analytically* separates exactly these higher-harmonic responses — so the classical baseline
and the neural network produce the same quantity from the same data. Neither is a strawman.
The interesting question is what happens away from the sweep's home ground: at low SNR, under
clipping, and with excitations the analytic method wasn't designed for.

A design constraint worth stating, because getting it wrong invalidates the whole exercise:
if the simulated measurement chain includes a sensor response, that sensor must be baked into
the *target* too. A general-purpose model cannot invert an unknown sensor; asking it to would
make the learning problem ill-posed.

### 3. Modal analysis — *in progress*

Identifying natural frequencies, damping ratios, and residues from FRFs. The classical side
is well-trodden — peak-picking, circle fit, rational fraction polynomials, LSCF with
stabilisation diagrams. The neural side is not, and the reason is structural:

**the number of modes varies per case, and the answer is an unordered set.** That is the same
shape as an object detection problem, with the frequency axis in place of the image.

Three output designs will be built and compared on identical data: a **dense density map** as
the baseline, a **detection head** with anchors indexed by damping so that narrow and broad
modes get separate predictors, and a network that learns to **read a stabilisation diagram** —
automating the one step of the classical workflow that is still done by eye. The detection
head's confidence-versus-frequency output is itself a learned stabilisation diagram, directly
comparable to the classical one.

If the simplest of the three wins, that is the result and it will be reported as such. It very
nearly did: the density map — the baseline the other two exist to beat — already exceeds the
tuned classical estimator by **43 % on F1**. The detection head then beats *it* by a further
11 %, and the reason is specific rather than generic. Its anchors are indexed by damping, so a
two-decade regression becomes "which band, plus a small correction"; damping error falls from
34 % to 27 % exactly as that design predicted.

<p align="center">
  <img src="docs/figures/modal_line_c_training.png" width="960" alt="Training curves, validation F1 against the classical baselines, and learning curve">
</p>

<sub><b>Density map.</b> Left: train and validation loss diverge from about step 2650 — the point past which training
longer stops helping. Middle: validation F1 against the two classical baselines (dashed); the
best checkpoint is at step ~2000, not the last, and is the one kept. Right: the learning curve,
which is the informative one — <b>validation F1 is flat against training-set size while training
F1 falls from 0.81 to 0.39</b>. More data does not help this model. That is a far more useful
thing to know than a single headline number, and it says the next gain has to come from capacity,
representation or the output design rather than from a bigger dataset. The detection head, by
contrast, is still improving with data — so its numbers are marked provisional while the density
map's are not.</sub>

**It loses on damping**, though, and by a wide margin: 29 % against 15 % for the tuned
classical fit and 4 % for the strict one. That split is consistent and it points somewhere
specific — a network is good at *finding* modes, a parametric fit is good at *measuring* them.
So the pipeline is not "replace the classical method" but "let the network supply what the
classical method cannot: the initial guess". The classical solver here is a variable-projection
Levenberg–Marquardt fit whose one un-automated input is the starting pole set, historically
typed in by hand.

Where a learned method should earn its keep is the regime classical methods handle worst:
closely-spaced modes, high modal overlap, and low SNR.

### How each method actually works

<p align="center">
  <img src="docs/figures/method_pipelines.png" width="960" alt="Block diagram of the four identification pipelines">
</p>

<sub>Every method turns the same measured FRF into a list of modes, and the last box in each row
is the step that limits it. Peak-picking has no notion of confidence, so every local maximum
becomes a detection. LSCF over-produces candidates deliberately and then filters them with three
hand-set thresholds — the step this project is trying to automate. The two learned lines share a
front end and differ only in how they express the output.</sub>

### One worked example

<p align="center">
  <img src="docs/figures/method_example.png" width="960" alt="All methods applied to the same simulated measurement">
</p>

<sub><b>Top:</b> one simulated measurement — 5 true modes, 46 dB SNR. Peak-picking returns
<b>30 detections</b>, most of them ripple in the broad anti-resonance above 3 kHz; LSCF returns 3,
all real, but misses two. <b>Middle:</b> the stabilisation diagram LSCF actually filters —
physical poles form vertical columns that persist as model order rises, computational ones
scatter. Reading this panel is the step still done by eye, and the target of one of the three
learned designs. <b>Bottom:</b> damping, where both classical methods go furthest wrong. Neither
finds the lowest mode, which at ζ ≈ 50 % is so heavily damped it has barely any peak to find —
a fair example of a mode that is labelled but barely observable.</sub>

**The classical side is measured, not assumed.** On identical simulated measurements, held out
from any tuning:

| method | precision | recall | F1 | median damping error |
|---|---|---|---|---|
| naive peak-picking | 0.336 | 0.632 | 0.252 | 27 % |
| LSCF, strict stabilisation | 0.386 | 0.195 | 0.235 | **4 %** |
| LSCF, tuned stabilisation | 0.452 | 0.357 | 0.356 | 15 % |
| learned **density map** (the simplest of the three) | 0.532 | 0.605 | 0.508 | 34 % |
| learned **detection head**, damping anchors `[PROVISIONAL]` | **0.624** | 0.606 | **0.562** | 27 % |

The gap between the two LSCF rows is the interesting part, and it is the thing worth
automating. The stabilisation diagram is filtered by three hand-set thresholds; tightening them
buys the best damping accuracy measured anywhere in this project — **4 %** — while finding only
a fifth of the modes, and loosening them nearly doubles recall at three times the damping
error. There is no principled way to choose. That judgement call is currently made by eye, and
removing it is what a learned pole-selector is *for*.

**A limit worth stating early.** Frequency and damping are not equally recoverable. Frequency
survives almost any measurement resolution; damping does not — with a record giving only 0.2
points per linewidth, a damping estimate is **139 % too high**, and it fails in that direction
because truncating a decay broadens the peak. So damping is only ever reported where it is
recoverable, never averaged across resolved and unresolved modes.

---

## The validation ladder

The two learned models are trained entirely on **cheap analytic synthetic data** — damped
sinusoids, IIR-derived responses, exponentially-decaying room impulse responses, modal FRFs.
They are then tested on progressively less friendly data:

| Rung | Data | Tests |
|---|---|---|
| 1 | Analytic synthetic (in-distribution) | Does it learn at all? |
| 2 | **FDTD-simulated plates** — part 1 | Does it survive physically consistent data it never saw? |
| 3 | **Measured structures** — real sensors, real noise | Does it transfer to reality? |

Rung 2 is why the simulator matters beyond being a project in its own right: it produces data
that is physically correct but generated by a completely different process from the training
set. A model that only learned the quirks of its data generator fails there.

Rung 3 uses two cantilever beams from a **published, co-authored benchmark study** comparing
digital image correlation, deflectometry and digital holography against an accelerometer and a
laser vibrometer ([Sci. Rep. **13**, 3261, 2023](https://doi.org/10.1038/s41598-023-30053-9)) —
a uniform beam for the clean, near-analytic case, and an **acoustic black hole** beam, whose
power-law thickness taper concentrates energy at the tip and produces exactly the dense,
overlapping, widely-damped spectrum that classical methods handle worst. Sharp taps on an
acoustic guitar will be recorded to add a purely acoustic case.

The uniform beam is what makes rung 3 a *correctness* check rather than a plausibility one: its
first six bending modes match clamped-free theory to better than 2 %, and a prediction from
geometry and material properties alone lands within 2.6 % of the measured fundamental. Raw
recordings stay out of the repositories; figures and derived metrics are published here.

---

## Code

The implementation lives in three private repositories: `plate-fdtd`, `ir-estimation`, and
`modal-analysis`. Each is a self-contained Python project (`uv` · `ruff` · `pytest` · CI) with
its own plan and progress log.

Because the code is not public, this page carries the burden of proof: method detail,
parameters, and figures sufficient to judge the work on its merits.

## Progress

Live status across all four repositories: **[`ROADMAP.md`](ROADMAP.md)**

## License

Text and figures: [CC BY 4.0](LICENSE).
