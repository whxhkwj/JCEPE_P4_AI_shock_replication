# Replication package — Who Absorbs the AI Shock? Public Claims and Delivery Regimes in a China-Calibrated Model

- **Author:** Fang Duan (`duan.fang@hqu.edu.cn`)
- **Version date:** 2026-12-22
- **Tag:** `v2026-12-21-v4.4`

## Contents

All code and results live under `P4_replication/`:

```
P4_replication/
├── china_macro_model_p4.py          # built-in parity and accounting checks; main model entry
├── engine/
│   ├── double_task_sim_unified.py   # read-only unified engine (default)
│   └── double_task_sim_v4.py        # retained v4 engine
├── run_p4_model_zoo.py              # main-grid critical speeds (main Table 4, main Figure 1)
├── run_p4_kappa_frontier.py         # kappa/channel surfaces (main Table 5 and Supplementary Table S1; data for main Figures 2-3)
├── run_p4_highspeed_frontier.py     # high-speed frontier and envelope (main Table 5, main Figure 2)
├── run_p4_sensitivity.py            # sensitivity (Supplementary Table S2, Supplementary Figure S1)
├── run_p4_bridge.py                 # residual gap / on-demand bridge (Supplementary Table S3)
├── run_p4_alt_calibration.py        # alternative calibration (Supplementary Table S7)
├── run_p4_highga.py                 # high-GA finance and tax-erosion robustness (Limitations; outputs p4_e1/p4_e2)
├── run_p4_accounting_robustness.py   # gross/net bill x Ytot/Y decomposition (Supplementary Table S5, Supplementary Appendix SC)
├── run_p4_muTM_sensitivity.py        # v4: transfer-conversion mu_TM grid 0.30-0.80 (main Table 6, Supplementary Figure S2)
├── run_p4_L438_backsource.py         # v4: fine-grid coverage trough near g_A=0.89-0.90
├── run_p4_L523_accounting.py         # v4: same-base/cross-base gross-net accounting gaps
├── run_p4_diagnostics.py             # v4.4: boundary diagnostics CSV (infeasible corners, fine-grid kappa*, M1 gate)
├── make_p4_figures.py                # regenerate main figures 1-4 and SI Figure S1 (PDF vector + 300 dpi PNG)
├── outputs/                          # bundled result CSVs (16 tables, incl. 4 v4 increments and 1 v4.4 diagnostics file)
├── figures/                          # bundled figure PDF/PNG (fig1_ceiling_bar through fig5_sensitivity, plus fig_muTM_sensitivity)
├── v4_run_logs/                      # v4 run/environment logs and v4.4 clean-room rerun check
└── README_replication.md            # per-script detail and criterion definitions
```

## Requirements

- Python 3.12 (tested on 3.12.11)
- `numpy` 1.26.4, `matplotlib` 3.11.0 (minimum: any recent numpy and matplotlib)

No external data, network access, or random numbers are used. All series are model-generated; the China calibration anchors are declared settings read from the model code, not fetched from a database.

## Run order

From the repository root, run each script inside `P4_replication/` (scripts resolve paths relative to their own location):

```bash
cd P4_replication
python3 china_macro_model_p4.py          # parity and accounting checks first
python3 run_p4_model_zoo.py
python3 run_p4_kappa_frontier.py
python3 run_p4_highspeed_frontier.py
python3 run_p4_sensitivity.py
python3 run_p4_bridge.py
python3 run_p4_alt_calibration.py
python3 run_p4_highga.py
python3 run_p4_accounting_robustness.py
python3 run_p4_L438_backsource.py
python3 run_p4_L523_accounting.py
python3 run_p4_diagnostics.py
python3 run_p4_muTM_sensitivity.py
python3 make_p4_figures.py
```

## Outputs and verification

- `outputs/` holds the 16 result CSVs reproduced by the scripts (11 original tables, four v4 increment outputs, and one v4.4 boundary-diagnostics file); the bundled copies are the submitted reference outputs.
- `figures/` holds `fig1_ceiling_bar`, `fig2_kappa_frontier`, `fig3_channel_tradeoff`, `fig4_time_paths`, `fig5_sensitivity`, and `fig_muTM_sensitivity` as vector PDF and 300 dpi PNG. `make_p4_figures.py` regenerates the first five; `run_p4_muTM_sensitivity.py` writes `fig_muTM_sensitivity` (SI Figure S2).
- v4 increments (`run_p4_muTM_sensitivity.py`, `run_p4_L438_backsource.py`, `run_p4_L523_accounting.py`) and the v4.4 `run_p4_diagnostics.py` resolve all paths relative to the script location and read the bundled `outputs/p4_e9_accounting_robustness.csv` where needed; run logs, the auto-generated environment record, and the clean-room rerun comparison are in `v4_run_logs/`. The baseline `p4_e3_kappa_surface.csv` regenerates byte-for-byte (SHA-256 `9310c83c3970aece4b6d6ddca42b535599e64e2e3e4cb236965a6dd96b8b615e`).
- Net-cost coverage (Definition 2): `Omega_t = A_avail_t / B_net_t`, with `A_avail_t = kappa * Y_t` on the GDP base and `B_net_t = es_fiscal_t + w_W * EW_t + TM_t`; state-enterprise own output and soft credit are netted out of the statutory bill. The engine flag `phase2_success` implements this criterion (Omega_t >= 1 for all t >= 1, consumption floor met, no debt crash, no social-pressure crash). The gross-bill criterion is retained only in `run_p4_accounting_robustness.py` for the Supplementary Table S5 decomposition.
- `china_macro_model_p4.py` runs the built-in parity and accounting checks; run it first to confirm the engine loads correctly.
- v4.2 is documentation-only: abstract, cover letter, and calibration-source notes are clarified; the model, scripts, CSV outputs, and figures are unchanged from v4.1. v4.3 is a structure-only main-manuscript/Supplementary Material split: main-text tables 1-6, main figures 1-4, supplementary tables S1-S7, supplementary figures S1-S2, and appendices SA-SE; the model, scripts, CSV outputs, and figures are unchanged from v4.2. v4.4 is an R7-confirmed text/metadata-fix release: Figures 1, 2, 4 and S1 are regenerated with neutral titles and a complete S1 legend; a diagnostics CSV is added; the obsolete prior-round environment-record file is removed; the model, parameters, and pre-existing CSV values are unchanged.

## Reproducibility note

Loose exploratory scripts outside the verified package (e.g., early `run_p4_experiments.py`, phase-two exploration CSVs) are deliberately excluded from this repository; they are not referenced by the bundled README or run chain.
