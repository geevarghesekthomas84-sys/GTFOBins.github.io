# GTFOBins — extended fork

[![CI status](https://github.com/geevarghesekthomas84-sys/GTFOBins.github.io/actions/workflows/ci.yml/badge.svg)](https://github.com/geevarghesekthomas84-sys/GTFOBins.github.io/actions)
[![Pages](https://github.com/geevarghesekthomas84-sys/GTFOBins.github.io/actions/workflows/pages.yml/badge.svg)](https://github.com/geevarghesekthomas84-sys/GTFOBins.github.io/actions)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Entries](https://img.shields.io/badge/entries-481-bf0707)](_gtfobins/)

> A fork of [**GTFOBins**](https://github.com/GTFOBins/GTFOBins.github.io) with a handful of
> additional, verified technique entries and a bold visual redesign of the site.
> All original content and credit belong to the upstream project and its
> [contributors](https://github.com/GTFOBins/GTFOBins.github.io/graphs/contributors).

GTFOBins is a curated list of Unix-like executables that can be used to **bypass local
security restrictions in misconfigured systems** — the legitimate functions of common
binaries that, under a loose `sudo` rule, a SUID bit, or an over-granted Linux capability,
let you read or write privileged files, escalate privileges, break out of a restricted
shell, or move data around.

It is **not** a list of exploits. The programs here are not vulnerable; GTFOBins documents
how to *live off the land* when only certain executables are available — which makes it just
as useful for **hardening and defense** (knowing which binaries to keep off a `sudoers` file
or away from a SUID bit) as it is for authorized penetration testing and CTFs.

![GTFOBins home page](assets/screenshots/hero-dark.png)

## What this fork adds

Everything here was **tested against the live binary** in a Linux environment and passes the
project's own schema linter (`make vet`).

### New entries

| Binary | Function | Technique |
|--------|----------|-----------|
| [`setpriv`](_gtfobins/setpriv) | shell | `setpriv --reuid=0 --regid=0 --init-groups /bin/sh` — root shell under `sudo` or `CAP_SETUID`/`CAP_SETGID` |
| [`prlimit`](_gtfobins/prlimit) | shell | `prlimit /bin/sh` — util-linux wrapper that execs a program with inherited privileges |
| [`setsid`](_gtfobins/setsid) | shell | `setsid /bin/sh` — runs the program in a new session (no controlling TTY) |

### New functions on existing entries

- [`perl`](_gtfobins/perl) — added the missing **file-write** primitive (`perl` opens and
  writes the file itself, so it runs with the process's privileges), matching what `ruby`,
  `php`, `lua` and `node` already document.
- [`sed`](_gtfobins/sed) — added an alternative **file-read** invocation (`sed -n p`).

### Clearer documentation

- Added explanatory comments to common read/write entries (`base64`, `base32`, `cut`,
  `head`, `tail`, `sort`, `env`, `nice`, `zip`, `bzip2`, `xz`, `dd`, `tee`) so each entry
  explains *why* the privileged read/write/exec succeeds.

### Redesigned site

A terminal-inspired, high-contrast theme with a gradient accent, elevated card rows, a
spotlight search box, and shared dark/light palettes — with keyboard focus rings,
`prefers-reduced-motion` support, touch affordances and a responsive mobile layout.

![An entry page](assets/screenshots/entry-setpriv.png)

## Running it locally

The site is a [Jekyll](https://jekyllrb.com/) project.

```sh
bundle install
bundle exec jekyll serve      # http://localhost:4000
```

To validate entry files against the schema (same check CI runs):

```sh
make vet       # lint only
make format    # auto-format staged entry files
```

## Contributing

Entries live in [`_gtfobins/`](_gtfobins/), one YAML file per executable. See
[`CONTRIBUTING.md`](CONTRIBUTING.md) for the file format, the list of valid functions and
contexts, and the placeholder conventions. Please keep every new technique **real and
tested** — fabricated or unverified entries are worse than none.

## Credits & license

This is a derivative work of [GTFOBins](https://gtfobins.org), a joint effort by
[Emilio Pinna](https://twitter.com/norbemi), [Andrea Cardaci](https://cardaci.xyz) and
many other contributors. Released under the **GNU GPL v3** — see [`LICENSE`](LICENSE).

For Windows binaries, see the sister project [LOLBAS](https://lolbas-project.github.io/).
