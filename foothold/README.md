# Desk foothold

Shared settings for all repos under `~/Documents/GitHub/local-hosting`.

| File | What it does |
|------|----------------|
| `consumer-scopes.json` | Which npm scopes use GitHub Packages |
| `desk.repos.yaml` | Which git repos belong on this desk |
| `org-scan.json` | How to scan every repo for leaked tokens |

One-time laptop setup:

```bash
mkdir -p ~/.config/foothold
ln -sfn ~/Documents/GitHub/local-hosting/.github/foothold/consumer-scopes.json \
  ~/.config/foothold/consumer-scopes.json
```

Clone or refresh the desk:

```bash
cd ~/Documents/GitHub/local-hosting
foothold desk sync --file .github/foothold/desk.repos.yaml --cwd .
```

In a product repo:

```bash
foothold install
```

Uses neighbors on disk when they exist; otherwise the registry.

CI:

```yaml
permissions:
  contents: read
  packages: read
steps:
  - uses: westlane/foothold/.github/actions/install@main
```

No extra packages secrets. Set `registry-only: true` on the action only when siblings are checked out but must come from the registry.
