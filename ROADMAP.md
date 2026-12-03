# Roadmap

Aggregate status across the four repositories. Updated by hand — it is deliberately **not**
synced from the private repos, so it cannot silently rot without someone noticing.

Each private repo keeps the authoritative detail in its own `PLAN.md` (scope, design
decisions) and `PROGRESS.md` (dated log).

**Last updated: 2026-08-05**

---

## Overall state

| Repo | Visibility | State |
|---|---|---|
| `plate-fdtd` | private | scaffolded, planned |
| `ir-estimation` | private | scaffolded, planned |
| **`modal-analysis`** | private | **all model lines trained and compared — 154 tests passing** |
| `structural-dynamics-portfolio` | public | scaffolded |

`modal-analysis` went first because its real measurement data already existed. That data turned
out to come from a **published, co-authored benchmark paper** ([Sci. Rep. **13**, 3261,
2023](https://doi.org/10.1038/s41598-023-30053-9)), so the structures can be described openly
here rather than vaguely.

### What is working in `modal-analysis`

- **A variable-projection Levenberg–Marquardt solver** for the modal model, with analytic
  Jacobians and an optional per-channel trigger delay fitted alongside the poles.
- **A synthetic generator** whose mode sets are checked against an SNR-aware identifiability
  guard, so no unrecoverable mode is ever planted as a label.
- **A simulated measurement chain** — finite-record leakage, a band-matched hammer, noise
  entering before the force division, delays, windows, mains interference — validated against a
  real FFT to 1 part in 10¹⁰.
- **Reproducible datasets** defined by a config and a seed rather than by a directory of files.
- **A scoring module** with detection tolerance in mode half-widths and damping conditioned on
  whether it is recoverable at all.

### Results so far

The uniform beam is confirmed as a textbook cantilever — six bending modes matching analytic theory to better than 2 %, and an absolute prediction from geometry alone landing within 2.6 %. That makes it a genuine correctness rung rather than a plausibility check.

On simulated data, every method scored once on the same held-out split:

| method | precision | recall | F1 | damping error |
|---|---|---|---|---|
| peak-picking | 0.347 | 0.642 | 0.256 | 0.29 |
| LSCF with a tuned stabilisation criterion | 0.421 | 0.342 | 0.337 | 0.174 |
| learned density map | 0.735 | 0.572 | 0.609 | 0.200 |
| learned reader of the stabilisation diagram | 0.800 | 0.710 | 0.721 | 0.173 |
| **learned detector on the FRF** | **0.920** | **0.733** | **0.795** | **0.083** |

Two findings worth stating on their own. The learned reader of the stabilisation diagram **more than doubles the F1 of the classical criterion it replaces** — same fits, same diagram, only the reading learned — which isolates the cost of that method's three hand-set thresholds. And on records carrying an unknown trigger delay, a detector followed by one least-squares refinement recovers the delay to about 25 µs and halves the damping error, reaching an accuracy previously only available from a criterion that found one mode in five.

**Not yet demonstrated on measured data.** Every number above is simulation, and the simulation generates responses from the same modal model the estimators assume. Independent validation is what `plate-fdtd` exists to provide.

---

## plate-fdtd

| # | Milestone | State |
|---|---|---|
| M1 | 1-D beam FDTD, NumPy reference | not started |
| M2 | 2-D plate, simply supported | not started |
| M3 | Convergence study | not started |
| M4 | Clamped + free boundary conditions | not started |
| M5 | Damping model | not started |
| M6 | PyTorch backend | not started |
| M7 | C backend + benchmark | not started |
| M8 | Measured-structure comparison | not started |
| M9 | Evaluation-set export | not started |

## ir-estimation

| # | Milestone | State |
|---|---|---|
| M1 | Excitation generators | not started |
| M2 | IR generators (linear) | not started |
| M3 | Hammerstein forward model | not started |
| M4 | SP baselines (incl. synchronized swept-sine) | not started |
| M5 | Dataset pipeline | not started |
| M6 | DNN v1 | not started |
| M7 | Nonlinear heads | not started |
| M8 | Robustness study | not started |
| M9 | Cross-domain eval | not started |

## modal-analysis

*Detail in the repo's own `PLAN.md`; this is the aggregate view.*

| # | Milestone | State |
|---|---|---|
| M1 | Synthetic FRF generator | **done** — guard-checked sampler; planted parameters recovered by the fit |
| M2 | VARPRO solver ported + improved | **done** — analytic Jacobians, LM damping, fitted delay |
| M3 | LSCF + stabilisation diagram | **next** — also a dependency of model line D |
| M4 | **Output parameterisation decided** | **done** — C as baseline, A and D compared, B dropped |
| M5 | Dataset pipeline | **done** — config + seed, on-demand, manifest, optional shards |
| M6 | DNN v1 (three lines: C, A, D) | not started |
| M7 | Hard cases (close modes, low SNR) | not started |
| M8 | Cross-domain eval | not started |

---

## Blocking decisions

These gate work downstream and are open right now.

| Decision | Repo | Blocks |
|---|---|---|
| `SNR_req` vs MAC — the one leg of the separability guard without measured numbers | `modal-analysis` | M6 hard cases |
| Learned refiner: imitation or end-to-end unrolled | `modal-analysis` | M7 |
| Nonlinear loudspeaker extensions (`Bl(x)`, `Kms(x)`, `Le(x)`) | `ir-estimation` | M7 |
| Number of nonlinear Hammerstein orders (2 or 3) | `ir-estimation` | M3, M7 |
| Fixed vs variable IR length / sample rate | `ir-estimation` | M5, M6 |
| Export format for the FDTD evaluation set | `plate-fdtd` | M9, both cross-domain evals |

### Resolved

| Decision | Outcome |
|---|---|
| MIMO in scope for modal analysis? | **Yes, from the start** — coincident modes are unidentifiable without it |
| Modal frequency axis | **Random band per sample, log-normalised** — makes the problem scale-invariant |
| Modal mode count | **Random `1…N_max`**, `N_max` ∈ {8, 10}; predicting the count is part of the task |
| Can residue phase separate coincident modes? | **No** — exactly degenerate. Mode shape (MIMO) is the separability axis |
| Damping range | **`ζ ∈ [0.002, 0.5]`** labelled; broader components present but unlabelled (ζ = 0.9 has no peak at all) |
| Modal grid size | **`N = 8192`** over 2 decades; `N_i = N_o` fixed at 4–5 |
| Modal pipeline | **Two-stage**: detector for poles → closed-form linear solve for residues → refinement. Residues never need initialising |
| How to synthesise FRFs | **Through a simulated measurement chain** with randomised record length — not directly onto the log grid |
| Detection tolerance | **In mode half-widths**, not Hz — scale-invariant, and narrow modes held to a tighter absolute standard |
| FRF convention | **Receptance**; measured mobility divided by `jω`, accelerance by `(jω)²`, on ingest |
| DNN output parameterisation | **C as baseline, A and D both built and compared; B dropped** |
| Missing `basics.py` / `tls` / `plts` | Rewritten from scratch as clean library code; no dependency on the originals |
| What can validate repeated roots? | **Only `plate-fdtd`** — beams are 1-D and the guitar has one microphone. Stated as a limitation |

---

## Constraints

- **Compute: Apple Silicon (MPS).** Models must stay modest in size; some CUDA-only PyTorch
  ops are unavailable. Dataset sizes and architectures are scoped accordingly. This is a real
  constraint on the work, not a footnote — it rules out the "just scale it up" answer and
  makes the inductive bias of each architecture matter more.
- **Beam measurements come from a published, co-authored paper**
  ([Sci. Rep. 13, 3261, 2023](https://doi.org/10.1038/s41598-023-30053-9)), so the structures
  and method can be described openly here. The acoustic guitar is still to be recorded, with a
  microphone only. An earlier third-party dataset was confidential and is not used anywhere.
  Raw data never enters git regardless of licence; figures and derived numbers only.
- **Damping ground truth has a floor.** Frequency survives almost any resolution, damping does
  not: at 0.2 points per linewidth a damping estimate is +139 % biased. Damping is therefore
  only ever reported where it is recoverable, and the excluded count is reported with it.
- **Private code.** This write-up must stand on its own.
