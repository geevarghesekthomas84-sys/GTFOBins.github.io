# Changelog

All notable changes made in this fork (relative to upstream
[GTFOBins](https://github.com/GTFOBins/GTFOBins.github.io)) are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- **New entries** (util-linux command/exec wrappers, each verified against
  util-linux 2.39.3):
  - `setpriv` — `setpriv --reuid=0 --regid=0 --init-groups /bin/sh` yields a root shell
    under `sudo` or with `CAP_SETUID`/`CAP_SETGID`.
  - `prlimit` — `prlimit /bin/sh` execs a program with inherited privileges.
  - `setsid` — `setsid /bin/sh` runs a program in a new session (no controlling TTY).
- **New functions on existing entries:**
  - `perl` — added the missing `file-write` primitive (parity with `ruby`/`php`/`lua`/`node`).
  - `sed` — added a `sed -n p` `file-read` variant.
- **Documentation:** explanatory comments added to `base64`, `base32`, `cut`, `head`,
  `tail`, `sort`, `env`, `nice`, `zip`, `bzip2`, `xz`, `dd` and `tee`.
- **Project files:** fork `README`, this `CHANGELOG`, and a `CONTRIBUTING` fork note.

### Changed

- **Site redesign** (`assets/style.scss`): terminal-inspired high-contrast theme with a
  gradient accent, elevated card rows, a spotlight search box and shared dark/light
  palettes. Pure CSS/markup; all existing templates and JavaScript behaviour preserved.
- **Accessibility & responsiveness:** visible keyboard focus rings, keyboard-navigable
  context tabs, a focusable Enter/Space theme toggle, `prefers-reduced-motion` support,
  touch affordances, and a tuned mobile layout.

### Fixed

- `tee` — corrected a typo ("exising" → "existing") and clarified the comment.

### Notes

- All entry additions pass the project schema linter (`make vet`).
- No fabricated entries: a request to bulk-add large numbers of techniques was declined in
  favour of a smaller set of correct, tested ones.
