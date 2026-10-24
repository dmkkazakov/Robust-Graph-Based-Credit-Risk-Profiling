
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
- month: monthly date label in 2024, not the time a record became available
- sender: sending entity identifier, referencing entities.csv
- receiver: receiving entity identifier, referencing entities.csv
- operating_volume
- txn_frequency
- treasury_flow
- overdue_flag
- hidden_channel: synthetic visibility label; the row remains present in this file

## graph_features.csv
- entity_id: unique join key referencing entities.csv
- total_inflow
- total_outflow
- top1_inflow_share
- treasury_dependency_ratio
- inflow_volatility
- contagion_proxy
- default_flag: synthetic binary target, not an input feature

These are static entity-level feature rows. No feature timestamp or out-of-time
split is supplied; rebuild features at each evaluation cutoff before making a
forecasting claim. The CSV files do not establish real-world data provenance.
