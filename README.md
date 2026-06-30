# models

Model catalog consumed by [CLIProxyAPI-cost-limits](https://github.com/ayakolin/CLIProxyAPI-cost-limits).

`models.json` mirrors the upstream catalog at `router-for-me/models` and
additionally registers `claude-sonnet-5`.

The proxy fetches this file on startup and every 3 hours
(see `internal/registry/model_updater.go` → `modelsURLs`):

    https://raw.githubusercontent.com/ayakolin/models/refs/heads/main/models.json

## Updating

Keep `models.json` a strict superset of upstream so no provider/model is lost.
To re-sync from upstream and re-apply local additions:

    curl -fsSL https://raw.githubusercontent.com/router-for-me/models/refs/heads/main/models.json -o models.json
    # re-insert local additions (e.g. claude-sonnet-5), then commit
