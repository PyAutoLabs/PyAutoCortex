# erc_angular_structure — Measure angular mass structure in galaxies with Euclid strong lenses

Project: erc_angular_structure
Issue: none

## Now

Refit test done (results/geometry/refit/summary.md): stage 2 tension is largely the fit set-up; calibration must be built with the vis_pix pipeline and structured sources. Awaiting the human.

## Runs


## Log

- 2026-12-21 — run — 423958 finished — wall 0:39: refit of 200 real DR1 lenses with the stage 2 library pipeline (parametric source, exact DR1 lens light subtracted), 20 tasks x 10 — 200 of 200 refitted, 0 errors, 91 solved; catalogue masses rounder than parametric refit (e1 0.094 vs 0.137); parametric fit unstable on real sources
- 2026-12-21 — run — 423958 submitted: refit of 200 real DR1 lenses with the stage 2 library pipeline (parametric source, exact DR1 lens light subtracted), 20 tasks x 10
- 2026-12-21 — run — 423953 finished — wall 0:02: refit data extraction: DR1 vis_pix dataset and lens-light images for 200 primary lenses into bundle.npz — 200 of 200 extracted
- 2026-12-21 — run — 423953 submitted: refit data extraction: DR1 vis_pix dataset and lens-light images for 200 primary lenses into bundle.npz
- 2026-12-20 — run — 422946 finished — wall 2:47: geometry stage 2 DR1-matched calibration library, tasks 1-49: 30 lenses per cut-out, 1 CPU, 6 h; ~30 core-hours in all (commit 0638656) — tasks 1-49 complete; 1,500 of 1,500 lenses, 1,423 solved, 425 with start disagreement; 62 core-hours; pulled to ~/Code/PyAutoLabs/scratch/erc_geometry_stage2_ral
- 2026-12-20 — run — 422995 finished — wall 0:43: geometry stage 2 task 0, after the smoke job 422945 ends (resumes its per-lens JSONs) — task 0 complete, 30 lenses
- 2026-12-20 — run — 422945 finished — wall 0:15: geometry stage 2 smoke: task 0 alone, 15 min limit; first 4 lenses reproduce the laptop fits exactly (commit 0638656) — smoke test, timed out at its 15 min limit by design; 4 lenses reproduced the laptop; task 0 resumed in 422995
- 2026-12-20 — run — 422995 submitted: geometry stage 2 task 0, after the smoke job 422945 ends (resumes its per-lens JSONs)
- 2026-12-20 — run — 422946 submitted: geometry stage 2 DR1-matched calibration library, tasks 1-49: 30 lenses per cut-out, 1 CPU, 6 h; ~30 core-hours in all (commit 0638656)
- 2026-12-20 — run — 422945 submitted: geometry stage 2 smoke: task 0 alone, 15 min limit; first 4 lenses reproduce the laptop fits exactly (commit 0638656)
- 2026-11-26 — note — ledger opened
