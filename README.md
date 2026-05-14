
# Robust Graph-Based Credit Risk Profiling Dataset

Synthetic companion dataset for the paper:

**"Robust Graph-Based Credit Risk Profiling Under Incomplete Transaction Networks"**
by Dmitry Kazakov.

Dataset generated: 2026-05-14 UTC

## Contents

- entities.csv — borrower financial profiles
- transactions.csv — multiplex transaction network
- graph_features.csv — engineered graph-risk features
- schema.md — field descriptions

## Dataset Design

The dataset follows the methodology from the manuscript:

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

