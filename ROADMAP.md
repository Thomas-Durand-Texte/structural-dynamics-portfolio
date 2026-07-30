# Roadmap

Aggregate status across the four repositories. Updated by hand — it is deliberately **not**
synced from the private repos, so it cannot silently rot without someone noticing.

Each private repo keeps the authoritative detail in its own `PLAN.md` (scope, design
decisions) and `PROGRESS.md` (dated log).

**Last updated: 2026-07-30**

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

| # | Milestone | State |
|---|---|---|
| M1 | Synthetic FRF generator | spec written, not implemented |
| M2 | Supplied VARPRO solver ported + improved | not started |
| M3 | Stabilisation diagram | not started |
| M4 | **Output parameterisation decided** | direction agreed (detection + damping×multiplicity anchors); not locked |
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
| Detection tolerance (decades vs mode half-widths) | `modal-analysis` | every metric |
| Mobility or receptance convention (affects the `LR` residual term) | `modal-analysis` | M1, M2 |
| `basics.py` / `tls` / `plts` not supplied with the modal code | `modal-analysis` | M2 |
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

---

## Constraints

- **Compute: Apple Silicon (MPS).** Models must stay modest in size; some CUDA-only PyTorch
  ops are unavailable. Dataset sizes and architectures are scoped accordingly. This is a real
  constraint on the work, not a footnote — it rules out the "just scale it up" answer and
  makes the inductive bias of each architecture matter more.
- **Measurements are recorded fresh for this project** (beam, acoustic guitar) so they are
  ours to publish. Third-party measurements are confidential and are not used. Raw data never
  enters git regardless of licence; figures only.
- **Private code.** This write-up must stand on its own.
