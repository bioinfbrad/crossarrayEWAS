# Analyses behind the crossarrayEWAS Application Note

This folder holds the scripts, run records and result files behind the
analyses reported in the Application Note and its Supplementary Notes. It is
excluded from the R package build (`.Rbuildignore`), so the Bioconductor
package is unchanged.

The scripts were developed in the thesis repository
[kkamieniecka/ewas-crossarray-harmonise](https://github.com/kkamieniecka/ewas-crossarray-harmonise)
and are copied here, from commit `0513b39` for the GSE237561 analysis and
Figure 1, with their original names, so each can be traced back to its history
there. The R region code in `pipeline/bin/ewasml.R` is the source from which
the package's functions were extracted; the function bodies are unchanged.

| Folder | Contents |
|---|---|
| `pipeline/` | Nextflow workflow (`main.nf`, `nextflow.config`, `conf/`) and stage scripts `bin/01` to `bin/06` that analyse GSE237561 from raw IDAT files |
| `figures/` | Scripts that draw Figure 1 from the pipeline results, without rerunning any stage |
| `bin/` | Scripts for Supplementary Notes 1 and 2 (GSE154566, GSE142512) and an additional prediction analysis |
| `results/` | Result files, run configurations and logs that the manuscript numbers are read from |
| `docs/` | Figure 1 legend and a report of where each Figure 1 input comes from |

## Where each number in the manuscript comes from

| Manuscript | Number | Script | Result file |
|---|---|---|---|
| Section 3 | Simulation: 6,400 implanted regions; 84% vs 24% recovery | **not yet in this folder** | **not yet in this folder** |
| Section 4, Fig. 1B | Median probe gaps 307 / 514 / 343 bp; share of gaps > 300 bp; single-probe clusters | `figures/01_probe_sets.R`, `figures/02_figure1.py` | `results/GSE237561/spacing_baseline.csv` |
| Section 4 | 126 samples, 38 participants, 422,898 probes after filtering | `pipeline/bin/01_harmonise.R` | `results/GSE237561/logs/harmonise.log`, `manifest_concordance.csv` |
| Section 4 | One probe at FDR < 0.05; within-participant residual correlation | `pipeline/bin/02_probe_model.R` | `results/GSE237561/model_summary.csv` |
| Section 4, Fig. 1C | bumphunter 214 regions at 300 bp, 157 single-probe; gaps 300, 500, 1,000 bp | `pipeline/bin/03_baseline_bumphunter.R` | `results/GSE237561/bumphunter_*.csv` |
| Section 4 | 24,552 clusters, 207 regions, median width 84 bp, smoothness 4.0, runtime 9,399 s | `pipeline/bin/04_dmr_ml.R` | `results/GSE237561/run_config.json`, `dmr_ml.csv`, `lambda_cv.csv` |
| Section 4 | Largest statistic 5.90; null 95th percentile 5.99 | `pipeline/bin/04_dmr_ml.R` | `results/GSE237561/permutation_null.csv` |
| Table 1, Fig. 1D | Regions, widths, cross-array *r* and sign concordance with 95% intervals | `pipeline/bin/06_compare.py` | `results/GSE237561/table1_cross_array_ci.csv`, `method_comparison.csv` |
| Section 4 | Rebuild from IDATs under minfi 1.56.0 matches the original | `pipeline/bin/01_harmonise.R` | `results/GSE237561/logs/harmonise_rebuild.log` |
| Supplementary Table S3 | DMRcate and comb-p on the same statistics | **not yet in this folder** | **not yet in this folder** |
| Supplementary Note 1 | EPIC − 450K −0.033; 37.5% of probes differ by > 0.05 | `bin/09_crossplatform_validation.py` | `results/GSE154566/provenance.json` |
| Supplementary Note 1 | 233 of 233 matched; AUC 0.986 | same | `results/GSE154566/identity_tracking.csv` |
| Supplementary Note 1, Tables S4a–b | Agreement by variability; 26-vs-12 calibration | same | `results/GSE154566/probe_agreement_by_variability.csv`, `effect_correlation_summary.csv` |
| Supplementary Note 2 | 395 samples, 174 participants, 325,071 probes, 42,851 clusters, 13,013 regions, runtime 1,491 s | `bin/10_prepare_external_matrix.py`, `bin/04_dmr_ml.py` | `results/GSE142512/dmr_shared/run_config.json` |
| Supplementary Note 2 | Cross-array *r* 0.425 (0.410 to 0.439); sign concordance 82.3% | same | `results/GSE142512/dmr_shared/dmr_ml.csv` (`effect_450K`, `effect_EPIC`) |
| Supplementary Note 2 | Null 95th percentile 50.55 against an observed 16.78 | same | `results/GSE142512/dmr_shared/permutation_null.csv`; max \|`z`\| in `dmr_ml.csv` |

The prediction comparison in `bin/12_*` and `bin/13_*`
(`results/GSE142512/ml_strengthened/`) is an additional analysis and is not
reported in the Application Note.

## Data

All inputs are public GEO files.

- **GSE237561**: the 252 IDAT files, downloaded by `pipeline/tools/fetch_idats.py`
  from the sample sheet `data/sample_sheet_GSE237561.csv`.
- **GSE154566**: the four supplementary files named in the header of
  `bin/09_crossplatform_validation.py`.
- **GSE142512**: `GSE142512_Mvalues.normalized.EPIC.txt.gz`,
  `GSE142512_Mvalues.normalized.450K.txt.gz` and the GPL13534 manifest.
  `data/gse142512_samples.csv` is the GEO sample table.

## Commands

The pipeline uses R 4.5 with minfi and the packages in `pipeline/conf/env-r.yml`,
and Nextflow. The Supplementary analyses use Python 3.10 or later with numpy,
pandas, scipy and scikit-learn (`requirements.txt`).

```
# Section 4 and Table 1: GSE237561 from raw IDAT files
python validation/pipeline/tools/fetch_idats.py --sheet validation/data/sample_sheet_GSE237561.csv \
    --out-dir data/GSE237561
nextflow run validation/pipeline/main.nf --outdir results

# Figure 1, from the pipeline results
Rscript validation/figures/01_probe_sets.R validation/figures   # needs minfi and both annotation packages
python  validation/figures/02_figure1.py  validation/figures   # writes the figure beside its inputs

# Supplementary Note 1 (GSE154566)
python validation/bin/09_crossplatform_validation.py --data-dir DATA154566 \
    --out-dir validation/results/GSE154566 --figure

# Supplementary Note 2 (GSE142512)
python validation/bin/10_prepare_external_matrix.py --panel shared \
    --data-dir DATA142512 --meta validation/data/gse142512_samples.csv \
    --out-dir validation/results/GSE142512/harmonised_shared
python validation/bin/04_dmr_ml.py --in-dir validation/results/GSE142512/harmonised_shared \
    --out-dir validation/results/GSE142512/dmr_shared --exposure age --exposure-scale 1 \
    --subject Subject_ID --array-col Array_Type --covars "" --n-perm 50 --n-boot 20 --perm-iter 400
```

Paths inside `figures/` and `pipeline/` follow the thesis repository's layout
(`bin/`, `results/GSE237561/`). Run them from a checkout of that layout, or
adjust the paths at the top of each script. See `docs/figure1-report.md` for
where each Figure 1 input comes from.

## Provenance

The GSE237561 run used minfi 1.52.1; the rebuild from IDAT files used minfi
1.56.0 under R 4.5.3 (thesis repository, `docs/rebuild-and-maxgap.md`). Run logs
are in `results/GSE237561/logs/`. The Supplementary analyses ran in December
2026 with numpy 2.5.3, pandas 3.0.5, scipy 1.18.1 and scikit-learn 1.9.1. Local
file paths in the logs are replaced by `<local path>`.
