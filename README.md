# Replication package — Who Absorbs the AI Shock? Public Claims and Delivery Regimes in a China-Calibrated Model

- **Author:** Fang Duan, College of Information Science and Engineering, Huaqiao University, 668 Jimei Avenue, Jimei District, Xiamen 361021, Fujian, China; `duan.fang@hqu.edu.cn`
- **Version date:** 2026-12-21
- **Repository:** https://github.com/whxhkwj/JCEPE_P4_AI_shock_replication (tag `v2026-12-21`)
- **Previous submission package:** `JCEPE_OUP_submission_20261221_final.zip`, SHA256 `17517c795335cb24555d70a56c90a672cb3737bb8d9b3ad9e8ea3593f3a1b0a0` (the current v2 package hash is recorded in the submission report and is not embedded here to avoid a self-referential digest).
- **Journal:** Journal of Comparative Economics: Political Economy (JCEPE), Research Article.

## Contents

The repository root mirrors the verified supplementary replication package `P4_replication_package.zip` (md5 `27f3caf20d2880074096c958df83161e`, 38 archive entries). All code and results live under `P4_replication/`:

```
P4_replication/
├── china_macro_model_p4.py          # built-in parity and accounting checks; main model entry
├── engine/
│   ├── double_task_sim_unified.py   # read-only unified engine (default)
│   └── double_task_sim_v4.py        # retained v4 engine
├── run_p4_model_zoo.py              # main-grid critical speeds (Table 4, Figure 1)
├── run_p4_kappa_frontier.py         # kappa surface (Tables 5-6, Figure 3)
├── run_p4_highspeed_frontier.py      # high-speed frontier and envelope (Table 5, Figure 2)
├── run_p4_sensitivity.py             # sensitivity (Table 7, Figure 5)
├── run_p4_bridge.py                  # residual gap / on-demand bridge (Table 8)
├── run_p4_alt_calibration.py         # alternative calibration (Table 12)
├── run_p4_highga.py                  # tax-erosion invariance (Tables 1-2)
├── run_p4_accounting_robustness.py   # gross/net bill × Y^tot/Y decomposition (Table 10, Appendix C)
├── make_p4_figures.py                # regenerate fig1..fig5 (PDF vector + 300 dpi PNG)
├── outputs/                          # bundled result CSVs (11 tables)
├── figures/                          # bundled figure PDF/PNG
└── README_replication.md           # per-script detail and criterion definitions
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
python3 make_p4_figures.py
```

## Outputs and verification

- `outputs/` holds the 11 result CSVs reproduced by the scripts; the bundled copies are byte-consistent with the submitted replication package.
- `figures/` holds `fig1`–`fig5` as vector PDF and 300 dpi PNG; `make_p4_figures.py` regenerates them from the CSVs.
- Net-cost coverage (Definition 2): `Omega_t = A_avail_t / B_net_t`, with `A_avail_t = kappa * Y_t` on the GDP base and `B_net_t = es_fiscal_t + w_W * EW_t + TM_t`; state-enterprise own output and soft credit are netted out of the statutory bill. The engine flag `phase2_success` implements this criterion (Omega_t >= 1 for all t >= 1, consumption floor met, no debt crash, no social-pressure crash). The gross-bill criterion is retained only in `run_p4_accounting_robustness.py` for the Table 10 decomposition.
- `china_macro_model_p4.py` runs the built-in parity and accounting checks; run it first to confirm the engine loads correctly.

## Reproducibility note

Loose exploratory scripts outside the verified package (e.g., early `run_p4_experiments.py`, phase-two exploration CSVs) are deliberately excluded from this repository; they are not referenced by the bundled README or run chain.
