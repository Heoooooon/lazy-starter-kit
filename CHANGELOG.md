# Changelog

All notable changes to **lazy-starter-kit** are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project aims to follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- macOS installs end with a results board: a ✅ / ❌ / ⏭ row per step, an
  automatic read-only `--doctor` summary, and one final line (`🎉 설치 완료` or
  `❌ N개 실패: <step> → <fix>`). Set `STARTER_KIT_AUTO_DOCTOR=0` to skip the doctor.
- Real (non-dry-run) macOS installs save their full output to
  `~/Library/Logs/lazy-starter-kit/install-<time>.log` and print the path at the end.
- A Homebrew pre-flight check stops the macOS installer before any change when
  Homebrew must be installed but the account is not an administrator, or no
  interactive terminal is available without `--yes`, and explains the fix.

### Fixed
- `./install.sh --dry-run` on a Mac without Homebrew no longer stops silently
  with exit code 1 right after previewing the Homebrew install.
- The macOS GUI passes `--profile <id>` for named presets (`recommended`,
  `full`, `minimal`, `work`) in both in-app runs and first-time Terminal
  handoffs, while keeping `--only <steps>` for custom component selections.
  Switching from `ai` to an advanced preset now updates the saved
  `install-profile` marker and displays the chosen preset name in offline
  previews.

## [0.15.4] - 2026-10-13

Patch release for v0.15.3. The public interface is unchanged.

### Fixed
- Windows source-checkout previews use the same winget package detection as
  installation, skipping Git and Node.js LTS when already installed.
- Windows onboarding's no-change regression excludes only PowerShell's
  `StartupProfileData-NonInteractive` runtime metrics file from its hash comparison.

### Changed
- The four-language README quick-start commands suppress Git's detached-HEAD
  advice, and explain that Windows double-click installation may add winget
  Node.js alongside mise-managed Node.js.
- Windows launcher tests explicitly warn when PowerShell 7 module-path isolation
  is skipped and report when it is exercised.

## [0.15.3] - 2026-10-13

Patch release for v0.15.2. The public interface is unchanged.

### Fixed
- The Windows GUI runs the installer payload in a child PowerShell process,
  preventing native stderr and in-process stream redirection from breaking
  installation ([PR #41](https://github.com/Heoooooon/lazy-starter-kit/pull/41)).

### Changed
- Windows setup documentation explains how to unblock downloaded files when
  Smart App Control blocks the launcher
  ([PR #42](https://github.com/Heoooooon/lazy-starter-kit/pull/42)).

## [0.15.2] - 2026-10-09

Patch release for v0.15.1. The public interface is unchanged.

### Fixed
- Windows double-click launchers (`Install-lazy-starter-kit.cmd`,
  `Lazy-Starter-Kit-Installer.cmd`) work when typed in a PowerShell 7
  terminal. They inherited PowerShell 7 module paths, so Windows PowerShell
  lost `Get-FileHash`: the integrity check or the Claude Code install failed.
  `windows/install.ps1` also drops PowerShell 7 module paths when Windows
  PowerShell is started by a PowerShell 7 process (for example `Start-Process`)
  ([PR #38](https://github.com/Heoooooon/lazy-starter-kit/pull/38)).
- Windows prerequisites no longer warn `could not adjust execution policy:
  Security error.` after successfully saving the CurrentUser policy under the
  documented `-ExecutionPolicy Bypass` command
  ([PR #38](https://github.com/Heoooooon/lazy-starter-kit/pull/38)).

## [0.15.1] - 2026-10-03

Patch release for v0.15.0. The public interface is unchanged.

### Fixed
- Windows rejects blank profiles and malformed `-Only`/`-Skip` selectors
  before dispatch, rather than silently expanding an empty selection to a
  full developer installation ([PR #33](https://github.com/Heoooooon/lazy-starter-kit/pull/33)).
- macOS and Linux keep `--no-agents` in effect when a later `--skip` is
  supplied, so combining the switches no longer installs agents depending
  on argument order ([PR #34](https://github.com/Heoooooon/lazy-starter-kit/pull/34)).
- Windows `-Doctor` only reports the PowerShell profile block as present
  when it is a single complete block matching the kit's template. A
  begin-only, duplicated, out-of-order or truncated block now fails the
  check with a repair hint instead of passing on a tag-string match ([PR #35](https://github.com/Heoooooon/lazy-starter-kit/pull/35)).
- macOS and Linux `--doctor` reject damaged or incomplete/outdated managed
  shell blocks instead of accepting a begin marker alone ([PR #36](https://github.com/Heoooooon/lazy-starter-kit/pull/36)).

## [0.15.0] - 2026-10-02

### Added
- **Four-language setup guides:** English is the main README, with
  [Simplified Chinese](README.zh-CN.md), [Japanese](README.ja.md) and
  [Korean](README.ko.md) translations and a shared language switcher.
  `README.en.md` keeps older links working.

### Changed
- **Only verified releases become install targets.** Releases stay draft until
  CI, packaging, signing and attestation succeed. Bootstraps and updates select
  the newest published GitHub Release, not an unfinished tag, and stop if the
  official release cannot be resolved ([PR #8](https://github.com/Heoooooon/lazy-starter-kit/pull/8)).
- Non-Korean READMEs use an English hero image; platform guides and removal
  guidance now match the current README layout and no-uninstall policy (#29-31).

### Fixed
- **macOS Homebrew setup handles inherited mode flags and password prompts.**
  `--yes` stays non-interactive; ordinary terminal installs can prompt through
  `/dev/tty`, including under `curl | bash`
  ([PR #5](https://github.com/Heoooooon/lazy-starter-kit/pull/5), thanks @agiletalk).
- **Windows preserves files with damaged managed-block markers** instead of
  rewriting them ([PR #16](https://github.com/Heoooooon/lazy-starter-kit/pull/16)).
- **Windows full-inventory `-Doctor` exits `1` for missing shell configuration,**
  including PowerShell profile blocks and `starship.toml`
  ([PR #18](https://github.com/Heoooooon/lazy-starter-kit/pull/18)).
- Linux bootstrap stops on fetch or checkout failure instead of using stale code.

## [0.14.1] - 2026-09-27

Security patch for v0.14.0. Download v0.14.1 rather than v0.14.0; the public
interface is unchanged.

### Security
- **Piped bootstraps no longer run code from the current directory**
  ([PR #14](https://github.com/Heoooooon/lazy-starter-kit/pull/14)).
  `curl … | bash` on macOS and Linux, including the macOS piped `--dry-run`
  preview, could source `scripts/lib.sh` or hand off to `install.sh` from the
  working directory instead of a verified checkout. The Linux bootstrap now also
  refuses an existing checkout with local changes, as macOS already did.

## [0.14.0] - 2026-09-07

### Added
- **Minimal AI setup on macOS, Linux and Windows.** The `ai` profile prepares
  Git, Node.js LTS/npm, Claude Code, Codex, shell safety hooks and the PATH needed
  in a new terminal. Other runtimes, Docker and shell cosmetics remain optional.
- **Verified first-run actions in the native installers.** Required commands must
  execute successfully before practice-folder launch and prompt copying become
  available. Login, folder trust and prompt submission remain manual; executable
  checks do not verify provider subscriptions or account access.
- **Separate Install and Preview actions.** Packaged macOS and Windows previews
  work offline without installing prerequisites or creating practice folders.
  The macOS first-time Terminal handoff has a read-only result-check continuation.
- **Profile and first-use regression coverage.** Tests exercise legacy profiles,
  invalid selectors, missing/broken commands, safety-hook failures, fresh-shell
  PATH, quoted practice paths, clipboard copy and user-file preservation.

### Changed
- **Pre-1.0 breaking default change:** ordinary CLI, GUI and double-click installs
  now start with `ai`, rather than the previous full CLI or recommended GUI
  developer bundle. Explicit `recommended`, `full`, `minimal`, `work` and custom
  step selections retain their existing meanings.
- **AI-scoped diagnostics.** Use `--profile ai --doctor` or `-Profile ai -Doctor`.
  macOS also provides `--doctor-json` for AI readiness and uses completed-profile
  metadata for bare doctor; Linux bare doctor checks AI tools. Windows bare doctor
  retains its full inventory. Explicit full diagnostics remain available.
- **Optional agents stay outside the minimal setup.** An inherited `HERMES=1`
  does not expand `ai`; use an explicit developer profile with its agents step
  when opting into Hermes. Claude Code and Codex remain the supported defaults.

### Fixed
- GUI readiness and preview output stay within the native window, including
  long failure details and minimum-size layouts.
- Independent developer app builds have distinct bundle identities, and GUI
  test captures use per-process directories rather than shared screenshot paths.

Automatic uninstall remains retired. No removal UI or automatic removal of
existing developer tools, gajae-code, lazycodex, or user settings is restored.
macOS release apps remain universal and use the existing Developer ID signing
and notarization workflow.

## [0.13.0] - 2026-09-05

This release ships the recommended setup in the macOS and Windows GUI ZIPs,
double-click launchers, and release-pinned source. Older v0.12.0 archives remain
unchanged; download v0.13.0 to use the new agent and uninstall policies.

### Added
- **Recommended profiles across macOS, Linux and Windows** ([PR #22](https://github.com/Heoooooon/lazy-starter-kit/pull/22)).
  `--profile recommended` / `-Profile recommended` selects prerequisites,
  core packages, runtimes, shell, Git, Claude Code and Codex. It excludes
  Docker and, on Windows, WSL. Existing `full`, `minimal` and `work` profiles
  remain available; the CLI default is still `full`.
- **Bilingual beginner setup and first-project guidance.** Root READMEs now
  provide release-pinned source and recommended installer commands,
  link the actual macOS and Windows GUI assets, and
  explain inspection, preview, apply, new-terminal version checks and sign-in.
  Stable `#recommended-setup` and `#first-project` anchors are provided in both
  READMEs. The profile and release/source policies are recorded in VERSIONING.md.

### Changed
- **Supported agents are Claude Code and Codex** ([PR #21](https://github.com/Heoooooon/lazy-starter-kit/pull/21)).
  Agent installation, doctor inventory and CI no longer require gajae-code
  (`gjc`) or lazycodex. Existing installations and their configuration are
  left alone. Hermes remains opt-in on macOS/Linux with `HERMES=1`.
- **GUIs start with recommended + preview** (PR #22). Completion guidance
  distinguishes a successful process exit from verified tool availability,
  asks users to open a new terminal and check selected tools, and explains
  starting an agent in a project. Doctor remains a full inventory, not a
  profile-aware check; omitted Docker/Colima can still produce missing results.
- **Selected macOS runtimes are no longer omitted when agents are excluded**
  (PR #22, commit `d947feb`). Step selection now returns success even when the
  final agents step is skipped, so the selected runtime Brewfile stays included.
  Profile regression coverage checks the selected steps and Brewfile scope
  across supported platforms.

### Removed
- **Automatic uninstall** ([PR #6](https://github.com/Heoooooon/lazy-starter-kit/pull/6),
  commit `344c025`). The macOS, Linux and Windows uninstall
  entrypoints now stop with an explanation and a nonzero exit without deleting tools
  or settings. The kit can't reliably infer ownership of existing software.
  This retirement isn't present in the v0.12.0 release archives.

## [0.12.0] - 2026-08-13

This released snapshot still uses the older agent roster and full default
profile, and includes automatic uninstall. It doesn't include the current-source
recommended setup or removal policy described above.

The following notes were previously left under Unreleased, but describe
behavior already shipped by v0.12.0.

### Security
- **Released GUIs and double-click packages execute an authenticated bootstrap.**
  macOS and Windows packages now include the reviewed installer, pin the exact
  release commit (not only a movable tag), verify the bundled payload before
  execution, and publish archive checksums. Release builds reject URL override
  hooks and overwrite inherited repository/ref settings with the official
  repository contract.
- **GUI bootstrap checkout drift now fails closed.** The macOS and Windows GUI
  entry points use an isolated checkout and verify its full commit before any
  installer code runs; stale or locally modified code is never a fallback.
- **The one-liner installs the newest release tag instead of `main`.** A fresh
  machine now gets a ref that CI verified end-to-end across six platforms,
  rather than whatever landed on `main` minutes earlier; a push no longer
  reaches new users before it is released. The chosen ref is printed at startup
  (`==> Using v0.9.0`). `STARTER_KIT_BRANCH` still pins an explicit ref and now
  also accepts `main` to opt back into the development branch.
- **The Hermes installer is downloaded and checked before it runs.** It was the
  only external installer still piped straight into `bash`; it now uses the same
  non-empty + shebang guard as Claude Code, oh-my-zsh and the Docker installer.

### Changed
- **The native GUI exposes its real version and update path.** macOS and Windows
  show the packaged version with a link to GitHub Releases. Existing GUI users
  update by downloading the new release archive; there is no in-app updater.
- **Preview and install actions stay synchronized.** Changing the preview
  checkbox immediately updates the primary action on both platforms.
- **Active installs can be cancelled safely.** macOS owns a dedicated process
  group with bounded output draining; both platforms terminate the full
  installer tree and clean temporary artifacts before quitting.
- **macOS GUI releases are universal binaries** for Apple Silicon and Intel.
- **Antigravity CLI is no longer installed by `install.sh`.** It has its own
  Google account flow and isn't a kit-managed agent. In this released snapshot,
  the agents step installs Claude Code, gajae-code, codex and lazycodex,
  plus opt-in Hermes Agent on macOS/Linux. See v0.13.0 for the current roster.

### Removed
- **`ANTIGRAVITY=1` no longer does anything.** The env var is gone from all
  three platforms and from the [VERSIONING.md](./VERSIONING.md) contract table.
  This released snapshot still includes the old uninstall behavior for manually
  installed `agy`; current source has retired automatic uninstall entirely.

### Fixed
- **A failed bootstrap refresh no longer installs from a stale checkout in
  silence.** `git pull --ff-only … || true` swallowed every error; the bootstrap
  now aborts unless the target ref, pinned commit, clean tree, and checkout all
  verify.
- **Minimal-profile details no longer claim Docker packages are included.**
  GUI summary copy is derived from the selected component steps.
- **`--update` works on tag checkouts.** Bootstrap clones are detached at a
  release tag, where `git pull --ff-only` cannot work. `--update` now moves
  detached checkouts to the newest tag and still fast-forwards branch checkouts
  (manual clones), leaving developers on their branch.
- **`--help` listed the wrong agents.** The header block printed by `--help`
  still claimed `gajae-code + lazycodex` (macOS) and included Hermes as a
  default (Linux); both now name the four agents that actually install.
- **`VERSIONING.md` documented an env var that no longer existed.** The
  contract table still listed `HERMES=0` (skip the Hermes agent) after v0.9.0
  inverted it to `HERMES=1` (opt in). Corrected to the shipped behavior.

## [0.11.0] - 2026-08-07

### Added
- **The native macOS installer now supports component-level setup.** Users can
  start from the full, minimal, or work preset and independently include
  language runtimes, Docker, and AI agents while keeping required core tools.
- **First-time prerequisites have a credential-safe Terminal handoff.** The
  GUI preserves the selected components in an executable, self-cleaning command
  while macOS or Terminal owns every administrator approval.

### Changed
- **The installer is reusable instead of one-shot.** Preview, completion, and
  recoverable failure states restore the controls so another configuration can
  be applied from the same app.
- **Homebrew packages follow the GUI selection.** Core, runtime, and Docker
  formulas are split into explicit Brewfiles instead of every profile applying
  the full package set.

### Fixed
- **Standard users stop before the installer payload runs** and see a
  plain-language explanation of the required macOS administrator account.
- **Successful installs retain the final process output** and present the
  required new-terminal action without crashing during log scrolling.
- **Repeated Finder launches reuse one macOS app instance,** and the release
  binary explicitly targets macOS 14.

## [0.9.0] - 2026-07-29

### Added
- **zoxide now installs by default on all three platforms** (macOS via Homebrew,
  Linux via the official installer into `~/.local/bin`, Windows via winget). The
  guarded shell-init hooks already shipped, so `z <partial>` jumps activate as
  soon as the binary lands.

### Changed
- **Hermes Agent is opt-in.** The heavy external installer (self-managed
  Python/Node/Chromium) no longer runs by default — enable with
  `HERMES=1 ./install.sh`, same pattern as the Antigravity CLI. The `work`
  profiles stop setting the now-redundant `HERMES=0`.

### Fixed
- **AI shell guard also blocks `find -delete` and brace-expanded `rm` flags**
  (e.g. `rm -r{f,}`), closing bypasses around the recursive-`rm` hook. Covered
  by new regression cases in `tests/ai-shell-guard.sh`.

### Removed
- **mole** and **wget** from the macOS default set. Mole is a Mac maintenance
  app, now opt-in via `Brewfile.optional`; wget duplicates the curl macOS ships.

## [0.8.1] - 2026-07-15

### Fixed
- **Recursive deletion now fails closed on every platform.** macOS/Linux route
  all recursive removal through one Bash 3.2-compatible strict-descendant guard;
  Windows uses a literal-path guard that rejects roots and reparse points.
  Every Bash batch and each Windows target is validated before deletion,
  including dry-run and `--yes`.
- **Codex and Claude Code now block recursive `rm` before execution.** The agents
  step idempotently merges `PreToolUse` hooks into existing user settings, keeps
  one-time backups, covers direct and nested-shell forms, and installs
  `lazy-safe-rm` for cleanup confined to the current Git workspace. Hooks remain
  defense in depth; the sandbox is still the final containment boundary.
- **Existing macOS setups no longer stop before shell activation** when
  Homebrew sees a manually installed Orca app or another Brewfile entry fails.
  Existing formulae are not proactively upgraded (though Homebrew may still
  upgrade required dependencies), independent shell setup still runs, and a
  partial package failure is reported with exit code 1 at the end. Fresh installs
  trust only the fully qualified `stablyai/orca/orca` cask, not the entire tap.
- **Existing custom oh-my-zsh plugin directories no longer hide the kit's
  autosuggestions and syntax-highlighting plugins** on macOS or Linux; the shell
  block falls back to the deterministic directory where the installer cloned
  them.
- **Existing `ZDOTDIR` layouts now receive active Zsh configuration** on macOS
  and Linux, including standard non-interactive values assigned in `.zshenv`.
  Install, doctor, guidance, and uninstall consistently target the active
  `.zshrc` and macOS `.zprofile`, while stale kit blocks from the old HOME path
  are removed. Empty or relative values are rejected because they cannot provide
  a stable per-user startup path.

## [0.8.0] - 2026-07-12

### Changed
- **macOS: the default terminal cask is now [Orca](https://github.com/stablyai/orca)
  (`stablyai/orca` tap), replacing cmux** — Orca is the MIT-licensed Agent
  Development Environment (parallel agents in isolated git worktrees,
  Ghostty-class terminal, restart-surviving scrollback, `orca` CLI on PATH,
  sha256-pinned cask with a `zap` stanza). cmux remains detected by the
  `shell` step, so existing installs keep their font seeding; swap back any
  time by editing the Brewfile (`cask "cmux"` / `cask "ghostty"`).

### Added
- **Antigravity CLI (`agy`, Google) as a strictly opt-in agent** — Gemini
  CLI's closed-source successor (small free tier), so it is never installed
  by default: pass `ANTIGRAVITY=1` to the installer (`$env:ANTIGRAVITY='1'`
  on Windows). Uses the same download-then-verify pattern as Claude Code;
  the uninstallers remove the binary. Not part of `--doctor` or CI (opt-in
  tools must not fail the health contract).
- **Modern-CLI pack in `Brewfile.optional`** (opt-in): eza, zoxide, atuin,
  git-delta, lazygit. The zsh block (macOS + Linux) gains guarded hooks —
  eza `ls`/`ll`/`lt` aliases, `zoxide init`, and `atuin init` placed after
  fzf so atuin owns Ctrl-R — all inert unless the tools are installed.

## [0.7.0] - 2026-07-05

### Changed
- **Windows: one `wsl` run now advances through every stage that doesn't need a
  reboot** (was: one stage per run). The step loops detect→act, so once WSL is
  usable a single interactive run registers Ubuntu, initializes it as root, and
  offers the Linux kit — no more re-running between registration and init. A
  required reboot still stops the pipeline (it never reboots for you); re-run
  after rebooting to resume. Validated end-to-end on the real test machine,
  including recovery after an interrupted in-distro install.

### Fixed
- **Windows: mise's "chpwd requires PowerShell 7" warning on every new 5.1
  shell** — the kit's profile block now sets `MISE_PWSH_CHPWD_WARNING=0` on
  PowerShell < 7; the auto-version-switch-on-cd hook is a nice-to-have there,
  and the warning read as an error to beginners.

## [0.6.0] - 2026-07-05

### Changed
- **Windows: WSL step is out of beta** — the full pipeline (engine install →
  reboot → Ubuntu registration → root init → the Linux kit inside →
  idempotent re-run) was validated end-to-end on a real, factory-fresh
  Windows 11 25H2 machine (ko-KR, OneDrive-redirected Documents), including
  `--doctor` exit-0 inside Ubuntu.

### Fixed
- **Windows: `-Doctor` misreported mise runtimes as missing** — piping
  `Invoke-NativeSilently` output into `Select-Object -First 1` stopped the
  pipeline early, killing the still-running native process and leaving
  `$LASTEXITCODE` at `-1`; slow-starting `mise which` lost that race every
  time, so node/go/python showed as missing on healthy installs. The helper
  now buffers its output so the process always completes. Found on real
  hardware (fresh Windows 11, ko-KR).
- **Windows: the `irm | iex` one-liner died on fresh machines** — after
  bootstrapping (git install + clone), the hand-off executed the cloned
  `install.ps1` as a *file*, which the factory-default execution policy
  (`Restricted`) blocks with `PSSecurityException` — the iex'd *string* was
  exempt, the file was not. The iex path now hands off in a child process
  with a process-scoped `-ExecutionPolicy Bypass` (GPO still wins).
  Found reproducing a user report on a brand-new Windows 11 PC.

### Added
- **Stability contract** — [VERSIONING.md](./VERSIONING.md) defines the
  semver-covered public interface (flags, step/group ids, profiles,
  managed-block markers, env vars, exit codes) and the Tier 1/2 support
  matrix; READMEs gained the matrix, CONTRIBUTING gained multi-OS ground
  rules + the exact pre-PR check commands.
- **CI: `--doctor` exit-code contract** — after every e2e install (Ubuntu,
  the distro matrix, macOS), CI now runs `--doctor` and requires exit 0.

## [0.5.0] - 2026-07-04

### Added
- **`--profile` / `-Profile` presets** — `minimal` (toolchain only: CLI +
  runtimes + shell + git), `work` (corporate PCs: everything except Docker —
  and WSL on Windows — with the heavy Hermes agent off), `full` (default).
  Combines with `--skip` (union) and refuses `--only` (contradictory).
- **CI: upgrade-path test** — installs from the newest release tag, then
  re-runs the current kit on top and verifies tools + zero duplicated
  managed blocks, so upgrades are proven, not assumed.
- **CI: silent-failure alert** — the weekly drift-detection cron now opens
  (or bumps) a `ci-drift` issue when it fails instead of failing silently.

### Fixed
- **Linux uninstall leftovers**: removing gh now also drops GitHub's apt
  repo + keyring; removing Docker drops Docker's package repo (apt/dnf/
  zypper); the shell group points out how to `chsh` back if zsh was made
  the login shell.

- **Windows: WSL2 automation (`wsl` step, beta — not yet exercised on real hardware)** — detects the current WSL state and
  advances one stage per run (never reboots for you): enables WSL2 + Ubuntu
  behind a Docker-Desktop-style default-No gate (admin required; big
  reboot-and-re-run guidance when Windows needs it), initializes Ubuntu
  non-interactively as root, then offers to run the **Linux kit inside** — so
  claude/codex/mise/starship and Hermes (no native Windows build) all land in
  Ubuntu. `-Only wsl` to run it explicitly; uninstall offers `wsl --unregister
  Ubuntu` behind a default-No data-loss prompt (never under `-Yes`).

## [0.4.0] - 2026-07-03

### Added
- **`--doctor` / `-Doctor`** — read-only health report on all three kits:
  every kit tool as ok / installed-but-off-PATH (with the "open a new
  terminal" hint) / missing (with the exact `--only <step>` fix), plus
  managed-block and starship config checks. Exit 1 only on real misses.
- **`--update` / `-Update`** — pulls the latest kit (`git pull --ff-only`)
  and re-runs the updated installer with your remaining flags.
- **CI: idempotency is now a test** — the Ubuntu and macOS e2e jobs run the
  full install a second time and assert zero duplicated managed blocks.

## [0.3.1] - 2026-07-03

### Added
- After a successful **interactive** install, the kit asks (default **No**)
  whether to star the repo on GitHub via the just-authenticated `gh` session.
  Never shown — and nothing is ever starred — under `--yes`/`-Yes`,
  non-interactive runs, or CI, and it skips users who already starred.

## [0.3.0] - 2026-07-03

### Added
- **Claude Code (`claude`) installs by default on all three kits** via the
  official native installer (`claude.ai/install.sh` / `install.ps1`) into
  `~/.local/bin`, with the kit's temp-file download verification. The agent
  keeps itself updated. Uninstall removes the binary and (confirm-gated,
  with a `.claude.json` backup) the `~/.claude` settings/history. CI verifies
  install and removal on all six environments.

### Fixed
- CI: mise's GitHub API version lookups are authenticated with the job token
  (anonymous requests share the runner IP's 60/hr limit and flaked).

## [0.2.0] - 2026-07-02

### Added
- **Linux kit** (`linux/`): the same 7-step, idempotent, dry-run-first installer
  for Linux. Auto-detects the package manager (apt · dnf/yum · pacman · zypper)
  for base/CLI tools and installs the developer toolchain (mise, starship,
  uv, bun, rustup) from official user-space installers — no Homebrew, no root for
  the per-user tools. Steps: `prereqs packages runtimes shell docker git agents`.
  Includes `uninstall.sh` and a dedicated README.
- **Windows kit** (`windows/`): a PowerShell installer (`install.ps1`, 5.1+/7+)
  using **winget** for packages plus **mise**/**rustup** for runtimes. Wires up a
  managed PowerShell profile block (starship, PSReadLine, PSFzf, bun/cargo PATH),
  Docker Desktop (opt-in), git identity, and the AI agents (gajae-code, codex,
  lazycodex; Hermes via WSL2). Includes `uninstall.ps1` and a README.
- **CI**: added `lint-linux` (shellcheck + `bash -n`) and `lint-windows`
  (PowerShell parse + PSScriptAnalyzer) jobs.
- **Docs**: root README now links all three platform kits (macOS at root,
  `linux/`, `windows/`).
- **Real end-to-end CI on all three OSes**: `windows-latest` (Server 2025) and
  `ubuntu-latest` install→verify→uninstall jobs, alongside the existing macOS one.
  Agents (gajae-code + codex) are covered on Linux and Windows.
- **Verified end-to-end on Ubuntu, Fedora, openSUSE and Arch** (glibc). Alpine/
  musl is explicitly **unsupported** (upstream node/ast-grep/bun have no musl builds).
- **CI distro matrix**: Fedora, Arch and openSUSE Tumbleweed now run the full
  install→verify→uninstall e2e in containers on every change (previously
  Ubuntu-only in CI).
- **Release automation**: pushing a `v*` tag creates a GitHub Release with
  auto-generated notes.
- **Repo hygiene**: `SECURITY.md` (reporting + supply-chain scope), GitHub issue
  forms (bug/feature), PR template, and Dependabot for GitHub Actions.

### Security
- GitHub Actions are pinned to full commit SHAs (checkout bumped to v7 / Node 24).
- The oh-my-zsh bootstrap installer is pinned to a reviewed commit instead of
  `master`; the get.docker.com script is downloaded to a temp file and sanity-
  checked instead of being piped straight into a root shell.
- README now states the supply-chain tradeoff plainly (upstream installers over
  HTTPS, npm/bun packages at latest) and links SECURITY.md.

### Changed
- **Windows**: winget installs prefer per-user (`--scope user`) and fall back to
  the default scope, so standard (non-admin) accounts install more; a summary
  lists any packages that still need admin. `-Only`/`-Skip` now accept comma
  lists (`-Only packages,shell`). PSReadLine is upgraded to 2.2+ for inline
  autosuggestions, plus CompletionPredictor + Tab menu + history search.
- **Linux**: Python uses mise's **precompiled** builds (`MISE_PYTHON_COMPILE=0`);
  `fd`/`bat` get real command symlinks on Debian/Ubuntu; oh-my-zsh plugin clones
  retry and are non-fatal; pacman refresh uses `-Syu` (avoids partial-upgrade
  breakage on Arch).

### Fixed
- **Rename** `macos-starter-kit` → `lazy-starter-kit` across code, URLs, managed-
  block tags, and clone dir; installs/uninstalls migrate legacy `macos-starter-kit:*`
  blocks so re-runs stay duplicate-free.
- `set -e` bug: `load_local_bins` aborted the Linux install when the mise shims
  dir did not exist yet.
- **Config safety (all OSes)**: managed-block editing now refuses to touch a file
  with an unmatched `>>>`/`<<<` marker (previously everything below a lone marker
  could be deleted) and makes a one-time `<file>.lazy-starter-kit.bak` backup
  before the first edit of an existing file.
- **Windows / PowerShell 5.1**: native commands with `2>$null` no longer kill the
  installer under `$ErrorActionPreference='Stop'` (e.g. `gh auth status` when not
  logged in); profile edits preserve the file's original encoding/BOM (Korean
  comments survive); `irm … | iex` no longer closes the terminal on exit; the
  profile block is written to (and removed from) **both** the 5.1 and PS 7
  profiles; session PATH updates merge instead of replacing.
- **Linux**: a box without usable sudo now skips system packages with one clear
  warning and still installs the user-space tools (previously the whole run
  aborted); `pacman -Syu` is confirm-gated instead of upgrading the system
  unprompted; the gh apt-repo setup and `$USER` expansion can no longer abort
  the install; `pm_install` lazily refreshes the package index so
  `--only packages` works on a fresh machine.
- **Non-interactive honesty**: `--yes`/`-Yes` no longer launches the interactive
  `gh auth login` / lazycodex wizards, and no longer auto-installs Docker Desktop
  on Windows (licensing); dry-run output now previews steps it previously skipped
  silently and no longer claims "backed up" without copying.
- **Uninstall**: codex is detected/removed with plain `npm -g` (previously missed
  unless mise managed node); Windows winget uninstalls no longer report "removed"
  when they failed.
- **CLI polish**: unknown `--only`/`--skip` (`-Only`/`-Skip`) step ids now fail
  loudly instead of silently doing nothing; `--help` no longer leaks code lines;
  `-V/--version` documented; the macOS Xcode CLT wait is bounded (~30 min) instead
  of spinning forever; `cat`→`bat` now actually works on Windows (alias precedence).

## [0.1.0] - 2026-06-27

First public release. One command turns a fresh MacBook into a complete dev
environment, verified end-to-end (install → uninstall) on a clean macOS VM
and on every push via GitHub Actions.

### Added
- **Installer** (`install.sh`): 7 idempotent, dependency-ordered steps —
  `prereqs → brew → runtimes → shell → docker → git → agents`. Bootstraps via
  `curl … | bash` (self-clones, then re-execs). Flags: `--dry-run`, `--yes`,
  `--only`, `--skip`, `--no-agents`, `--list`, `--version`, `--help`.
- **prereqs**: Xcode Command Line Tools + Homebrew.
- **brew** (`Brewfile`): git, gh, jq, ripgrep, fd, fzf, bat, tree, wget,
  ast-grep, **mole**, starship, mise, uv, rustup, bun, colima, docker (+compose
  /buildx), JetBrainsMono Nerd Font, and the **cmux** terminal.
- **runtimes**: node (LTS), python, go via **mise**; rust + rust-analyzer via
  **rustup**. Warns when a non-mise runtime is already installed (shadowing).
- **shell**: oh-my-zsh + plugins `(git npm node macos)` + zsh-autosuggestions +
  zsh-syntax-highlighting, starship prompt, managed `~/.zshrc` block.
- **docker**: Colima + docker CLI plugin wiring (Docker Desktop not required).
- **git**: identity (GitHub noreply email), HTTPS credential helper, sane
  defaults — only fills empty values, never clobbers.
- **agents**: gajae-code (`gjc`), codex, lazycodex (OmO), and Hermes Agent
  (`hermes`, skippable with `HERMES=0`).
- **Uninstaller** (`uninstall.sh`): reverse-order teardown, confirm-gated,
  `--with-gajae` / `--keep-codex-home`. Never auto-removes Homebrew, Xcode CLT,
  or your git identity.
- **Docs**: English + Korean READMEs, GitHub Pages install-flow page,
  Permissions and "running on a Mac that already has tools" sections.
- **CI**: GitHub Actions — shellcheck/syntax, macOS dry-run, and a real
  install→uninstall integration job; weekly schedule to catch upstream drift.
- **Versioning**: `VERSION` file, `--version` flag, this changelog.

### Fixed
- `brew bundle`: dropped the removed `--no-lock` flag (use `brew bundle install`).
- agents: `mise reshim` after the global codex install so its shim is on PATH.
- uninstall: `brew autoremove` to sweep orphaned transitive deps (e.g. node@24).
- dry-run: `brew`/`runtimes` steps degrade gracefully on a bare machine instead
  of aborting when prerequisite tools aren't installed yet.

[Unreleased]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.15.4...HEAD
[0.15.4]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.15.3...v0.15.4
[0.15.3]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.15.2...v0.15.3
[0.15.2]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.15.1...v0.15.2
[0.15.1]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.15.0...v0.15.1
[0.15.0]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.14.1...v0.15.0
[0.14.1]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.14.0...v0.14.1
[0.14.0]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.10.7...v0.11.0
[0.9.0]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.8.1...v0.9.0
[0.8.1]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/Heoooooon/lazy-starter-kit/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/Heoooooon/lazy-starter-kit/releases/tag/v0.1.0
