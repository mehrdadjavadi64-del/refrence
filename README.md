# ATRA Refrence — Public Reference Intelligence Repository

This repository distributes versioned, owner-curated, static JSON reference datasets for ATRA.
The repository name is intentionally `refrence` to match the existing repository URL.

## First publication layout

```text
README.md
schemas/
  reference-index.schema.json
v1/
  reference-index.json
  reference-index.json.asc       # create only after provisioning the real signing key
  data/
    urls/
    messages/
    apps/
    files/
    network/
    sources/
```

The initial IOC lists are intentionally empty. Do not interpret an empty list as proof
that a URL, file, application or message is safe. Existing built-in ATRA rules remain
active. The common-port and port-service files are descriptive catalogs, not threat lists.

## Trust model

ATRA verifies `reference-index.json` with its dedicated pinned Reference OpenPGP key.
It then verifies every listed file using the SHA-256 value in the signed index.
Do not upload unsigned `.asc` placeholders. Create the detached signature only after
the real Reference signing key has been securely provisioned.

## Dataset base URL

https://raw.githubusercontent.com/mehrdadjavadi64-del/refrence/main/v1/

All index `path` values are relative to this `v1/` directory.
The app must use a fixed HTTPS origin and must reject traversal or alternate hosts.
