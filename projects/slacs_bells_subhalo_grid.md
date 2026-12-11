# slacs_bells_subhalo_grid — Dark-subhalo 2x2 grid search on SLACS, BELLS and simulated lenses

Project: slacs_bells_subhalo_grid
Issue: none

## Now

Restarted from scratch 2026-12-02 on library mains after the profile refactor (pinned base PyAuto_wt/slacs-bells-v3; SHAs in its SHAS.txt). Chain 418939 (62 tasks, 15 running at submission) and grids 418940, 418941, 418957-419016 (afterok per lens). Old RAL output moved to output_pre_refactor_20261201.

## Runs

- 418939 — open — ral — 2026-12-02 — SLaM chain from scratch on library mains of 2026-12-02 after the profile refactor (pinned PyAuto_wt/slacs-bells-v3), all 62 lenses, tasks 0-61, 4 CPU 16 GB
- 418940 — open — ral — 2026-12-02 — subhalo[1]_[grid] 2x2 dark NFW from scratch on slacs-bells-v3: 62 single-task jobs 418940, 418941, 418957-419016 (task 0, 1, 2-61), each afterok on its 418939 task
- 421400 — open — ral — 2026-12-09 — 2x2 subhalo grid slacs1451-0239 (afterok chain 421399_34)
- 421401 — open — ral — 2026-12-09 — 2x2 subhalo grid SDSSJ0237-0641 (afterok chain 421399_45)
- 421402 — open — ral — 2026-12-09 — resume grids that hit 120 h, 240 h walltime: tasks 1 slacs0029-0055, 25 slacs1205+4910, 43 SDSSJ0113+0250, 47 SDSSJ0755+3445, 56 SDSSJ2228+1205, 57 SDSSJ2342-0120
- 421403 — open — ral — 2026-12-09 — resume grid task 50 SDSSJ1110+2808, 240 h, afterany 419005_50
- 421495 — open — ral — 2026-12-10 — 2x2 subhalo grid slacs0728+3835 (afterok chain 421494_6)
- 421972 — open — ral — 2026-12-11 — SDSSJ1116+0915 (52) mass_total[1] rerun with observed positions in every chained PositionsLH; SP-light[1] reused
- 421973 — open — ral — 2026-12-11 — 2x2 subhalo grid SDSSJ1116+0915 (afterok chain 421972_52)

## Log

- 2026-12-11 — run — 421973 submitted: 2x2 subhalo grid SDSSJ1116+0915 (afterok chain 421972_52)
- 2026-12-11 — run — 421972 submitted: SDSSJ1116+0915 (52) mass_total[1] rerun with observed positions in every chained PositionsLH; SP-light[1] reused
- 2026-12-11 — run — 421399 finished: chain reruns slacs1451-0239 (34) and SDSSJ0237-0641 (45) from source_lp[1]: tight SP priors (mass centre, ell_comps, shear) and observed positions kept in every chained PositionsLH; replaces 421389_34/45 — chains done with tight SP priors: slacs1451-0239 ER 1.03, slope 2.18; SDSSJ0237-0641 ER 0.64, slope 1.75
- 2026-12-11 — run — 421496 failed: 2x2 subhalo grid SDSSJ1116+0915 (afterok chain 421494_52) — cancelled after 5.5 h: grid on SDSSJ1116+0915 mass_total[1] with slope at 1.5; human: rerun with observed positions
- 2026-12-11 — run — 421494 finished: chain reruns from source_lp[1] with tight SP priors (mass centre, ell_comps, shear): slacs0728+3835 (6) and SDSSJ1116+0915 (52), demagnified twice before — chains done: slacs0728+3835 mass_total[1] ER 1.21, slope 1.73 (not demagnified); SDSSJ1116+0915 mass_total[1] slope 1.500, ER 0.80 (still off)
- 2026-12-10 — run — 421496 submitted: 2x2 subhalo grid SDSSJ1116+0915 (afterok chain 421494_52)
- 2026-12-10 — run — 421495 submitted: 2x2 subhalo grid slacs0728+3835 (afterok chain 421494_6)
- 2026-12-10 — run — 421494 submitted: chain reruns from source_lp[1] with tight SP priors (mass centre, ell_comps, shear): slacs0728+3835 (6) and SDSSJ1116+0915 (52), demagnified twice before
- 2026-12-10 — run — 421393 failed: 2x2 subhalo grid SDSSJ1116+0915 (afterok chain 421389_52) — cancelled before start: SDSSJ1116+0915 chain demagnified
- 2026-12-10 — run — 421390 failed: 2x2 subhalo grid slacs0728+3835 (afterok chain 421389_6) — cancelled after 13 h: grid on the demagnified slacs0728+3835 mass_total[1]
- 2026-12-10 — run — 421389 failed: chain reruns after human review: slacs0728+3835 from mass_total[1] (demagnified), SDSSJ1116+0915 from source_pix[1] (demagnified), slacs1451-0239 and SDSSJ0237-0641 from source_lp[1] with observed positions kept in every chained PositionsLH (extra images) — task 6 slacs0728+3835 completed but mass_total[1] demagnified again (ER 0.699, slope 1.506, same as before); task 52 SDSSJ1116+0915 cancelled in light[1], source_pix[1] demagnified again (ER 0.823); human: cancel
- 2026-12-09 — run — 421403 submitted: resume grid task 50 SDSSJ1110+2808, 240 h, afterany 419005_50
- 2026-12-09 — run — 421402 submitted: resume grids that hit 120 h, 240 h walltime: tasks 1 slacs0029-0055, 25 slacs1205+4910, 43 SDSSJ0113+0250, 47 SDSSJ0755+3445, 56 SDSSJ2228+1205, 57 SDSSJ2342-0120
- 2026-12-09 — run — 421401 submitted: 2x2 subhalo grid SDSSJ0237-0641 (afterok chain 421399_45)
- 2026-12-09 — run — 421400 submitted: 2x2 subhalo grid slacs1451-0239 (afterok chain 421399_34)
- 2026-12-09 — run — 421399 submitted: chain reruns slacs1451-0239 (34) and SDSSJ0237-0641 (45) from source_lp[1]: tight SP priors (mass centre, ell_comps, shear) and observed positions kept in every chained PositionsLH; replaces 421389_34/45
- 2026-12-09 — run — 421392 failed: 2x2 subhalo grid SDSSJ0237-0641 (afterok chain 421389_45) — cancelled: chain task 421389_45 cancelled after 10 min to tighten SP priors; replaced by 421401
- 2026-12-09 — run — 421391 failed: 2x2 subhalo grid slacs1451-0239 (afterok chain 421389_34) — cancelled: chain task 421389_34 cancelled after 10 min to tighten SP priors; replaced by 421400
- 2026-12-09 — run — 421393 submitted: 2x2 subhalo grid SDSSJ1116+0915 (afterok chain 421389_52)
- 2026-12-09 — run — 421392 submitted: 2x2 subhalo grid SDSSJ0237-0641 (afterok chain 421389_45)
- 2026-12-09 — run — 421391 submitted: 2x2 subhalo grid slacs1451-0239 (afterok chain 421389_34)
- 2026-12-09 — run — 421390 submitted: 2x2 subhalo grid slacs0728+3835 (afterok chain 421389_6)
- 2026-12-09 — run — 421389 submitted: chain reruns after human review: slacs0728+3835 from mass_total[1] (demagnified), SDSSJ1116+0915 from source_pix[1] (demagnified), slacs1451-0239 and SDSSJ0237-0641 from source_lp[1] with observed positions kept in every chained PositionsLH (extra images)
- 2026-12-02 — note — I want to run from scratch having done a big refactor of the mass and light profile module, can you pull all main branches on RAL PYAuto and then restart these slacs_bells runs
- 2026-12-02 — run — 418940 submitted: subhalo[1]_[grid] 2x2 dark NFW from scratch on slacs-bells-v3: 62 single-task jobs 418940, 418941, 418957-419016 (task 0, 1, 2-61), each afterok on its 418939 task
- 2026-12-02 — run — 418939 submitted: SLaM chain from scratch on library mains of 2026-12-02 after the profile refactor (pinned PyAuto_wt/slacs-bells-v3), all 62 lenses, tasks 0-61, 4 CPU 16 GB
- 2026-11-29 — note — Rerun all from Pix1. cancel and delete old but dont start reruns
- 2026-11-29 — run — 417777 failed: subhalo[1]_[grid] rerun after SuperLU SIGSEGV fix (PyAutoArray #723), resumes crashed grids 417112 tasks 0,4,6,7,9,14,17 and 417100_65 (slacs1430+4105, now task 32); no dependency, chains complete — cancelled after 24 min, 2026-11-29 00:50, on the human's instruction
- 2026-11-29 — run — 417761 failed: SLaM chain rerun after SuperLU SIGSEGV fix (PyAutoArray #723, 8d0e5bf1 in v2 base), resumes 16 crashed 417110 tasks 2,3,5,8,18,20,25,37,38,43,47,48,49,51,56,58 — cancelled after 25 min, 2026-11-29 00:50, on the human's instruction
- 2026-11-29 — run — 417112 failed: subhalo[1]_[grid] 2x2 dark NFW, same 60 lenses, aftercorr 417110 — no grid completed: 7 died by worker SIGSEGV, 4 running and 49 pending tasks cancelled 2026-11-29 00:50
- 2026-11-29 — run — 417110 failed: SLaM chain (setup=auto: SP on JAX, rest numba sparse 4 workers), 60 lenses, tasks 0-12,14-31,33-61 — 43 chains completed, 16 died by worker SIGSEGV, task 26 cancelled 2026-11-29 00:50
- 2026-11-29 — run — 417100 failed: subhalo none + 2x2 grid, slacs1430+4105 (tasks 64-65), afterok 417097_32 — task 65 (slacs1430+4105 grid) died by worker SIGSEGV
- 2026-11-29 — run — 417099 failed: subhalo none + 2x2 grid, slacs0946+1006 (tasks 26-27), afterok 417097_13 — task 27 (slacs0946+1006 grid) died by worker SIGSEGV after 32 h on the old code
- 2026-11-29 — run — 417097 finished: SLaM chain, slacs0946+1006 (task 13) and slacs1430+4105 (task 32), ral 4 CPU numba — both chains completed 2026-11-27
- 2026-11-29 — run — 417777 submitted: subhalo[1]_[grid] rerun after SuperLU SIGSEGV fix (PyAutoArray #723), resumes crashed grids 417112 tasks 0,4,6,7,9,14,17 and 417100_65 (slacs1430+4105, now task 32); no dependency, chains complete
- 2026-11-29 — run — 417761 submitted: SLaM chain rerun after SuperLU SIGSEGV fix (PyAutoArray #723, 8d0e5bf1 in v2 base), resumes 16 crashed 417110 tasks 2,3,5,8,18,20,25,37,38,43,47,48,49,51,56,58
- 2026-11-27 — note — we dont need source_tune for this pipeline that was just to make 0946 really refined. So remove subhalo none and source tune, it should be closer to the default workspace pipeline
- 2026-11-27 — run — 417111 failed: subhalo[none], same 60 lenses, aftercorr 417110 — cancelled before starting: subhalo[none] dropped (with 417099_26, 417100_64)
- 2026-11-27 — run — 417112 submitted: subhalo[1]_[grid] 2x2 dark NFW, same 60 lenses, aftercorr 417110
- 2026-11-27 — run — 417111 submitted: subhalo[none], same 60 lenses, aftercorr 417110
- 2026-11-27 — run — 417110 submitted: SLaM chain (setup=auto: SP on JAX, rest numba sparse 4 workers), 60 lenses, tasks 0-12,14-31,33-61
- 2026-11-26 — run — 417100 submitted: subhalo none + 2x2 grid, slacs1430+4105 (tasks 64-65), afterok 417097_32
- 2026-11-26 — run — 417099 submitted: subhalo none + 2x2 grid, slacs0946+1006 (tasks 26-27), afterok 417097_13
- 2026-11-26 — run — 417097 submitted: SLaM chain, slacs0946+1006 (task 13) and slacs1430+4105 (task 32), ral 4 CPU numba
- 2026-11-26 — note — ledger opened
