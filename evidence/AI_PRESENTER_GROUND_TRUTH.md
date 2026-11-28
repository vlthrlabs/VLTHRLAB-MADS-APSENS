# APSENS AI-Assisted Presenter Ground-Truth Fact Sheet

**Purpose:** Authoritative, data-only reference for live Q&A. Every number below traces directly to a SHA-256 sealed file in `public/MANIFEST.sha256`.

---

## 1. Honest Maturity & Current Goal
- **Product:** APSENS (Adaptive Problem Solving Experiential Navigation System) by **VLTHR Lab** (`https://vlthrlab.app`).
- **Status:** **`BUILT_SYSTEM` (Ongoing Research Prototype, NOT yet a final commercial product).**
- **Primary Bottleneck:** Extensively validated on external public benchmarks, but **not yet tested on live local Nigerian Oil & Gas or Power plant recordings**.
- **Goal of Industry Partnership:** Run a **$0, read-only 4-to-6-week Shadow-Mode Field Viability Pilot** to verify local performance before any commercial release.

---

## 2. Verified Technical Architecture & Speed
- **Not an LSTM Autoencoder:** Uses a **53-feature Dual-Track Signal Physics pipeline** (CPW, COT, CSC, Autogram, TKEO + unwhitened vibration + Hilbert envelope) paired with a **zero-pickle `P2` Newton-GBDT primary scorer**, frozen **RBF-KRR cross-check**, **split-conformal `<= 5%` FAR gate**, and **Ledoit-Wolf Mahalanobis + Weibull Open-Set Novelty gate**.
- **100% Pure Python / NumPy / SciPy (v5):** Zero PyTorch/TensorFlow/GPU/cloud dependencies, zero `pickle`, `100%` WDAC-safe, **`136.11 ms` per recording on a standard Windows CPU**, strictly **read-only** (zero PLC writes).
- **SCADA Ingestion Speed (`Gate_T1`):** `234.9 MB` (`2,000,000` rows) processed in `1.94 seconds`.

---

## 3. Verified External Benchmark Results (0 Synthetic Rows)
- **Total `v5` Real Accelerometer Recordings:** `2,230` (`HUST` 99 + `University of Ottawa` 60 + `XJTU-SY` 120 pooled / 15 RTF bearings + `MAFAULDA` 1,951 quarantined 8-channel).
- **E1 (`HUST + Ottawa`, `n=159`, `n0=27`):** `3.70%` OOF FAR (`1/27`), `0.9823` ROC-AUC, `87.88%` recall (`P1`).
- **E2 (`MAFAULDA` 8-ch, `n=1,951`, `n0=49`):** `2.04%` OOF FAR (`1/49`), `0.9997` ROC-AUC, `100.0%` recall (`P3`).
- **E3 (`HUST + Ottawa + XJTU-SY`, `n=279`, `n0=87`, `24` bearings):** `1.15%` OOF FAR (`1/87`), `4.17%` bearing FAR (`1/24`), `0.9658` ROC-AUC, `82.29%` recall (`P2`).
- **E7 (Open-Set Unseen Fault Types):** `100%` binary recall, `0.9235` (`imbalance`) and `0.8570` (`horizontal-misalignment`) Open-Set Novelty AUROC.
- **Production Field-Readiness Verification (`v5_field_readiness_verification.json`):** `P2` Zero-Pickle OOF ROC-AUC `0.9702`, OOF FAR `4.60%`, OOF Recall `91.67%`, KRR zero-drift diff `1.04e-14`, `1,000x` gain invariance `0.0`, `4/4` sensor-fault guards (`SENSOR_FAULT`).
- **Unseen SCADA Batch Track (`UNSEEN_BATCH_VALIDATION_SUMMARY.md`):** `40/40` unseen files (`269,351` raw rows in `16.98s` across NASA C-MAPSS, SKAB, Kaggle Water Pump, UCI SECOM).
- **Code Audits:** `9` legacy defects fixed (`05_REFERENCE_VALIDATION_AND_BUG_AUDIT.md`) + `7` v5 defects fixed (`07_V5_CODE_AND_METHODOLOGY_BUG_AUDIT.md`).

---

## 4. Strict "Do Not Claim" Guardrails (For AI Presenter)
1. **Do NOT claim** APSENS is already live in an oil & gas flowstation or power plant.
2. **Do NOT claim** realized client ROI (`6.8x` to `17.3x` ROI figures are `SIMULATED` models pending field verification).
3. **Do NOT claim** third-party ISO certification (APSENS implements ISO 13374 / ISO 20816-3 / ISO 8000 structures).
4. **Do NOT claim** APSENS uses an LSTM Autoencoder or requires cloud GPUs.
5. **Do NOT claim** APSENS replaces API 670 millisecond hardware trip protection (e.g., Bently Nevada 3500).
