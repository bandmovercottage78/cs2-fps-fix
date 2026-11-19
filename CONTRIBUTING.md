# Contributing to CS2 FPS Fix

Thanks for helping make CS2 run smoother for more people.

## Ways to contribute

| You are… | You can… |
|---|---|
| A player | Report bugs, share before/after benchmarks, vote in [Discussions](https://github.com/bandmovercottage78/cs2-fps-fix/discussions) |
| Someone who knows CS2 settings well | Suggest or correct a setting, launch flag or autoexec line, with a source |
| A translator | Add a locale in `locales/` and translate `README.<lang>.md` |
| A developer | Fix a [`good first issue`](https://github.com/bandmovercottage78/cs2-fps-fix/labels/good%20first%20issue) |

## Rules for settings

Every recommended change must:

1. Touch only the game's own settings or config files, Steam launch options or a Windows option. **No injection, no memory access, no process changes.** PRs that do any of this will be closed.
2. Come with a source: a benchmark (the app's CSV export is fine), patch notes or documentation.
3. Have a one-line, plain-language reason that the app shows next to it.
4. Be covered by backup and restore.

Myths are documented, not silently dropped: if a popular flag does nothing in CS2, add it to *Left out on purpose* with the reason.

## Development setup

```bash
git clone https://github.com/bandmovercottage78/cs2-fps-fix.git
cd cs2-fps-fix
# toolchain: Rust stable, Node 20+, pnpm
pnpm install
pnpm tauri dev
```

## Pull request checklist

- [ ] One logical change per PR, linked to an issue (`Closes #123`)
- [ ] `pnpm lint` and `cargo test` pass
- [ ] User-facing changes are added to `CHANGELOG.md` under **Unreleased**
- [ ] Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:` …)

## Code of conduct

Be kind and constructive. Cheating tools, requests for them and harassment are not welcome here.
