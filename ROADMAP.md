# Roadmap

Aggregate status across the four repositories. Updated by hand — it is deliberately **not**
synced from the private repos, so it cannot silently rot without someone noticing.

Each private repo keeps the authoritative detail in its own `PLAN.md` (scope, design
decisions) and `PROGRESS.md` (dated log).

**Last updated: 2026-07-29**

---

## Overall state

Everything is scaffolded. No implementation has started.

| Repo | Visibility | State |
|---|---|---|
| `plate-fdtd` | private | scaffolded |
| `ir-estimation` | private | scaffolded |
| `modal-analysis` | private | scaffolded |
| `structural-dynamics-portfolio` | public | scaffolded |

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
| M8 | Measured-beam comparison | not started |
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

| # | Milestone | State |
|---|---|---|
| M1 | Synthetic FRF generator | spec written, not implemented |
| M2 | Standard methods integrated | not started |
| M3 | Stabilisation diagram | not started |
| M4 | **Output parameterisation decided** | design doc written, **awaiting discussion** |
| M5 | Dataset pipeline | not started |
| M6 | DNN v1 | not started |
| M7 | Hard cases (close modes, low SNR) | not started |
| M8 | Cross-domain eval | not started |

---

## Blocking decisions

These gate work downstream and are open right now.

| Decision | Repo | Blocks |
|---|---|---|
| DNN output parameterisation for modal identification | `modal-analysis` | M6 onward |
| Damping range `ζ_min` — sets input length via `N ∝ 1/ζ_min` | `modal-analysis` | M1, M5 |
| Detection tolerance (decades vs mode half-widths) | `modal-analysis` | every metric |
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

---

## Constraints

- **Compute: Apple Silicon (MPS).** Models must stay modest in size; some CUDA-only PyTorch
  ops are unavailable. Dataset sizes and architectures are scoped accordingly. This is a real
  constraint on the work, not a footnote — it rules out the "just scale it up" answer and
  makes the inductive bias of each architecture matter more.
- **Measured beam data is not publishable.** Figures only; raw data never enters git.
- **Private code.** This write-up must stand on its own.
