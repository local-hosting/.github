# AGENTS — local-hosting desk foothold

| Rule | Detail |
|------|--------|
| SSoT | Scopes / clone map / org-scan live **only** here |
| No copies | Do **not** add `consumer-scopes.json` or `consumerInstall` / `devRegistry` into product repos |
| Laptop | `foothold install` (portals siblings). Symlink or `FOOTHOLD_SCOPES_PATH` → this `consumer-scopes.json` |
| CI | `uses: westlane/foothold/.github/actions/install@6247017eda795be1744a6073f7ec05b863226b79` (+ matching `scan@…`); no sibling checkout PAT |
| Scan | `foothold scan --config .github/foothold/org-scan.json` from desk root |
| Neutrality | No product-host names in committed org/desk files |

Prefer each child checkout’s own `AGENTS.md` when editing that package. Human setup: [README.md](README.md).
