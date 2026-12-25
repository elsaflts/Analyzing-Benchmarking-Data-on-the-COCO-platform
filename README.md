# Analyzing Benchmarking Data on the COCO Platform

Project Research Laboratory (PRL) by **Elsa Felts**, supervised by **Prof. Dimo Brockhoff** (2025).

This project compares more than 250 derivative-free optimization algorithms archived on the [COCO platform](https://coco-platform.org/) (Comparing Continuous Optimizers), across years, dimensions and test suites, using **Expected Running Time (ERT)** as the performance measure.

- 📄 **Final report:** [report/Project Research Laboratory Elsa Felts.pdf](report/Project%20Research%20Laboratory%20Elsa%20Felts.pdf)
- 🎤 **Presentation slides:** [report/PRL_presentation_Final_version (3).pdf](report/PRL_presentation_Final_version%20%283%29.pdf)

## Main findings

- **BBOB noiseless:** no single algorithm dominates; many algorithms compete depending on dimension and function.
- **BBOB noisy:** a small group of algorithms consistently leads.
- **BBOB bi-objective:** one algorithm clearly outperforms the others across dimensions.

See the report for the full tables, figures and discussion.

## Method

For every test suite, each (dimension, function, target precision) triple is analyzed with two complementary methods:

1. **Strict winner method** – keeps the single algorithm with the smallest ERT.
2. **Factor method** – keeps every algorithm whose ERT is within a chosen factor α of the best ERT (near-optimal algorithms).

Target precisions used: `1e-1`, `1e-2`, `1e-3`, `1e-5`, `1e-8`. Algorithms with infinite ERT (target never reached) are discarded.

## Repository structure

```
├── README.md
├── requirements.txt
├── report/
│   ├── Project Research Laboratory Elsa Felts.pdf       # final report
│   ├── Final_version_of_the_PRL_report TRUE FINAL.pdf   # identical copy of the final report
│   └── PRL_presentation_Final_version (3).pdf           # presentation slides
└── notebooks/
    ├── bbob/          # BBOB noiseless suite
    ├── bbob-noisy/    # BBOB noisy suite
    └── bbob-biobj/    # BBOB bi-objective suite
```

Each suite folder contains the same three steps, numbered in execution order:

| Step | Notebook | What it does |
|------|----------|--------------|
| 1 | `1_best_alg_*_YYYY.ipynb` (one per year) | Strict winner method for one year of COCO data |
| 2 | `2_comparing_years*.ipynb` | Merges all years into the global best algorithms and summary tables |
| 3 | `3_factor_method*.ipynb` | Factor method and COCO comparison plots |

Years covered:

| Suite | Folder | Years |
|-------|--------|-------|
| BBOB noiseless | `notebooks/bbob/` | 2009, 2010, 2012, 2013, 2015–2023 |
| BBOB noisy | `notebooks/bbob-noisy/` | 2009, 2010, 2012, 2016 |
| BBOB bi-objective | `notebooks/bbob-biobj/` | 2016, 2019, 2021, 2022, 2023 |

## Getting started

```bash
pip install -r requirements.txt
jupyter notebook
```

The benchmark data does not need to be downloaded by hand: `cocopp.load(...)` fetches it from the COCO data archive on first use and caches it locally. Expect the first run of each yearly notebook to be slow.

## Execution order (important)

The notebooks must be run **in order, inside each suite folder**, because each step reads CSV files written by the previous one. All files are written to a `results/` folder created next to the notebooks (for example `notebooks/bbob/results/`). These generated files are not included in the repository.

### 1. BBOB noiseless – `notebooks/bbob/`

| Step | Notebook | Reads | Writes (in `results/`) |
|------|----------|-------|------------------------|
| 1 | `1_best_alg_YYYY.ipynb` (every year) | COCO archive | `best_algos_YYYY.csv` |
| 2 | `2_comparing_years.ipynb` | `best_algos_*.csv` | `global_best_algos.csv`, `bbob_lowest_target.csv` |
| 3 | `3_factor_method.ipynb` | `global_best_algos.csv` | `within_factor_algorithms.csv`, `counts_by_dimension.csv`, `ranking_table.csv` |

### 2. BBOB noisy – `notebooks/bbob-noisy/`

| Step | Notebook | Reads | Writes (in `results/`) |
|------|----------|-------|------------------------|
| 1 | `1_best_alg_noisy_YYYY.ipynb` (every year) | COCO archive | `bbob-noisy_YYYY.csv` |
| 2 | `2_comparing_years_noisy.ipynb` | `bbob-noisy_*.csv` | `global_best_algos_bbob-noisy.csv` |
| 3 | `3_factor_method_noisy.ipynb` | `global_best_algos_bbob-noisy.csv` | `within_factor_algorithms_bbob-noisy.csv`, `counts_by_dimension_bbob-noisy.csv` |

### 3. BBOB bi-objective – `notebooks/bbob-biobj/`

| Step | Notebook | Reads | Writes (in `results/`) |
|------|----------|-------|------------------------|
| 1 | `1_best_alg_biobj_YYYY.ipynb` (every year) | COCO archive | `bbob-biobj_YYYY.csv` |
| 2 | `2_comparing_years_biobj.ipynb` | `bbob-biobj_*.csv` | `global_best_algos_bbob-biobj.csv` |
| 3 | `3_factor_method_biobj.ipynb` | `global_best_algos_bbob-biobj.csv` | `within_factor_algorithms_bbob-biobj.csv`, `counts_by_dimension_bbob-biobj.csv` |

## Notes

- Steps 2 and 3 are interactive: they ask for a target precision, the number of best algorithms to display, and the factor α (default 2).
- The yearly notebooks are split on purpose to limit runtime and memory usage.
- The comparison plots produced by `cocopp.main(...)` are written to a `ppdata/` folder, which is generated and not included here.
- If COCO raises `There is more than a single entry associated with folder ...`, delete that folder from the local `cocopp` cache and run the cell again; the data is downloaded again automatically.

## References

1. N. Hansen, A. Auger, R. Ros, O. Mersmann, M. Schoenauer. *Real-Parameter Black-Box Optimization Benchmarking: Presentation of the Noiseless Functions.* GECCO, 2010.
2. N. Hansen, A. Auger, D. Brockhoff, T. Tušar. *Anytime Performance Assessment in Blackbox Optimization Benchmarking.* IEEE Transactions on Evolutionary Computation, 26(6):1293–1305, 2022.
3. COCO platform: https://coco-platform.org/
