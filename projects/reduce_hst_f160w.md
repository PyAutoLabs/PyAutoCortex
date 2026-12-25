# reduce_hst_f160w — Validate PyAutoReduce on HST WFC3/IR F160W for three SLACS lenses

Project: reduce_hst_f160w
Issue: none

## Now

Wrapped up 2026-12-12 (done for now, stays in development/). Wave 1 complete: 1430 matches F814W, 0252 null, 0946 subhalo recovered at the F814W position and mass. Drizzled F160W is not publication quality (aliasing report); exposure-level fitting is the fix and resumes after the PyAutoReduce work. Results: wiki/project/results_summary.md; lessons: wiki/project/handoff_pyautoreduce.md.

## Runs


## Log

- 2026-12-12 — run — 422308 finished: aliasing: registration-first fit (--register), manifest lines 18-19 (submitted 2026-12-12) — tasks 18-19 COMPLETED (sacct)
- 2026-12-12 — run — 422308 submitted: aliasing: registration-first fit (--register), manifest lines 18-19 (submitted 2026-12-12)
- 2026-12-12 — run — 421935 finished: aliasing: long free-offset fits with and without free rotation, standard and deboxed, manifest lines 14-17 (submitted 2026-12-11; recorded 2026-12-12 from the journal) — tasks 14-17 COMPLETED (sacct)
- 2026-12-12 — run — 421935 submitted: aliasing: long free-offset fits with and without free rotation, standard and deboxed, manifest lines 14-17 (submitted 2026-12-11; recorded 2026-12-12 from the journal)
- 2026-12-12 — run — 421694 finished: aliasing: FLT fit with exposure 2-4 offsets free, standard and deboxed, manifest lines 12-13 (submitted 2026-12-10; recorded 2026-12-12 from the journal) — COMPLETED (journal)
- 2026-12-12 — run — 421694 submitted: aliasing: FLT fit with exposure 2-4 offsets free, standard and deboxed, manifest lines 12-13 (submitted 2026-12-10; recorded 2026-12-12 from the journal)
- 2026-12-12 — run — 421632 finished: aliasing test 2+4: 1430 core fits, 12 tasks (submitted 2026-12-10; recorded 2026-12-12 from the journal) — 12 tasks COMPLETED (sacct)
- 2026-12-12 — run — 421632 submitted: aliasing test 2+4: 1430 core fits, 12 tasks (submitted 2026-12-10; recorded 2026-12-12 from the journal)
- 2026-12-12 — run — 421320 finished — wall 26:53: wave 1 task 4 subhalo 2x2 grid, slacs0946+1006@f160w_legacy_rc (afterok 421319) — 4/4: 61.2 in the F814W subhalo cell (7.5e9 Msun); max 68.4 is an edge 8e11 halo, not real
- 2026-12-12 — run — 421157 finished — wall 31:27: wave 1 subhalo 2x2 grid, task 0 slacs0946+1006@f160w_lib (afterok 421156_0) — 0946 lib grid 4/4: max dlogZ 63.1, subhalo at F814W position, 1.1e10 Msun (F814W 84.3)
- 2026-12-11 — run — 421159 finished — wall 25:59: wave 1 subhalo 2x2 grid, task 2 slacs0252+0039@f160w_lib (afterok 421156_2) — 0252 lib grid 4/4: max dlogZ -0.4, null as F814W
- 2026-12-11 — run — 421158 finished — wall 23:45: wave 1 subhalo 2x2 grid, task 1 slacs1430+4105@f160w_lib (afterok 421156_1) — 1430 lib grid 4/4: max dlogZ 15.3 (F814W 0.3), probably drizzle aliasing
- 2026-12-11 — run — 421156 finished — wall 61:26: wave 1 F160W: SP->Pix1->Pix2->L->M chain, tasks 0-3 = {0946,1430,0252}@f160w_lib (PyAutoReduce default 0.065", empirical noise, STScI library PSF drizzled at lens; 1430 recentred on its light) + 0946@f160w_legacy (legacy F160W, own frame/PSF), slacs-bells-v3 base — all 4 tasks COMPLETED; task 3 (legacy) invalid: lens light off-centre, slope on prior floor; lib Einstein radii 1.464/1.466/1.021
- 2026-12-10 — run — 421319 finished — wall 36:13: wave 1 task 4 chain: slacs0946+1006@f160w_legacy_rc (legacy F160W cropped so lens light sits at origin) — Einstein radius 1.406, slope 2.20 (F814W 1.423, 2.29)
- 2026-12-09 — run — 421320 submitted: wave 1 task 4 subhalo 2x2 grid, slacs0946+1006@f160w_legacy_rc (afterok 421319)
- 2026-12-09 — run — 421319 submitted: wave 1 task 4 chain: slacs0946+1006@f160w_legacy_rc (legacy F160W cropped so lens light sits at origin)
- 2026-12-09 — run — 421160 failed — wall 0:55: wave 1 subhalo 2x2 grid, task 3 slacs0946+1006@f160w_legacy (afterok 421156_3) — cancelled by hand: parent legacy chain invalid (lens light off-centre); replaced by task 4 (421319/421320)
- 2026-12-08 — run — 421160 submitted: wave 1 subhalo 2x2 grid, task 3 slacs0946+1006@f160w_legacy (afterok 421156_3)
- 2026-12-08 — run — 421159 submitted: wave 1 subhalo 2x2 grid, task 2 slacs0252+0039@f160w_lib (afterok 421156_2)
- 2026-12-08 — run — 421158 submitted: wave 1 subhalo 2x2 grid, task 1 slacs1430+4105@f160w_lib (afterok 421156_1)
- 2026-12-08 — run — 421157 submitted: wave 1 subhalo 2x2 grid, task 0 slacs0946+1006@f160w_lib (afterok 421156_0)
- 2026-12-08 — run — 421156 submitted: wave 1 F160W: SP->Pix1->Pix2->L->M chain, tasks 0-3 = {0946,1430,0252}@f160w_lib (PyAutoReduce default 0.065", empirical noise, STScI library PSF drizzled at lens; 1430 recentred on its light) + 0946@f160w_legacy (legacy F160W, own frame/PSF), slacs-bells-v3 base
- 2026-12-07 — note — ledger opened
