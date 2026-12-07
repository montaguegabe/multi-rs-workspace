# multi-rs-workspace

Workspace for the Rust + Tauri remake of **multi**. Do **not** push to or modify the old public/private `multi`, `multi-desktop`, `multi-workspace`, or `multi-react` remotes from here.

## Gabe-stated target (2026-10-22)

- Implement **multi in Rust**.
- Replace the **Electron** desktop with **Tauri**.
- Use a **new workspace** and **new repos** (this tree). Do not reuse the existing multi repos as the remake destination.
- Use the **old multi** trees as **reference only**: the public `multi` workspace checkout (`multi-cli`, `multi-desktop`, `multi-react`); its location varies per machine.
- Work on **CTO’s computer (the box)** — not Gabe’s Mac for long-running Fable.
- Since 2026-11-01 the `multi` command on Gabe’s Mac is a shim that runs `cargo run --release` against this checkout’s `multi-rs` crate, so `main` here must always build and pass `cargo test`.
- Prefer Fable coding judgment for crate/layout details Gabe did not specify. Do not invent product scope beyond replacing multi’s workspace tooling + desktop with Rust + Tauri.

Agentic dispatch/coordination: machine-wide `~/AGENTS.md`.

## Layout

| Path | Repo | Purpose |
| --- | --- | --- |
| `multi-rs/` | montaguegabe/multi-rs | Rust multi (CLI/core) |
| `multi-rs-desktop/` | montaguegabe/multi-rs-desktop | Tauri desktop |

Reference (read-only): the original `multi` workspace checkout on the current machine.

## Status (2026-10-31)

- **Published and public (2026-11-10).** All repos here are public. The CLI repo ships to PyPI as `multi-workspace` via `.github/workflows/release.yml` (maturin `bin` wheels for macOS/Linux/Windows + sdist): every push to `main` publishes the next patch version, tags it and creates a GitHub release; raising `version` in the root `Cargo.toml` makes the next release that minor/major, and a pre-release version there (`4.0.0-beta.1` was published as `4.0.0b1` on 2026-12-06) is published as a PyPI pre-release with the beta number auto-incremented on later pushes until the stable version is set. `4.0.0` (2026-12-06) is the first stable Rust release; 3.x was Python. Publishing uses the PyPI trusted publisher configured for this repo and workflow (since 2026-12-06; `4.0.0b1` was the first upload), or a `PYPI_API_TOKEN` secret when present. Commits that must not cut a release carry `[skip ci]`. Since 2026-12-07 every release also publishes `multi-core` and `multi-cli` to crates.io (`cargo install multi-cli`) through crates.io trusted publishing for this repo and workflow; `scripts/set-version.sh` keeps the CLI crate's dependency on the core crate at the release version. The desktop app depends on the published `multi-core` crate rather than a path, so a core change reaches the desktop by releasing multi-rs first and bumping the dependency. The old Python repo's release workflow was removed and its README points here. The multi.bighelp.ai documentation site lives in this repo's `docs/` (zensical, deployed by `.github/workflows/docs.yml` to GitHub Pages with the custom domain) since 2026-12-07; documentation-only pushes do not trigger the release workflow.
- `multi-rs`: CLI/core implemented; `cargo test` passes on macOS and Linux.
- `multi-rs-desktop`: Tauri 2 + React app implemented over `multi-core`; builds and runs on macOS. Released as Multi Desktop 5 (5.0.0-beta.1 on 2026-11-29, stable 5.0.0 on 2026-12-06, notarized, behind the `latest` download links): `.github/workflows/release.yml` builds Apple Silicon and Intel DMGs on every push to `main` and, when the Apple signing/notarization and AWS secrets are set, `scripts/publish-release.sh` uploads them to the release bucket behind the multi.bighelp.ai download links (`mac-beta/` + `Multi-Desktop-beta-<arch>.dmg` for pre-release versions, `mac/` + `latest` for stable) and creates a GitHub release; bumping the version in `src-tauri/tauri.conf.json`, `package.json` and `src-tauri/Cargo.toml` cuts a release. The signing, notarization and AWS secrets were added on 2026-12-06 (App Store Connect key "Multi Desktop Notary", Developer role), so CI publishes signed, notarized DMGs on its own from the next version bump; 5.0.0 itself was signed, notarized and published from a laptop with that script. In-app updates since 5.1.0 (2026-12-07): the app polls `mac/latest.json` on launch, offers the update and restarts (`src-tauri/src/updater.rs`); updater archives are signed with the `TAURI_SIGNING_PRIVATE_KEY` secret and verified against the public key in `tauri.conf.json`. Not yet done: Windows/Linux verification.
- Ported (2026-11-01): `multi skills install [--dev]` from the Python CLI. `--dev` runs the `multi-skills` repo's `scripts/install-dev.sh` (from the BoilerSync `skills` template) to symlink the checkout into `~/.agents/skills` and `~/.claude/skills`; without it, `npx skills add` copies the published skills.
- 2026-11-01: `multi sync codex` (root `AGENTS.override.md` for Codex) and `multi sync skills` (root `.agents/skills` links) are implemented here with parity to the Python CLI. Both exist because Codex reads one instruction file per directory from the git root down to cwd and searches skills upward only, while Claude Code already discovers nested `CLAUDE.md` and `.claude/skills`; re-check both tools' discovery rules when touching them.

## Conventions

- Workspace git hooks live in `.githooks` (gitleaks on commit and push); `multi hooks status` should report every repo installed.

- Never check in secrets or Gabe personal absolute paths in published docs (local AGENTS may name box paths for agents).
- Never bind `0.0.0.0` / public listeners for local tooling.
- Commit and push each affected sub-repo, then this workspace root.
