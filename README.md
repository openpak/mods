# Mods Server

OpenPak's Mods Server.

| | |
| --- | --- |
| Role | Mod catalogue: cosmetic and local mods per title, installed by an emulator with one tap; provenance and licence recorded for every package; no game assets hosted |
| Depends on | PostgreSQL; the OpenPak website issues the `/api/v1` bearer tokens |
| Image | `ghcr.io/openpak/mods` |
| Licence | AGPL-3.0-only |

## What it serves

| Feature | What |
| --- | --- |
| Mod manifest | Published mods per title: id, version, sha256, size, licence, summary, package URL |
| Package download | The mod zip; `ETag` is the sha256 |
| Submissions | Upload a package (bearer); refused with the reason unless it passes the gate |
| Favourites | Per-user favourites (bearer) |
| Curation | Internal queue, publish, reject and takedown (internal key) |

## Run

```sh
cp example.env .env; set -a; . ./.env; set +a
go run ./cmd/mods
```

Ports, environment and image are in [Deploy](docs/deploy.md).

## Docs

- [Protocol](docs/protocol.md)
- [Deploy](docs/deploy.md)

PRDs: openpak/prds (private)

## Local testing and contributing

Run the clean-checkout check without owner credentials or production access:

```sh
GOWORK=off go vet ./... && GOWORK=off go test -race ./...
```

Use `example.env` and a throwaway local PostgreSQL for local runs.

- **Quickstart & starter tasks:** [Repository quickstarts](https://docs.openpak.org/contributors/quickstarts/) · [Contributor backlog](https://docs.openpak.org/contributors/backlog/) · [Ports](https://docs.openpak.org/contributors/ports/)
- **Owner & triage:** `core` team · [Issues](https://github.com/openpak/mods/issues) · [CONTRIBUTING.md](https://github.com/openpak/.github/blob/main/CONTRIBUTING.md) · [SECURITY.md](https://github.com/openpak/.github/blob/main/SECURITY.md)

## Licence

AGPL-3.0-only. See [LICENSE](LICENSE).
