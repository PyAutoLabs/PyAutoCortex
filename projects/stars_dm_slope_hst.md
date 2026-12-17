# stars_dm_slope_hst — Can HST imaging of SLACS-like lenses constrain a stars plus gNFW inner slope

Project: stars_dm_slope_hst
Issue: none

## Now

EP pilots rerunning on RAL since 2026-12-17 with the fixed PyAutoFit: 422662 (HST, slope 1.5) and 422663 (Euclid, slope 1.0), five lenses each. When they finish, compare each with the product of the same five one-by-one fits. The information test and the one-by-one fits are complete.

## Runs

- 422662 — open — ral — 2026-12-17 — EP pilot rerun on fixed PyAutoFit: hst_info_v1 slope 1.5, 5 lenses, n_live 400, max 4 sweeps, 48 h (private PyAutoFit bd7ace951 = main bbe44f5a2 + PR 1867, tag suffix fix3, hpc/batch_cpu/ep_pilot)
- 422663 — open — ral — 2026-12-17 — EP pilot rerun on fixed PyAutoFit: euclid_info_v1 slope 1.0, 5 lenses, n_live 400, max 4 sweeps, 24 h (private PyAutoFit bd7ace951 = main bbe44f5a2 + PR 1867, tag suffix fix3, hpc/batch_cpu/ep_pilot)

## Log

- 2026-12-17 — run — 422663 submitted: EP pilot rerun on fixed PyAutoFit: euclid_info_v1 slope 1.0, 5 lenses, n_live 400, max 4 sweeps, 24 h (private PyAutoFit bd7ace951 = main bbe44f5a2 + PR 1867, tag suffix fix3, hpc/batch_cpu/ep_pilot)
- 2026-12-17 — run — 422662 submitted: EP pilot rerun on fixed PyAutoFit: hst_info_v1 slope 1.5, 5 lenses, n_live 400, max 4 sweeps, 48 h (private PyAutoFit bd7ace951 = main bbe44f5a2 + PR 1867, tag suffix fix3, hpc/batch_cpu/ep_pilot)
- 2026-12-12 — run — 422310 finished: EP plan arm 2 pilot rerun of 421938 at 14 h: ep_fit.py on hst_info_v1 slope 1.5, 5 lenses (A,B,C,F,A r0-r1), n_live 400, max 2 sweeps (hpc/batch_cpu/ep_pilot --time=14:00:00); same output folder, so finished factor searches can be reused — exit 0 at 12:13 (EP summary 37.4 min, finished factor searches reused); log summary: shared slope 1.2171 +- 0.1977 (truth 1.5, pull -1.43), factors healthy 5/5, slope reverted every sweep on B_g15_r0, C_g15_r0, A_g15_r1; PriorFactor flags BAD_PROJECTION 4, NO_CHANGE 1, SUCCESS 37; output output/hst_info_v1/ep/ep_g15_n5_live400_s1
- 2026-12-12 — run — 422310 submitted: EP plan arm 2 pilot rerun of 421938 at 14 h: ep_fit.py on hst_info_v1 slope 1.5, 5 lenses (A,B,C,F,A r0-r1), n_live 400, max 2 sweeps (hpc/batch_cpu/ep_pilot --time=14:00:00); same output folder, so finished factor searches can be reused
- 2026-12-11 — run — 421938 failed — wall 12:00: EP plan arm 2 pilot: ep_fit.py on hst_info_v1 slope 1.5, 5 lenses (A,B,C,F,A r0-r1), n_live 400, max 2 sweeps, 12 h (hpc/batch_cpu/ep_pilot) — CANCELLED DUE TO TIME LIMIT at 22:57; six factor searches finished, log ends inside a further EP factor step on A_g15_r1; no EP summary line written
- 2026-12-11 — run — 421939 finished — wall 2:54: EP plan arm 2 pilot: ep_fit.py on euclid_info_v1 slope 1.0 (the control), 5 lenses, n_live 400, max 4 sweeps, 4 h (hpc/batch_cpu/ep_pilot) — exit 0; log summary: shared slope 1.0100 +- 0.5196 (truth 1.0, pull +0.02), factors healthy 0/5, slope reverted every sweep on B_g10_r0 and C_g10_r0, EP warned STALE FACTORS (PriorFactor39 never updated; 1 BAD_PROJECTION); output output/euclid_info_v1/ep/ep_g10_n5_live400_s1
- 2026-12-11 — run — 421939 submitted: EP plan arm 2 pilot: ep_fit.py on euclid_info_v1 slope 1.0 (the control), 5 lenses, n_live 400, max 4 sweeps, 4 h (hpc/batch_cpu/ep_pilot)
- 2026-12-11 — run — 421938 submitted: EP plan arm 2 pilot: ep_fit.py on hst_info_v1 slope 1.5, 5 lenses (A,B,C,F,A r0-r1), n_live 400, max 2 sweeps, 12 h (hpc/batch_cpu/ep_pilot)
- 2026-12-10 — run — 421579 finished — wall 1:14: EP plan arm 1: one-by-one free fits on the other 79 hst_info_v1 datasets (indices 171-249, stage oneby_hst) — 79/79 COMPLETED (0.6-1.2 h); with 421498 all 80 hst_info_v1 fits healthy (max image log L -1.81 to above the Map 1 truth log L)
- 2026-12-10 — run — 421500 finished — wall 0:26: EP plan arm 1: one-by-one free fits on the other 79 euclid_info_v1 datasets (indices 251-329, stage oneby_euclid; Euclid control) — 79/79 COMPLETED; with 421499 all 80 euclid_info_v1 fits healthy (max image log L -0.75 to above the Map 1 truth log L)
- 2026-12-10 — run — 421579 submitted: EP plan arm 1: one-by-one free fits on the other 79 hst_info_v1 datasets (indices 171-249, stage oneby_hst)
- 2026-12-10 — run — 421498 finished — wall 0:46: pilot: EP plan arm 1, one-by-one free fit (P1-inv, r_s truth, n_live 400) on hst_info_v1 A_g10_r0 (index 170, stage oneby_hst) — 1/1 COMPLETED in 45.9 min; max image log L 0.62 above the Map 1 truth log L
- 2026-12-10 — run — 421500 submitted: EP plan arm 1: one-by-one free fits on the other 79 euclid_info_v1 datasets (indices 251-329, stage oneby_euclid; Euclid control)
- 2026-12-10 — run — 421499 finished — wall 0:08: pilot: EP plan arm 1, one-by-one free fit (P1-inv, r_s truth, n_live 400) on euclid_info_v1 A_g10_r0 (index 250, stage oneby_euclid; Euclid control) — 1/1 COMPLETED in 8.4 min; max image log L 0.16 below the Map 1 truth log L
- 2026-12-10 — run — 421499 submitted: pilot: EP plan arm 1, one-by-one free fit (P1-inv, r_s truth, n_live 400) on euclid_info_v1 A_g10_r0 (index 250, stage oneby_euclid; Euclid control)
- 2026-12-10 — run — 421498 submitted: pilot: EP plan arm 1, one-by-one free fit (P1-inv, r_s truth, n_live 400) on hst_info_v1 A_g10_r0 (index 170, stage oneby_hst)
- 2026-12-10 — note — EP plan approved as drafted (wiki/project/2026-12-10-ep-plan.md): one-by-one free fits on hst_info_v1 and the Euclid control euclid_info_v1 as the exact reference, then an EP pilot, then EP on 4 sets of 40
- 2026-12-10 — result — For a true input slope of 1.0, the lenses infer a group population slope of around 0.7; there does seem to be a bias or uncertainty around the NFW which tends to more cored profiles. I guess the posterior for a slope of 1.0 and for shallower cored profiles effectively doesn't change. For an input slope of 1.5, which is steeper and changes the lensing, good constraints are feasible. This means if there were one genuine slope throughout we could confidently distinguish these two solutions, but we would need to be aware that estimates below 1.0 probably have a larger error.
- 2026-12-09 — run — 421380 finished — wall 5:35: resume: F_g15_r9 (index 169), the last info_seeded dataset without a complete seeded profile after 421049 — 1/1 task COMPLETED; F_g15_r9 profile complete; all 80 hst_info_v1 datasets now have a complete map and seeded profile (pulled 2026-12-10)
- 2026-12-09 — run — 421380 submitted: resume: F_g15_r9 (index 169), the last info_seeded dataset without a complete seeded profile after 421049
- 2026-12-07 — run — 421049 finished — wall 11:00: resume: the 23 info_seeded datasets without a complete map and seeded profile after 419938 and 420159 (indices 123-129, 141, 151-152, 157-169; B_g15_r3-9, C_g15_r1, F_g10_r1-2, r7-9, all F_g15) — 23/23 tasks COMPLETED; 22 datasets complete, F_g15_r9 (index 169) stopped at the 11 h budget in the passes after the polish (map complete, profile not); 79/80 datasets now have a complete map and seeded profile
- 2026-12-07 — run — 421049 submitted: resume: the 23 info_seeded datasets without a complete map and seeded profile after 419938 and 420159 (indices 123-129, 141, 151-152, 157-169; B_g15_r3-9, C_g15_r1, F_g10_r1-2, r7-9, all F_g15)
- 2026-12-05 — run — 419938 failed — wall 11:49: information test: Map 1, seeded slope profile and direction search on the 78 hst_info_v1 datasets not piloted (indices 91-119, 121-169) — 70/78 tasks COMPLETED, 8 FAILED at the 11:49 limit (indices 124, 127, 128, 159-161, 163, 167); after 420159, 57/80 datasets have a complete map and seeded profile, 23 do not (indices 123-129, 141, 151-152, 157-169), F_g15_r9 map incomplete
- 2026-12-04 — run — 420159 finished — wall 6:55: resume: the 9 info_seeded tasks of 419938 that reached the 11 h budget without completing (indices 94-96, 98, 100-104; A_g10_r4-6, r8, A_g15_r0-4) — 9/9 tasks COMPLETED (0.2-6.9 h)
- 2026-12-04 — run — 420159 submitted: resume: the 9 info_seeded tasks of 419938 that reached the 11 h budget without completing (indices 94-96, 98, 100-104; A_g10_r4-6, r8, A_g15_r0-4)
- 2026-12-03 — run — 419938 submitted: information test: Map 1, seeded slope profile and direction search on the 78 hst_info_v1 datasets not piloted (indices 91-119, 121-169)
- 2026-12-03 — run — 419784 finished — wall 1:11: pilot: direction-search stage of slope_profile.py --from-map, resumed on the complete seeded profiles of A_g10_r0 and B_g15_r0 (indices 90, 120) — 2/2 complete (direction stage 33 and 71 min, peak 2.9 GB); near the peak both profiles at or above every earlier one; B_g15_r0 slopes 0-0.2 (7-29 below the peak) gained 5-8.6 and were still moving at the 15-round cap; A_g10_r0 gained 0.36-0.43 at slopes 0.1-0.2
- 2026-12-03 — run — 419784 submitted: pilot: direction-search stage of slope_profile.py --from-map, resumed on the complete seeded profiles of A_g10_r0 and B_g15_r0 (indices 90, 120)
- 2026-11-30 — run — 417794 finished — wall 2:09: pilot: map-seeded slope profiles (slope_profile.py --from-map) on A_g10_r0 and B_g15_r0, whose maps exist (indices 90, 120) — 2/2 seeded profiles complete (profile stage 48 min and 129 min, peak 3.1 GB); A_g10_r0 passes all checks, B_g15_r0 lower than the 417659 profile at 8 slopes incl. the peak (by 0.18)
- 2026-11-29 — run — 417794 submitted: pilot: map-seeded slope profiles (slope_profile.py --from-map) on A_g10_r0 and B_g15_r0, whose maps exist (indices 90, 120)
- 2026-11-28 — run — 417659 finished — wall 4:52: pilot: slope profiles with f_dm free (slope_profile.py), realisation 0 of each of the 8 lenses (indices 90, 100, ..., 160) — 8/8 profiles complete, 2.7-4.9 h each, peak 3.1 GB
- 2026-11-28 — run — 417602 finished — wall 2:15: free fits n_live 400, the 78 not in the pilot (indices 10-14, 16-71, 73-89): P1-inv, P1p-f-inv, P1 on 9 mocks, 3 seeds — 78/78 completed, 0.4-2.2 h each, peak 5.8 GB
- 2026-11-28 — run — 417595 finished — wall 0:18: reference fits, the 7 mocks not in the pilot (campaign indices 1-2, 4-8) — 7/7 completed, 14-18 min each, peak 5.6 GB
- 2026-11-28 — run — 417659 submitted: pilot: slope profiles with f_dm free (slope_profile.py), realisation 0 of each of the 8 lenses (indices 90, 100, ..., 160)
- 2026-11-28 — run — 417602 submitted: free fits n_live 400, the 78 not in the pilot (indices 10-14, 16-71, 73-89): P1-inv, P1p-f-inv, P1 on 9 mocks, 3 seeds
- 2026-11-28 — run — 417595 submitted: reference fits, the 7 mocks not in the pilot (campaign indices 1-2, 4-8)
- 2026-11-28 — run — 417576 finished — wall 5:15: pilot slice: information-test likelihood maps A_g10_r0 and B_g15_r0 (indices 90, 120) — 2/2 maps complete, 3.0 h and 5.2 h, peak 2.9 GB
- 2026-11-27 — run — 417573 finished — wall 1:23: pilot slice: free fits n_live 400, P1-inv on A, P1 on A, P1-inv on I (indices 9, 15, 72) — 3/3 tasks completed, 1.0-1.4 h each, peak 5.9 GB
- 2026-11-27 — run — 417571 finished — wall 0:14: pilot slice: reference fits, mocks A and F (campaign indices 0, 3) — 2/2 tasks completed (ref_A, ref_F), 13-14 min each, peak 5.7 GB
- 2026-11-27 — run — 417576 submitted: pilot slice: information-test likelihood maps A_g10_r0 and B_g15_r0 (indices 90, 120)
- 2026-11-27 — run — 417573 submitted: pilot slice: free fits n_live 400, P1-inv on A, P1 on A, P1-inv on I (indices 9, 15, 72)
- 2026-11-27 — run — 417571 submitted: pilot slice: reference fits, mocks A and F (campaign indices 0, 3)
- 2026-11-27 — note — ledger opened
