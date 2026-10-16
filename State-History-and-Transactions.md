# State, History, and Transactions

[Prev: Plugins-and-LuaBridge](Plugins-and-LuaBridge) | [Up: Home](Home) | [Next: Remote-Runtime](Remote-Runtime)

## Transaction database

Path: `execution.transactionDatabasePath` (XDG cache). Implementation: `core/state/transaction_database*.cpp` (LMDB).

### Run states

`open`, `recovered`, `failed`, `committed`

### Item statuses

`planned`, `running`, `success`, `failed`, `committed`

### Recovery flow

Before a new mutating run, executor checks for an active run. Items already `success`, `failed`, or `committed` are skipped. Others reconcile via `getMissingPackages` or replay. Successful completion commits the run; optional deletion of committed runs is config-driven.

Disable with CLI `--no-transaction-db` or config.

## History and snapshot

`history_manager.cpp` appends JSONL events when `history.enabled` and `history.trackInstalled`.

`snapshot` export reads this history, not arbitrary machine package managers. Empty snapshot usually means tracking was off or packages were not installed through ReqPack flows.

## Native rqp state

`rqp_state_store.cpp` persists per-package directories under `rqp.statePath` with metadata, manifest copy, and artifact lists.

## Config state (human managed)

Not in Core code paths but consumed by Core:

- `config.lua`, `remote.lua`
- Registry Git cache under XDG data `repos`

See ReqPack wiki [Data, State, and Trust](https://github.com/Coditary/ReqPack/wiki/Architecture-Data-State-and-Trust).

[Prev: Plugins-and-LuaBridge](Plugins-and-LuaBridge) | [Up: Home](Home) | [Next: Remote-Runtime](Remote-Runtime)
