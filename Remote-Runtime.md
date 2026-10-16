# Remote Runtime

[Prev: State-History-and-Transactions](State-History-and-Transactions) | [Up: Home](Home) | [Next: Export-Audit-SBOM-Snapshot](Export-Audit-SBOM-Snapshot)

Implementation under `core/remote/`.

## Server (`serve_remote*.cpp`)

TCP command server used by `rqp serve --remote` (CLI wiring in **reqpack**).

Features:

- Text protocol with optional JSON lines mode (`--json`)
- Token or username/password auth; users from `remote.lua`
- Readonly mode blocks mutating commands
- Upload handling for remote `install` of local files (text/auto protocol)
- Admin commands: `shutdown`, `connections count`, `connections list`, `reload-config`

`--http` and `--https` flags are reserved; not production-ready.

## Client (`remote_client.cpp`)

`rqp remote <profile>` reads profiles from XDG `remote.lua` (`remote_profiles.cpp`).

Forwarded commands reuse the same request parser and orchestrator pipeline on the server after auth checks.

## Coverage note

TCP glue is excluded from Core coverage headline metrics but covered by integration tests when enabled.

User-facing protocol detail: [ReqPack Remote Protocol Reference](https://github.com/Coditary/ReqPack/wiki/User-Guide-Remote-Protocol-Reference).

[Prev: State-History-and-Transactions](State-History-and-Transactions) | [Up: Home](Home) | [Next: Export-Audit-SBOM-Snapshot](Export-Audit-SBOM-Snapshot)
