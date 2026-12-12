# reduce_hst_f814w — PyAutoReduce HST F814W validation on three SLACS lenses, pixels to subhalo detection

Project: reduce_hst_f814w
Issue: none

## Now

Wave 1 (noise) done: default reduction = PyAutoReduce defaults + empirical noise (0946 dlogZ 84.3, inside the reseed scatter; 1430/0252 null). Wave 2 (PSF: focus-matched STScI library, STARRED) submitted 2026-12-08, tasks 9-14, chain 421143, grids 421144-421149.

## Runs

- 421147 — open — ral — 2026-12-08 — wave 2 subhalo 2x2 grid, task 12 slacs0946+1006@psf_starred (afterok 421143_12)
- 422307 — open — ral — 2026-12-12 — 1430 @empirical_blur0375 chain (task 16): our data blurred σ=0.375 px, tests smoothing in the original

## Log

- 2026-12-12 — note — James, 2026-12-12: I want us to begin to wrap up, I am going to next work on us building all we've learned into PyAutoReduce as various ways including a autoreduce_assistant. Keep the runs going but their analysis and interrpetation will likely follow after this formalising. Then: Move to complete/
- 2026-12-12 — run — 421149 finished — wall 58:04: wave 2 subhalo 2x2 grid, task 14 slacs0252+0039@psf_starred (afterok 421143_14)
- 2026-12-12 — run — 421148 finished — wall 45:33: wave 2 subhalo 2x2 grid, task 13 slacs1430+4105@psf_starred (afterok 421143_13)
- 2026-12-12 — run — 421146 finished — wall 55:26: wave 2 subhalo 2x2 grid, task 11 slacs0252+0039@psf_stdpbf (afterok 421143_11)
- 2026-12-12 — run — 421145 finished — wall 43:11: wave 2 subhalo 2x2 grid, task 10 slacs1430+4105@psf_stdpbf (afterok 421143_10)
- 2026-12-12 — run — 421144 finished — wall 54:39: wave 2 subhalo 2x2 grid, task 9 slacs0946+1006@psf_stdpbf (afterok 421143_9)
- 2026-12-12 — run — 421143 finished — wall 38:27: wave 2 PSF: SP->Pix1->Pix2->L->M chain, tasks 9-14 = {0946,1430,0252} x {@psf_stdpbf,@psf_starred}, @empirical data+noise, slacs-bells-v3 base
- 2026-12-12 — run — 422307 submitted: 1430 @empirical_blur0375 chain (task 16): our data blurred σ=0.375 px, tests smoothing in the original
- 2026-12-11 — run — 421631 finished — wall 18:14: 1430 @grid_centred chain (task 15): AstroDrizzle grid centred on the lens light, tests the central residual
- 2026-12-10 — run — 421631 submitted: 1430 @grid_centred chain (task 15): AstroDrizzle grid centred on the lens light, tests the central residual
- 2026-12-08 — run — 421149 submitted: wave 2 subhalo 2x2 grid, task 14 slacs0252+0039@psf_starred (afterok 421143_14)
- 2026-12-08 — run — 421148 submitted: wave 2 subhalo 2x2 grid, task 13 slacs1430+4105@psf_starred (afterok 421143_13)
- 2026-12-08 — run — 421147 submitted: wave 2 subhalo 2x2 grid, task 12 slacs0946+1006@psf_starred (afterok 421143_12)
- 2026-12-08 — run — 421146 submitted: wave 2 subhalo 2x2 grid, task 11 slacs0252+0039@psf_stdpbf (afterok 421143_11)
- 2026-12-08 — run — 421145 submitted: wave 2 subhalo 2x2 grid, task 10 slacs1430+4105@psf_stdpbf (afterok 421143_10)
- 2026-12-08 — run — 421144 submitted: wave 2 subhalo 2x2 grid, task 9 slacs0946+1006@psf_stdpbf (afterok 421143_9)
- 2026-12-08 — run — 421143 submitted: wave 2 PSF: SP->Pix1->Pix2->L->M chain, tasks 9-14 = {0946,1430,0252} x {@psf_stdpbf,@psf_starred}, @empirical data+noise, slacs-bells-v3 base
- 2026-12-07 — run — 420302 finished — wall 47:51: wave 1 subhalo 2x2 grid, task 8 slacs0252+0039@legacy_reseed (afterok 420293_8) — grid 4/4 cells COMPLETED
- 2026-12-07 — run — 420301 finished — wall 37:22: wave 1 subhalo 2x2 grid, task 7 slacs1430+4105@legacy_reseed (afterok 420293_7) — grid 4/4 cells COMPLETED
- 2026-12-07 — run — 420300 finished — wall 47:22: wave 1 subhalo 2x2 grid, task 6 slacs0946+1006@legacy_reseed (afterok 420293_6) — grid 4/4 cells COMPLETED
- 2026-12-07 — run — 420299 finished — wall 45:08: wave 1 subhalo 2x2 grid, task 5 slacs0252+0039@ivm_r (afterok 420293_5) — grid 4/4 cells COMPLETED
- 2026-12-07 — run — 420297 finished — wall 41:13: wave 1 subhalo 2x2 grid, task 3 slacs0946+1006@ivm_r (afterok 420293_3) — grid 4/4 cells COMPLETED
- 2026-12-07 — run — 420296 finished — wall 47:11: wave 1 subhalo 2x2 grid, task 2 slacs0252+0039@empirical (afterok 420293_2) — grid 4/4 cells COMPLETED
- 2026-12-07 — run — 420295 finished — wall 34:37: wave 1 subhalo 2x2 grid, task 1 slacs1430+4105@empirical (afterok 420293_1) — grid 4/4 cells COMPLETED
- 2026-12-07 — run — 420294 finished — wall 51:03: wave 1 subhalo 2x2 grid, task 0 slacs0946+1006@empirical (afterok 420293_0) — grid 4/4 cells COMPLETED
- 2026-12-06 — run — 420298 finished — wall 31:06: wave 1 subhalo 2x2 grid, task 4 slacs1430+4105@ivm_r (afterok 420293_4) — grid 4/4 cells COMPLETED
- 2026-12-05 — run — 420293 finished — wall 25:24: wave 1 noise: SP->Pix1->Pix2->L->M chain, tasks 0-8 = {0946,1430,0252} x {@empirical,@ivm_r,@legacy_reseed}, legacy PSF, slacs-bells-v3 base — 9/9 chains COMPLETED (19-25 h)
- 2026-12-04 — run — 420302 submitted: wave 1 subhalo 2x2 grid, task 8 slacs0252+0039@legacy_reseed (afterok 420293_8)
- 2026-12-04 — run — 420301 submitted: wave 1 subhalo 2x2 grid, task 7 slacs1430+4105@legacy_reseed (afterok 420293_7)
- 2026-12-04 — run — 420300 submitted: wave 1 subhalo 2x2 grid, task 6 slacs0946+1006@legacy_reseed (afterok 420293_6)
- 2026-12-04 — run — 420299 submitted: wave 1 subhalo 2x2 grid, task 5 slacs0252+0039@ivm_r (afterok 420293_5)
- 2026-12-04 — run — 420298 submitted: wave 1 subhalo 2x2 grid, task 4 slacs1430+4105@ivm_r (afterok 420293_4)
- 2026-12-04 — run — 420297 submitted: wave 1 subhalo 2x2 grid, task 3 slacs0946+1006@ivm_r (afterok 420293_3)
- 2026-12-04 — run — 420296 submitted: wave 1 subhalo 2x2 grid, task 2 slacs0252+0039@empirical (afterok 420293_2)
- 2026-12-04 — run — 420295 submitted: wave 1 subhalo 2x2 grid, task 1 slacs1430+4105@empirical (afterok 420293_1)
- 2026-12-04 — run — 420294 submitted: wave 1 subhalo 2x2 grid, task 0 slacs0946+1006@empirical (afterok 420293_0)
- 2026-12-04 — run — 420293 submitted: wave 1 noise: SP->Pix1->Pix2->L->M chain, tasks 0-8 = {0946,1430,0252} x {@empirical,@ivm_r,@legacy_reseed}, legacy PSF, slacs-bells-v3 base
- 2026-12-03 — note — ledger opened
