---
layout: page
title: Prybar
home: true
description: Prybar is a curated arsenal of Unix-like executables that can be abused to bypass local security restrictions in misconfigured systems.
---

<section class="hero" markdown="1">

# Pry open misconfigured Unix systems
{:.hero-title}

**Prybar** is a curated arsenal of Unix-like executables that can be abused to **bypass local security restrictions in misconfigured systems** — the legitimate features of everyday binaries that, under a loose `sudo` rule, a stray SUID bit, or an over-granted Linux capability, hand you a shell, read or write protected files, or escalate privileges.
{:.hero-lead}

Search **{{ site.gtfobins | size }}** executables below, or filter by function and context.
{:.hero-sub}

<div class="hero-actions" markdown="1">
[Browse the arsenal](#search-toolbox){:.btn .btn-primary}
[How it works]({{ '/scope/' | relative_url }}){:.btn .btn-ghost}
</div>

</section>

<aside class="notice" markdown="1">
**This is not a list of exploits.** The programs here are not vulnerable in themselves. Prybar is a *living-off-the-land* reference — just as useful for **hardening and defense** (knowing what to keep out of `sudoers` or off a SUID bit) as for authorized penetration testing and CTFs.
</aside>

<nav class="quicklinks" aria-label="Project resources" markdown="1">
[GitHub]({{ site.repo }})
·
[Get involved]({{ '/contributing/' | relative_url }})
·
[Scope]({{ '/scope/' | relative_url }})
·
[JSON API]({{ '/api.json' | relative_url }})
·
[MITRE ATT&CK® Navigator](https://mitre-attack.github.io/attack-navigator/#layerURL={{ '/mitre.json' | absolute_url }})
</nav>

<div>{%- include gtfobins_table.html -%}</div>

<p class="credit small" markdown="1">
Prybar is an extended fork of [{{ site.upstream_name }}]({{ site.upstream_repo }}), created by [Emilio Pinna](https://x.com/norbemi), [Andrea Cardaci](https://x.com/cyrus_and) and [many contributors]({{ site.upstream_repo }}/graphs/contributors), released under the GNU GPL v3. Looking for Windows binaries? See [LOLBAS](https://lolbas-project.github.io/).
</p>
