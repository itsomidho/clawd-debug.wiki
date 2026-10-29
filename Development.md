```
node --test 'helper/test/*.test.mjs'
claude plugin test .
```

The first runs the helper against real debuggers: Node always, Python when debugpy is installed (`/dbg setup`). Set `CLAWD_DEBUG_PHP_DIR` to a folder a running Docker container with Xdebug serves (a WordPress site adds the WordPress tests) to run the PHP ones too; they copy their files into `<folder>/.clawd-debug/` and remove them after. The second tests the pane and Claude's tools.

## Releasing

A release is a version bump in `.claude-plugin/plugin.json` pushed to `main`: the repository's `release` workflow then tags it `vX.Y.Z` and publishes a GitHub release whose notes are the commit's message (less its first line). A version tagged by hand is left alone.

1. Bump `version` in `.claude-plugin/plugin.json`; update the README when behaviour changed.
2. `claude plugin validate .` and `claude plugin test .`
3. Commit to `main` as `clawd-debug X.Y.Z: <what changed>`, with the notes as bullets in the body, and push.

Installed copies pick it up with `claude plugin update clawd-debug@itsomidho`.

## Source

[github.com/itsomidho/clawd-debug](https://github.com/itsomidho/clawd-debug) · [issues](https://github.com/itsomidho/clawd-debug/issues) · MIT
