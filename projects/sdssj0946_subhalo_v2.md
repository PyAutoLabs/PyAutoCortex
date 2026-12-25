# sdssj0946_subhalo_v2 — SDSSJ0946 subhalo v2: HilbertSNR, two masks, Vegetti light prior, then light plus dark

Project: sdssj0946_subhalo_v2
Issue: none

## Now

Subhalo phase pulled for both masks and both light priors (2026-11-28), and the independent 3.5 arcsec repeat h25_rep1 finished and pulled 2026-11-29 (output/.../mask3.5/h25_rep1). Neither has been reviewed by the human yet; no result is recorded. Light plus dark matter model waits on the library.

## Runs


## Log

- 2026-11-29 — note — h25_rep1 output (3.5 arcsec chain repeat plus 6 subhalo fits, arrays 417629 / 417630 / 417631) pulled to the laptop, 1.3 GB; local log Z matches RAL for all 12 searches.
- 2026-11-29 — run — 417631 finished — wall 10:03: Subhalo phase on h25_rep1, 3.5 arcsec mask, Vegetti light prior: luminous / light_only (array 2-3, n_live 2400; held on afterok:417629 and 417630 start + 20 min) — sacct: both tasks COMPLETED 0:0, last ended 2026-11-29 06:03 (wall is the longest task, luminous)
- 2026-11-29 — run — 417630 finished — wall 9:51: Subhalo phase on h25_rep1, 3.5 arcsec mask, H25 light prior: none / dark / luminous / light_only (array 0-3, n_live 2400; held on afterok:417629) — sacct: all 4 tasks COMPLETED 0:0, last ended 2026-11-29 05:30 (wall is the longest task, luminous)
- 2026-11-28 — run — 417629 finished — wall 4:16: SLaM chain repeat h25_rep1, 3.5 arcsec mask (independent end-to-end repeat of 417093; private base PyAuto_wt/sdssj0946-v2) — sacct: COMPLETED 0:0, ended 2026-11-28 19:38
- 2026-11-28 — run — 417631 submitted: Subhalo phase on h25_rep1, 3.5 arcsec mask, Vegetti light prior: luminous / light_only (array 2-3, n_live 2400; held on afterok:417629 and 417630 start + 20 min)
- 2026-11-28 — run — 417630 submitted: Subhalo phase on h25_rep1, 3.5 arcsec mask, H25 light prior: none / dark / luminous / light_only (array 0-3, n_live 2400; held on afterok:417629)
- 2026-11-28 — run — 417629 submitted: SLaM chain repeat h25_rep1, 3.5 arcsec mask (independent end-to-end repeat of 417093; private base PyAuto_wt/sdssj0946-v2)
- 2026-11-28 — note — Subhalo-phase output (12 fits, arrays 417104 / 417107 / 417108 / 417109) pulled to the laptop; hpc/sync status shows nothing left to transfer. scripts/compare_subhalo_fits.py still reads v1's layout.
- 2026-11-28 — run — 417109 finished — wall 11:15: Subhalo phase, 3.5 arcsec mask, Vegetti light prior: luminous / light_only (array 2-3, n_live 2400) — sacct: both tasks COMPLETED 0:0, last ended 2026-11-28 02:12 (wall is the longest task, luminous)
- 2026-11-28 — run — 417108 finished — wall 9:15: Subhalo phase, 2.2 arcsec mask, Vegetti light prior: luminous / light_only (array 2-3, n_live 2400) — sacct: both tasks COMPLETED 0:0, last ended 2026-11-28 00:02 (wall is the longest task, luminous)
- 2026-11-27 — run — 417107 finished — wall 9:45: Subhalo phase, 3.5 arcsec mask, H25 light prior: none / dark / luminous / light_only (array 0-3, n_live 2400) — sacct: all 4 tasks COMPLETED 0:0, last ended 2026-11-27 22:03 (wall is the longest task, luminous)
- 2026-11-27 — run — 417104 finished — wall 7:52: Subhalo phase, 2.2 arcsec mask, H25 light prior: none / dark / luminous / light_only (array 0-3, n_live 2400) — sacct: all 4 tasks COMPLETED 0:0, last ended 2026-11-27 17:36 (wall is the longest task, luminous)
- 2026-11-27 — run — 417109 submitted: Subhalo phase, 3.5 arcsec mask, Vegetti light prior: luminous / light_only (array 2-3, n_live 2400)
- 2026-11-27 — run — 417108 submitted: Subhalo phase, 2.2 arcsec mask, Vegetti light prior: luminous / light_only (array 2-3, n_live 2400)
- 2026-11-27 — run — 417107 submitted: Subhalo phase, 3.5 arcsec mask, H25 light prior: none / dark / luminous / light_only (array 0-3, n_live 2400)
- 2026-11-27 — run — 417104 submitted: Subhalo phase, 2.2 arcsec mask, H25 light prior: none / dark / luminous / light_only (array 0-3, n_live 2400)
- 2026-11-27 — run — 417093 finished — wall 4:19: SLaM chain, 3.5 arcsec mask, HilbertSNR adapt images (private base PyAuto_wt/sdssj0946-v2) — sacct: COMPLETED, ended 2026-11-27 03:03; all six searches complete; logs show HilbertSNR (1250 + 30 edge) for Pix2 and ST
- 2026-11-27 — run — 417092 finished — wall 4:06: SLaM chain, 2.2 arcsec mask, HilbertSNR adapt images (private base PyAuto_wt/sdssj0946-v2) — sacct: COMPLETED, ended 2026-11-27 02:41; all six searches complete; logs show HilbertSNR (1250 + 30 edge) for Pix2 and ST
- 2026-11-26 — run — 417093 submitted: SLaM chain, 3.5 arcsec mask, HilbertSNR adapt images (private base PyAuto_wt/sdssj0946-v2)
- 2026-11-26 — run — 417092 submitted: SLaM chain, 2.2 arcsec mask, HilbertSNR adapt images (private base PyAuto_wt/sdssj0946-v2)
- 2026-11-26 — note — ledger opened
