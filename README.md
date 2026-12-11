# Workload-Driven Hybrid Embedding and Referencing in MongoDB

Code, raw results and execution evidence for the SEG2102 Database Management Systems final assessment (Sunway University, September 2026), Group 1:

| Name | Student ID |
|---|---|
| Julius Wong | 22119929 |
| Felicia Joly | 22061840 |
| Jayden Nga Jay En | 22123459 |

The study compares three MongoDB schemas built from the same real-world Olist e-commerce data:

- **Fully referenced:** every table is its own collection, joined with `$lookup`.
- **Fully embedded:** one `orders` collection, with copies of the customer, products and sellers inside each order.
- **Hybrid:** order items, payments and reviews are embedded in the order; customers, products and sellers are referenced. The choice follows Algorithm 1 in the report (see [How the Hybrid Schema Was Derived](#how-the-hybrid-schema-was-derived)).

Each schema is measured on six workload queries (Q1–Q6) for latency, throughput, update cost, copy consistency, storage, scalability (1×, 2×, 5×), three workload mixes with 1, 4 and 8 clients, an index ablation and an access control test.

## Relation to the Base Paper

The study builds on the workload-driven schema design of Bansal *et al.*:

> N. Bansal, S. Sachdeva, and L. K. Awasthi, "Schema generation for document stores using workload-driven approach," *J. Supercomput.*, vol. 80, no. 3, pp. 4000–4048, Feb. 2024, doi: 10.1007/s11227-023-05613-5.

All code in this repository is our own implementation; no code from the base paper or other authors is reused. Compared with the base paper, this study:

- uses the public, real-world Olist dataset instead of a sample case study whose data are available only on request;
- derives the hybrid schema with Algorithm 1 (see below), which adapts three of the base paper's labels (frequent lookup, document size and frequent modification), references data shared by many orders, and adds a condition for access-restricted data;
- measures the consistency of duplicated data during updates and access control support, in addition to latency, throughput, storage and scalability;
- adds workload mixes with concurrent clients and an index ablation.

## Repository Contents

```
README.md                 this file
LICENSE                   MIT licence for the code (not the data)
data/raw/                 the 8 Olist CSV files used (CC BY-NC-SA 4.0, see below)
dbms_notebook.py          the complete code (run in Google Colab)
DBMS_Notebook.ipynb       the same code with its execution outputs
results/                  raw results written by the notebook
    environment.csv       hardware and software of every session (Table IV)
    record_counts.csv     record counts of each schema against the cleaned data
    result_checks.csv     check that every query returns the same result in all schemas,
                          at each scale and again after the workload mixes
    latency_raw.csv       every timed execution of Q1–Q6 (all scales and the ablation)
    latency_summary.csv   mean, SD, p95 and throughput per query and schema (Table V)
    consistency.csv       Q6 copy consistency while each rename runs (Table VI)
    storage.csv           data, storage and index size per schema and scale
    mixes.csv             throughput and latency of each workload mix (Fig. 4)
    access_control.csv    access control test cases (Section IV-F)
    view_cost.csv         cost of the analyst view in the embedded schema
    figures/              Fig. 2, Fig. 3 and Fig. 4 of the report
results_run1/             an earlier complete run with the same code, kept to show repeatability
screenshots/              screenshots of the notebook running (see below)
```

## Requirements

- A Google account with Google Colab and Google Drive (the free tier is enough). No GPU is needed: MongoDB runs on the CPU, and the results in the report were measured on the standard CPU runtime.
- The notebook installs MongoDB Community Server 8.0.40 and PyMongo 4.20.2 itself, at fixed versions. Python, pandas, matplotlib and the operating system come with Colab and may be newer in a later session; the notebook records the versions of every session in `results/environment.csv`, and those used for the report are listed in [Environment Used for the Reported Results](#environment-used-for-the-reported-results).

## Dataset

Brazilian E-Commerce Public Dataset by Olist, Version 2, Kaggle:
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The 8 CSV files used are included in `data/raw/`, so no Kaggle account is needed. They can also be downloaded from the Kaggle page above (the geolocation file is not used):

```
olist_customers_dataset.csv          olist_order_reviews_dataset.csv
olist_orders_dataset.csv             olist_products_dataset.csv
olist_order_items_dataset.csv        olist_sellers_dataset.csv
olist_order_payments_dataset.csv     product_category_name_translation.csv
```

## How to Run

1. In Google Drive, create the folder `My Drive/DBMS Notebook/raw/` and copy the 8 CSV files from `data/raw/` into it.
2. Open `DBMS_Notebook.ipynb` in Google Colab. It holds the whole program in one cell, divided into numbered sections (the same code as `dbms_notebook.py`).
3. Start from a fresh runtime: **Runtime > Disconnect and delete runtime**, so nothing else is using memory while timings are taken. Keep the standard CPU runtime.
4. Run the notebook (**Runtime > Run all**). It immediately asks for access to Google Drive: choose the account that holds `DBMS Notebook`, tick every permission and continue. If the pop-up is missed, the mount times out with `mount failed` and the run stops; run it again and approve the pop-up.
5. Keep the browser tab open until the run finishes.

**Run time.** The complete run for the reported results took just under 2 hours on the machine in the Environment table, most of it for the tests at 5× (mainly Q4) and the workload mixes.

**If Colab disconnects.** Every result is saved to `My Drive/DBMS Notebook/results/` as soon as it is measured. Run the notebook again: finished experiments print `already done` and are skipped, so the run continues where it stopped.

**To repeat an experiment.** The notebook never overwrites saved timings: `latency_raw.csv`, `consistency.csv`, `storage.csv`, `mixes.csv`, `view_cost.csv`, `result_checks.csv` and `environment.csv` are only added to. Three files are rewritten on every run: `record_counts.csv` and `access_control.csv`, because those checks are repeated, and `latency_summary.csv`, which is recalculated from `latency_raw.csv`. To repeat a timed experiment, delete (or rename) the relevant file in `results/`, or the whole folder for a completely new run. A new run gives slightly different timings from those in the report, because timings vary between runs and machines.

## What Each Part of the Notebook Does

| Sections | What they do | Report |
|---|---|---|
| 1–2 | Mount Google Drive; install and start MongoDB 8.0.40; record the environment | Table IV |
| 3 | Set folders and benchmark settings; save the environment and check the hardware is the same as earlier sessions | III-G, Table IV |
| 4–7 | Load, clean and describe the data; save cleaned tables | III-C |
| 8–11 | Build the three schemas, create indexes, load 1× and validate record counts | III-D, III-J |
| 12 | The six workload queries for each schema | Table III |
| 13–14 | Query parameters, saving and resuming, benchmark functions | III-H |
| 15 | Check that every query returns the same result in all schemas | III-J |
| 16 | Latency, update cost, copy consistency and storage at 1×, 2× and 5× | Tables V, VI; Figs. 2, 3; IV-A, B, D, E |
| 17 | Read-heavy (95/5), balanced (50/50) and write-heavy (5/95) mixes with 1, 4 and 8 clients | Fig. 4; IV-C |
| 18 | Index ablation: every query without secondary indexes (each read limited to 5 minutes) | IV-G |
| 19–20 | Summary tables and figures, built from the saved results | Tables V, VI; Figs. 2–4 |
| 21–25 | Access control test: users and roles, authentication on, six test cases per schema, analyst view cost | III-I; IV-F |

## Key Settings

| Setting | Value |
|---|---|
| Random seed (query parameters) | 42 |
| Timed runs per query | 100 (10 for Q4 and Q6), after 5 warm-up runs (1 for Q4 and Q6) |
| Data scales | 1×, 2×, 5× (copies of the cleaned data with a copy number added to every ID) |
| Workload mixes | 60 s measured per run after a 5 s warm-up |
| Concurrent clients | 1, 4, 8 |
| Index ablation time limit | 5 minutes per read |

## How the Hybrid Schema Was Derived

Algorithm 1 embeds a child entity `c` in its parent `p` only if `c` is not shared, is bounded, is rarely updated, holds no access-restricted data, and `r ≥ τ`, where `r` is the share of the reads of `c` in the workload that also retrieve `p`, and `τ = 0.5`.

| Entity | Read by | Also read the order? | r | Other conditions | Decision |
|---|---|---|---|---|---|
| Order items | Q1, Q2, Q3, Q4 | Yes, all four | 1 | Not shared, bounded (at most 21 per order) | Embed |
| Payments | Q1, Q2 | Yes | 1 | Not shared, bounded | Embed |
| Reviews | Q1 | Yes | 1 | Not shared, bounded | Embed |
| Customers | Q1, Q2 | – | – | Hold access-restricted personal data | Reference |
| Products | Q1, Q4 (renamed by Q6) | – | – | Can be shared by many orders; category updated by Q6 | Reference |
| Sellers | Q1 | – | – | Can be shared by many orders | Reference |

## Environment Used for the Reported Results

| Component | Specification |
|---|---|
| DBMS | MongoDB Community Server 8.0.40, WiredTiger (5.8 GB cache), default settings |
| Deployment | Standalone server on a Google Colab virtual machine |
| Driver and language | Python 3.13.18, PyMongo 4.20.2 |
| Analysis | pandas 2.2.3, matplotlib 3.10.0 |
| CPU and memory | Intel Xeon @ 2.20 GHz, 2 cores; 12.7 GB |
| Storage | 108 GB virtual disk |
| Operating system | Ubuntu 24.04.5 LTS |

`results/environment.csv` records these details for every session; all sessions ran on the same hardware.

## Execution Evidence

The `screenshots/` folder shows the notebook running, in order. The FutureWarning lines in 05a–05d are a pandas notice about a future version and do not affect any result:

| File | Shows |
|---|---|
| `01_install_environment.png` | Sections 1–2: MongoDB 8.0.40 installed and running; environment for Table IV |
| `02a_dataset_description.png` | Sections 4–5: table shapes, duplicate rows removed and date range |
| `02b_dataset_description.png` | Sections 5–6: category cleaning, records per table and distributions |
| `03_record_counts.png` | Section 11: record counts of all three schemas match the cleaned data |
| `04_result_check.png` | Section 15: all queries return the same result in all schemas |
| `05a_benchmark_progress.png` | Section 16: results at 1× and loading and results at 2× |
| `05b_benchmark_progress.png` | Section 16: rest of 2×, loading and results at 5× |
| `05c_benchmark_progress.png` | Sections 16–18: rest of 5×, workload mixes and checks after the mixes, start of the index ablation |
| `05d_benchmark_progress.png` | Sections 17–18: checks after the mixes, then the index ablation, including the referenced Q4 stopped after 300 s (timed out) |
| `06a_table_v.png` | Section 19: the timed-out query, then Table V (Q1–Q4) |
| `06b_table_v.png` | Section 19: Table V (Q4–Q6) |
| `07a_tables.png` | Section 19: update cost of Q5 and Q6, and Q6 copy consistency at 1× and 2× |
| `07b_tables.png` | Section 19: Q6 copy consistency at 5×, and storage |
| `07c_tables.png` | Section 19: end of storage, and workload mix throughput |
| `07d_tables.png` | Section 19: index ablation (Q1–Q5) |
| `07e_tables.png` | Section 19: index ablation (Q5–Q6) |
| `08a_figures.png` | Section 20: Fig. 2 and the top of Fig. 3 |
| `08b_figures.png` | Section 20: rest of Fig. 3 and the top of Fig. 4 |
| `08c_figures.png` | Section 20: rest of Fig. 4, and the figures saved |
| `09a_access_control.png` | Sections 21–23: users created, MongoDB restarted with authentication, start of the access control results |
| `09b_access_control.png` | Sections 22–23: authentication on, then the access control results for every schema and setup |
| `09c_access_control.png` | Sections 23–24: whether the policy was fully enforced, and the cost of the analyst view |

In the notebook output, the table headed "Table VI: Update Cost" averages the Q6 runs of Table V. The report's Table VI instead uses the table "Q6 Copy Consistency While Renaming", where a separately drawn set of 10 categories (partly overlapping with those of Table V) was renamed while a second connection counted the copies; this is why its Q6 counts and times differ.

The numbers in the report are taken from the files in `results/` (the second complete run). `results_run1/` holds the first complete run; apart from near-ties, it ranks the schemas in the same order for every query, scale and workload mix.

In `results_run1/environment.csv`, session `20261211-033648` shows an AMD EPYC 7B12 CPU. That session was a short re-check on a different Colab machine and only wrote `record_counts.csv`, `result_checks.csv` and `access_control.csv`, which are pass/fail results with no timings. All timings in `results_run1/` come from the `20261210-*` sessions on the Intel Xeon machine.

## Licence and Data Use

- **Code:** MIT Licence (see `LICENSE`).
- **Dataset:** the files in `data/raw/` are the unmodified Brazilian E-Commerce Public Dataset by Olist, Version 2, created by Olist and published on Kaggle under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International licence (CC BY-NC-SA 4.0, https://creativecommons.org/licenses/by-nc-sa/4.0/). They are redistributed here unchanged, under the same licence, for non-commercial academic use. The MIT licence does not apply to them.

Please cite the dataset as: Olist, "Brazilian E-Commerce Public Dataset by Olist," Version 2, Kaggle, Oct. 2021. Available: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

## Notes

- The secondary indexes of each schema are listed in Section 9 of the notebook (`INDEXES`). `_id` indexes are always kept: MongoDB requires one on every collection. The ablation removes only the secondary indexes added for Q1–Q6.
- In the ablation, the referenced Q4 without the index on `order_items.order_id` did not finish within the 5-minute limit and is recorded as timed out; with the index it takes about 14 s.
- The access control test (Sections 21–25) restarts MongoDB with authentication on and turns it off again at the end. If a run stops in the middle, Section 2 detects this on the next run and turns authentication off automatically.
