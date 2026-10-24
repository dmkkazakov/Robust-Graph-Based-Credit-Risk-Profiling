
# Robust Graph-Based Credit Risk Profiling Dataset

Synthetic companion dataset for the paper:

**"Robust Graph-Based Credit Risk Profiling Under Incomplete Transaction Networks"**
by Dmitry Kazakov.

Dataset generated: 2026-05-14 UTC

## Published data and evidence status

The files in this repository are synthetic fixtures. They are not anonymized
records from a bank or participating companies. This statement describes the
public dataset only; it does not establish the provenance of any separate data
that may be discussed in another manuscript version.

The checked-in files contain 500 unique entities, 12,312 transaction rows across
12 monthly dates from January to December 2024, and 500 graph-feature rows. The
entities cover six sectors. `default_flag` contains 77 positive synthetic labels
and 423 negative labels.

This repository does not currently contain a data-generation script, trained
models, an evaluation split, or a reproducible GNN-versus-boosting benchmark.
The proposed experiments below are intended uses, not completed validation.
No production performance or empirical improvement on real corporate data can
be inferred from these CSV files alone.

`graph_features.csv` contains one static feature row per entity, with no feature
cutoff date. Time-based evaluation requires rebuilding features using only the
information available at each cutoff. The `hidden_channel` field is an exposed
synthetic scenario label; marking a row as hidden does not remove it from the
published transaction file.

## Contents

- entities.csv — borrower financial profiles
- transactions.csv — multiplex transaction network
- graph_features.csv — engineered graph-risk features
- schema.md — field descriptions

## Synthetic design assumptions

The dataset is intended to illustrate the following methodological assumptions;
the current repository does not independently validate the generator or model:

- Core-periphery transaction topology
- Multiplex transaction layers
- Treasury dependencies
- Hidden channels and incomplete visibility
- Volatility and concentration-based risk generation
- Synthetic default generation

## Key Features

### Node-level
- leverage
- EBITDA margin
- current ratio
- interest coverage
- sector
- core/periphery role

### Graph-level
- inflow concentration
- treasury dependency
- contagion proxy
- volatility

## Intended Use

- GNN experiments
- XGBoost benchmarking
- Network stress-testing
- Feature stability experiments
- Graph analytics demos

## Citation

Kazakov, D. (2026).
Robust Graph-Based Credit Risk Profiling Under Incomplete Transaction Networks.

