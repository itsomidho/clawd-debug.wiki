`icons` (in `/plugin`, clawd-debug's options): `auto` uses VS Code's Codicons when a Nerd Font is installed, else symbols every font has; `line`, `nerd`, `outline`, `simple` or `off` force one, the same choices as clawd-git.

## Every option

As `clawd-debug` declares them; set them in `/plugin` (or `/config`), or from a shell with `claude plugin configure clawd-debug@itsomidho`.

| Setting | Key | Default | What it does |
|---|---|---|---|
| Icons | `icons` | `auto` | auto: with a Nerd Font installed, line icons (VS Code's Codicons); else symbols every font has. line, nerd, outline, simple or off to force one. One of: `auto`, `line`, `nerd`, `outline`, `simple`, `off`. |
