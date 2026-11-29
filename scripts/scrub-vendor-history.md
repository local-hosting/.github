# Scrub vendor names from git history (local-hosting org)

**Policy:** `local-hosting/*` repos must not contain banned vendor product names in committed files or commit messages. Enforcement lives in the maintainer's user Cursor rules, not in org package repos.

## Before merge (PR branches)

```bash
git log origin/main..HEAD -p | rg -i 'VENDOR_PATTERN_FILE' && exit 1
# VENDOR_PATTERN_FILE — keep the regex in your user Cursor rule, not in this repo.
```

Squash dirty messages:

```bash
git reset --soft origin/main
git commit  # neutral message
git push --force-with-lease origin HEAD
```

## Full repo history (maintainers only)

Requires [git-filter-repo](https://github.com/newren/git-filter-repo). **Never force-push `main`** without org sign-off.

Use `--replace-text` and `--message-callback` with patterns from the user Cursor rule. Verify with `git log -p | rg -i` against those patterns before republishing mirrors.

## Working tree

Fix forward on topic branches; schedule `git filter-repo` when old blobs must be rewritten on `main`.