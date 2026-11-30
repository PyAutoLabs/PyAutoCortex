# galaxy_sightlines — Full line of sight of a strong lens: dark halos, galaxies, environment; external shear budget

Project: galaxy_sightlines
Issue: none

## Now

Just opened — nothing submitted yet.

## Runs


## Log

- 2026-11-29 — run — 417796 finished — wall 3:20: the same at SLACS-like redshifts, z_l 0.2, z_s 0.6; GPU array 0-19, one A100 each, at most 3 at a time; label population_frozen_zl0.2_zs0.6 — 20 of 20 tasks, 1,000 of 1,000 sightlines; everything: mean fitted shear 0.020, 1.3% above 0.1; no sample reaches the observed SLACS means bar Shajib 2021 for satellites (collected 2026-11-30)
- 2026-11-29 — run — 417795 finished — wall 5:11: stage 1 on the frozen lens environment (satellite survival 0.35, lens satellite fraction 0.16), z_l 0.5, z_s 1.0: 1,000 full-size sightlines (seeds 0-999, 20 tasks x 50), three cases each, fitted with the power law + shear and with the minimal line-of-sight model, fit tolerance 1e-7; GPU array 0-19, one A100 each, at most 3 at a time; label population_frozen_zl0.5_zs1.0 — 20 of 20 tasks, 1,000 of 1,000 sightlines; everything: mean fitted shear 0.041, 4.9% above 0.1; minimal model's gamma_LOS equals the standard shear to 0.004 at the median (collected 2026-11-30)
- 2026-11-29 — run — 417796 submitted: the same at SLACS-like redshifts, z_l 0.2, z_s 0.6; GPU array 0-19, one A100 each, at most 3 at a time; label population_frozen_zl0.2_zs0.6
- 2026-11-29 — run — 417795 submitted: stage 1 on the frozen lens environment (satellite survival 0.35, lens satellite fraction 0.16), z_l 0.5, z_s 1.0: 1,000 full-size sightlines (seeds 0-999, 20 tasks x 50), three cases each, fitted with the power law + shear and with the minimal line-of-sight model, fit tolerance 1e-7; GPU array 0-19, one A100 each, at most 3 at a time; label population_frozen_zl0.5_zs1.0
- 2026-11-29 — run — 417743 finished — wall 0:19: stage 1 step B at SLACS-like redshifts: fitted shear of 1,000 full-size sightlines at z_l 0.2, z_s 0.6 (seeds 0-999, 20 tasks x 50), three cases each, power law + shear refits from three starts, fit tolerance 1e-7; GPU array 0-19, one A100 each, at most 4 at a time; label population_zl0.2_zs0.6 — 20/20 tasks completed, 1,000/1,000 sightlines fitted, none failed; tasks took 0:13 to 0:19 on one A100 each, three at a time, the array 1:57 from first start to last end, about 5.5 GPU-hours
- 2026-11-28 — run — 417743 submitted: stage 1 step B at SLACS-like redshifts: fitted shear of 1,000 full-size sightlines at z_l 0.2, z_s 0.6 (seeds 0-999, 20 tasks x 50), three cases each, power law + shear refits from three starts, fit tolerance 1e-7; GPU array 0-19, one A100 each, at most 4 at a time; label population_zl0.2_zs0.6
- 2026-11-28 — run — 417590 finished — wall 0:28: stage 1 step B, the rest of the 1,000 sightlines: fitted shear of 900 full-size sightlines (seeds 100-999, 18 tasks x 50), three cases each, power law + shear refits from three starts, fit tolerance 1e-7; GPU array 2-19, one A100 each, at most 4 at a time — 18/18 tasks completed, 900/900 sightlines fitted, none failed; tasks took 0:21 to 0:28 on one A100 each, the array 2:01 from first start to last end, about 7.2 GPU-hours
- 2026-11-28 — run — 417590 submitted: stage 1 step B, the rest of the 1,000 sightlines: fitted shear of 900 full-size sightlines (seeds 100-999, 18 tasks x 50), three cases each, power law + shear refits from three starts, fit tolerance 1e-7; GPU array 2-19, one A100 each, at most 4 at a time
- 2026-11-27 — run — 417565 finished — wall 1:41: stage 1 step B CPU pilot: fitted shear of 50 full-size sightlines (5 tasks x 10), three cases each, fit tolerance 1e-7; CPU array 0-4, 8 cores each — 5/5 tasks completed, 50/50 sightlines fitted, none failed; median 421 s per sightline on 8 cores (tasks took 1:07 to 1:41)
- 2026-11-27 — run — 417564 finished — wall 1:55: stage 1 step A at full image size on a CPU node: offset starts, injected shears, one perturbing halo at five distances, three redshifts and three masses (part 3 at fit tolerance 1e-7); 8 cores, one job — 1/1 task completed, all three parts
- 2026-11-27 — run — 417555 finished — wall 0:26: stage 1 step B pilot: fitted shear of 100 sightlines (2 tasks x 50), three cases each, power law + shear refits from three starts; GPU array 0-1, one A100 each — 2/2 tasks completed, 100/100 sightlines fitted, none failed; median 22 s per sightline on one A100 (tasks took 0:26 and 0:24)
- 2026-11-27 — run — 417554 finished — wall 0:08: stage 1 step A at full image size: refits from offset starts, recovery of injected shears, one perturbing halo at five distances, three redshifts and three masses; one A100, one job — 1/1 task completed, all three parts; its validate_full.json was overwritten an hour later by the CPU job 417564 (same output path), the log is kept
- 2026-11-27 — run — 417565 submitted: stage 1 step B CPU pilot: fitted shear of 50 full-size sightlines (5 tasks x 10), three cases each, fit tolerance 1e-7; CPU array 0-4, 8 cores each
- 2026-11-27 — run — 417564 submitted: stage 1 step A at full image size on a CPU node: offset starts, injected shears, one perturbing halo at five distances, three redshifts and three masses (part 3 at fit tolerance 1e-7); 8 cores, one job
- 2026-11-27 — run — 417561 finished — wall 0:44: stage 1 timing on a CPU node: two full-size sightlines and the injected-shear check, 16 cores, one job; decides whether the population can run as a CPU array while the gpu partition is full — 1/1 task completed; one full-size sightline took 29 min on 16 cores (ray traces 37 s each, model evaluations 1.6 s each, fits up to 200 evaluations), the second sightline failed on a NaN fixed since; 21/21 injected-shear fits completed
- 2026-11-27 — run — 417561 submitted: stage 1 timing on a CPU node: two full-size sightlines and the injected-shear check, 16 cores, one job; decides whether the population can run as a CPU array while the gpu partition is full
- 2026-11-27 — run — 417555 submitted: stage 1 step B pilot: fitted shear of 100 sightlines (2 tasks x 50), three cases each, power law + shear refits from three starts; GPU array 0-1, one A100 each
- 2026-11-27 — run — 417554 submitted: stage 1 step A at full image size: refits from offset starts, recovery of injected shears, one perturbing halo at five distances, three redshifts and three masses; one A100, one job
- 2026-11-27 — note — Follow-up to check, separate from stage 1 (human): "my feeling is that we do need to be wary of big luminous galaxies being within 10″ to 20″ contributing to shears, albeit if this was really whats happening on real lenses we would have seen them but we should double check that."
- 2026-11-27 — note — ledger opened
