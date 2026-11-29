# slacs_bells_subhalo_grid — Dark-subhalo 2x2 grid search on SLACS, BELLS and simulated lenses

Project: slacs_bells_subhalo_grid
Issue: none

## Now

All 62 lenses running: chain to mass_total[1], then a 2x2 dark-subhalo grid compared with mass_total[1] (workspace form; ST and subhalo[none] dropped 2026-11-27).

## Runs

- 417097 — open — ral — 2026-11-26 — SLaM chain, slacs0946+1006 (task 13) and slacs1430+4105 (task 32), ral 4 CPU numba
- 417099 — open — ral — 2026-11-26 — subhalo none + 2x2 grid, slacs0946+1006 (tasks 26-27), afterok 417097_13
- 417100 — open — ral — 2026-11-26 — subhalo none + 2x2 grid, slacs1430+4105 (tasks 64-65), afterok 417097_32
- 417110 — open — ral — 2026-11-27 — SLaM chain (setup=auto: SP on JAX, rest numba sparse 4 workers), 60 lenses, tasks 0-12,14-31,33-61
- 417112 — open — ral — 2026-11-27 — subhalo[1]_[grid] 2x2 dark NFW, same 60 lenses, aftercorr 417110
- 417761 — open — ral — 2026-11-29 — SLaM chain rerun after SuperLU SIGSEGV fix (PyAutoArray #723, 8d0e5bf1 in v2 base), resumes 16 crashed 417110 tasks 2,3,5,8,18,20,25,37,38,43,47,48,49,51,56,58
- 417777 — open — ral — 2026-11-29 — subhalo[1]_[grid] rerun after SuperLU SIGSEGV fix (PyAutoArray #723), resumes crashed grids 417112 tasks 0,4,6,7,9,14,17 and 417100_65 (slacs1430+4105, now task 32); no dependency, chains complete

## Log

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
