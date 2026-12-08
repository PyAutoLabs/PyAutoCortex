# reduce_hst_f160w — Validate PyAutoReduce on HST WFC3/IR F160W for three SLACS lenses

Project: reduce_hst_f160w
Issue: none

## Now

Session 1 (laptop, 2026-12-07) done; project state in wiki/project/state.md. No RAL run yet.

## Runs

- 421156 — open — ral — 2026-12-08 — wave 1 F160W: SP->Pix1->Pix2->L->M chain, tasks 0-3 = {0946,1430,0252}@f160w_lib (PyAutoReduce default 0.065", empirical noise, STScI library PSF drizzled at lens; 1430 recentred on its light) + 0946@f160w_legacy (legacy F160W, own frame/PSF), slacs-bells-v3 base
- 421157 — open — ral — 2026-12-08 — wave 1 subhalo 2x2 grid, task 0 slacs0946+1006@f160w_lib (afterok 421156_0)
- 421158 — open — ral — 2026-12-08 — wave 1 subhalo 2x2 grid, task 1 slacs1430+4105@f160w_lib (afterok 421156_1)
- 421159 — open — ral — 2026-12-08 — wave 1 subhalo 2x2 grid, task 2 slacs0252+0039@f160w_lib (afterok 421156_2)
- 421160 — open — ral — 2026-12-08 — wave 1 subhalo 2x2 grid, task 3 slacs0946+1006@f160w_legacy (afterok 421156_3)

## Log

- 2026-12-08 — run — 421160 submitted: wave 1 subhalo 2x2 grid, task 3 slacs0946+1006@f160w_legacy (afterok 421156_3)
- 2026-12-08 — run — 421159 submitted: wave 1 subhalo 2x2 grid, task 2 slacs0252+0039@f160w_lib (afterok 421156_2)
- 2026-12-08 — run — 421158 submitted: wave 1 subhalo 2x2 grid, task 1 slacs1430+4105@f160w_lib (afterok 421156_1)
- 2026-12-08 — run — 421157 submitted: wave 1 subhalo 2x2 grid, task 0 slacs0946+1006@f160w_lib (afterok 421156_0)
- 2026-12-08 — run — 421156 submitted: wave 1 F160W: SP->Pix1->Pix2->L->M chain, tasks 0-3 = {0946,1430,0252}@f160w_lib (PyAutoReduce default 0.065", empirical noise, STScI library PSF drizzled at lens; 1430 recentred on its light) + 0946@f160w_legacy (legacy F160W, own frame/PSF), slacs-bells-v3 base
- 2026-12-07 — note — ledger opened
