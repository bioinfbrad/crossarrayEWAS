# Validation scripts for the crossarrayEWAS Application Note

This folder regenerates the external validation and second use case reported
in the Application Note. It is excluded from the R package build
(`.Rbuildignore`), so the Bioconductor package is unchanged.

The scripts were developed in the thesis repository
[kkamieniecka/ewas-crossarray-harmonise](https://github.com/kkamieniecka/ewas-crossarray-harmonise)
and are copied here with their original stage numbers, so each one can be
traced back to its history there. `bin/ewasml.py` is the Python core of the
method that the region and prediction scripts import.

## Where each number in the manuscript comes from

| Manuscript | Number | Script | Result file |
|---|---|---|---|
| 3.2 | EPIC − 450K median beta −0.033; 37.5% of probes differ by > 0.05 | `bin/09_crossplatform_validation.py` | `results/GSE154566/provenance.json` |
| 3.2 | 233 of 233 individuals matched; AUC 0.986 against unrelated individuals (full panel) | same | `results/GSE154566/identity_tracking.csv` |
| 3.2 | Cross-platform r 0.060 vs same-platform 0.040 / 0.077 (lower 90%); 0.934 vs 0.985 (top 1%), 26-vs-12 design | same | `results/GSE154566/effect_correlation_summary.csv` |
| 5 | 395 samples, 174 participants, 325,071 probes, 42,851 clusters, 13,013 regions, 0 at FWER 0.05, runtime 1,491 s | `bin/10_prepare_external_matrix.py`, `bin/04_dmr_ml.py` | `results/GSE142512/dmr_shared/run_config.json` |
| 5 | Cross-array r 0.425 (0.410 to 0.439), sign concordance 82.3% (81.6 to 83.0%) | same | `results/GSE142512/dmr_shared/dmr_ml.csv` (`effect_450K`, `effect_EPIC`) |
| 5 | Permutation 95th percentile 50.6 vs observed 16.8 | same | `results/GSE142512/dmr_shared/permutation_null.csv` (null); max \|`z`\| in `dmr_ml.csv` (observed) |
| 5 | Shared-panel prediction cost +0.023 AUC (95% CI −0.019 to 0.069) | `bin/12_*`, `bin/13_summarise_ml_strengthened.py` | `results/GSE142512/ml_strengthened/ml_panel_difference_ci.csv` |

The simulation of Section 3.1 is not yet in this folder.

## Data

All inputs are public GEO supplementary files; nothing here is patient-level
beyond what GEO publishes.

- **GSE154566**: the four supplementary files named in the header of
  `09_crossplatform_validation.py`.
- **GSE142512**: `GSE142512_Mvalues.normalized.EPIC.txt.gz`,
  `GSE142512_Mvalues.normalized.450K.txt.gz` and `GSE142512_family.soft.gz`
  (GPL21145 positions). `data/gse142512_samples.csv` is the GEO sample table.

## Commands

Python 3.10 or later with numpy, pandas, scipy and scikit-learn
(`requirements.txt`); R with the Bioconductor package EpiDISH for the cell
fractions.

```
# 3.2 Samples measured on both arrays (GSE154566)
python validation/bin/09_crossplatform_validation.py --data-dir DATA154566 \
    --out-dir validation/results/GSE154566 --figure

# 5 Region analysis on an independent cohort (GSE142512)
python validation/bin/10_prepare_external_matrix.py --panel shared \
    --data-dir DATA142512 --meta validation/data/gse142512_samples.csv \
    --out-dir validation/results/GSE142512/harmonised_shared
python validation/bin/04_dmr_ml.py --in-dir validation/results/GSE142512/harmonised_shared \
    --out-dir validation/results/GSE142512/dmr_shared --exposure age --exposure-scale 1 \
    --subject Subject_ID --array-col Array_Type --covars "" --n-perm 50 --n-boot 20 --perm-iter 400

# 5 Prediction on the native and shared panels (GSE142512)
Rscript validation/bin/12_cell_fractions.R DATA142512 --export-ref
python validation/bin/12_prepare_ml_inputs.py --data-dir DATA142512 \
    --meta validation/data/gse142512_samples.csv --epidish-ref DATA142512/epidish_centDHSbloodDMC.csv
Rscript validation/bin/12_cell_fractions.R DATA142512
validation/bin/12_run_all.sh DATA142512 DATA142512/cell_fractions_epidish_rpc.csv \
    validation/results/GSE142512/ml_strengthened
python validation/bin/13_summarise_ml_strengthened.py --dir validation/results/GSE142512/ml_strengthened
```

`12_prepare_ml_inputs.py` was checked to regenerate byte-identical inputs to
those the reported run used. The GSE142512 runs start from the depositors'
normalised matrices, not from IDAT files, and take the shared panel as the
intersection of probes present on both deposited matrices.

## Provenance

Results were generated in December 2026 with numpy 2.5.3, pandas 3.0.5,
scipy 1.18.1, scikit-learn 1.9.1 and EpiDISH 2.22.0. The full history,
run logs and per-permutation outputs are in the thesis repository.
