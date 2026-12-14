# op-safe

A metadata-first 1Password CLI helper for local agents: list accounts,
vaults, items, and fields without ever printing a secret value, mint a
non-secret `op://` reference for one field, save exactly one selected
secret into a mode-0600 temp file, and clean it up afterwards.

One shell script, `op-access.sh`. Its contract is the point:

- `accounts`, `status`, `signin`, `vaults`, `items`, `fields` print
  metadata only. No field value ever reaches stdout.
- `reference` prints the non-secret `op://vault/item/field` string, so an
  agent can hold a pointer instead of a value.
- `save` reads one `op://` reference and writes it to a mode-0600 file
  under the tool's own `/tmp/op-safe-op` prefix. It prints the path and
  nothing else.
- `cleanup` securely removes a file that `save` created and refuses to
  remove anything else.

Read [docs/quickstart.md](docs/quickstart.md) first: it is the numbered
path from nothing to a saved-and-cleaned secret.

## Family

This tool ships from the **secure-agent-access** family: independent,
single-purpose packages for agent credential access. Siblings:

- the 1Password install + sharing package (`install-op.sh`, `op-read`,
  `op-copies.sh`): `github.com/kylebrodeur/op-agent-access` - `op-read`
  is the one tool that streams a secret value; this tool never does.
- `access/`: the folder-scoped GCP agent identities engine + the `agsec`
  CLI (released from the family directory).

`agent-access-toolkit` (`agsec`) is the family's CLI: init, setup,
doctor, and scope management for folder-scoped GCP agent identities.

## Install

```bash
# needs: bash, the 1Password CLI (op), jq, and python3 for the reference build
# from a checkout:
./op-access.sh help
```

The 1Password desktop app must be unlocked, with `Settings > Developer >
Integrate with 1Password CLI` enabled; `op-access.sh signin` starts that
sign-in when needed.

## In the family

op-safe is the pointer-only secrets tool of the **secure-agent-access**
family (see "Family" above); it is also vendored by consumers who only
need `op://` resolution, through its own repo:
`github.com/kylebrodeur/op-safe`. [llms.txt](llms.txt) is the map of
this repo's docs for agents.

Run the tests with `tests/run-tests.sh` (check date: 2026-10-22, 29
passing).