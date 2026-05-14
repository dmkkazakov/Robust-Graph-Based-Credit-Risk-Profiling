
# Schema

## entities.csv
- entity_id: legal entity identifier
- is_core: treasury/core node indicator
- sector: economic sector
- leverage: debt / EBITDA proxy
- ebitda_margin: profitability ratio
- current_ratio: liquidity proxy
- log_assets: logarithm of assets
- interest_coverage: interest servicing capacity

## transactions.csv
- month
- sender
- receiver
- operating_volume
- txn_frequency
- treasury_flow
- overdue_flag
- hidden_channel

## graph_features.csv
- total_inflow
- total_outflow
- top1_inflow_share
- treasury_dependency_ratio
- inflow_volatility
- contagion_proxy
- default_flag
