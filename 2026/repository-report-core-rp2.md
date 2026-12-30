---
title: NGI0 Core repository report (July 1, 2024 – December 31, 2026)
author:
  - Ivan Minčík
geometry: a4paper, margin=1.5in
linestretch: 1.05
numbersections: true
colorlinks: true
...

# Work carried out and overview of progress

The main role of the NixOS Foundation within the NGI Zero consortium is to make
software available as Nix packages, so that the projects developed under NGI0
are easier to obtain and run.

During this reporting period, the Nix@NGI team developed and launched
[NGI Forge](https://ngi.nixos.org/), a new platform for packaging and
distributing software.

NGI Forge transforms source code into reliable, secure and auditable
application deployments. Built on Nix, it ensures fully traceable and verifiable
dependencies, reproducible builds, and consistent application behavior across
different environments.

Packaging work was performed in the
[NGIpkgs](https://github.com/ngi-nix/ngipkgs/),
[NGI Forge](https://github.com/ngi-nix/forge/)
and [Nixpkgs](https://github.com/NixOS/nixpkgs) repositories.

## Projects supported during reporting period 2

### NGIpkgs repository

The Nix@NGI team packaged the following NGI0 Core projects in the NGIpkgs
repository:

- [0WM](https://ngi-nix.github.io/ngipkgs/project/0WM)
- [Arcan](https://ngi-nix.github.io/ngipkgs/project/Arcan)
- [CryptoLyzer](https://ngi-nix.github.io/ngipkgs/project/CryptoLyzer)
- [Draupnir](https://ngi-nix.github.io/ngipkgs/project/Draupnir)
- [Galene](https://ngi-nix.github.io/ngipkgs/project/Galene)
- [Irdest](https://ngi-nix.github.io/ngipkgs/project/Irdest)
- [Librecast](https://ngi-nix.github.io/ngipkgs/project/Librecast)
- [MarginaliaSearch](https://ngi-nix.github.io/ngipkgs/project/MarginaliaSearch)
- [MirageOS](https://ngi-nix.github.io/ngipkgs/project/MirageOS)
- [Mobilizon](https://ngi-nix.github.io/ngipkgs/project/Mobilizon)
- [Mox](https://ngi-nix.github.io/ngipkgs/project/Mox)
- [NodeBB](https://ngi-nix.github.io/ngipkgs/project/NodeBB)
- [Openfire](https://ngi-nix.github.io/ngipkgs/project/Openfire)
- [Py3DTiles](https://ngi-nix.github.io/ngipkgs/project/Py3DTiles)
- [Reaction](https://ngi-nix.github.io/ngipkgs/project/Reaction)
- [SCION](https://ngi-nix.github.io/ngipkgs/project/SCION)
- [Tau](https://ngi-nix.github.io/ngipkgs/project/Tau)
- [Teamtype](https://ngi-nix.github.io/ngipkgs/project/Teamtype)
- [Wax](https://ngi-nix.github.io/ngipkgs/project/Wax)
- [hockeypuck](https://ngi-nix.github.io/ngipkgs/project/hockeypuck)
- [holo](https://ngi-nix.github.io/ngipkgs/project/holo)
- [lemmy](https://ngi-nix.github.io/ngipkgs/project/lemmy)
- [owasp](https://ngi-nix.github.io/ngipkgs/project/owasp)
- [owi](https://ngi-nix.github.io/ngipkgs/project/owi)
- [stalwart](https://ngi-nix.github.io/ngipkgs/project/stalwart)
- [verso](https://ngi-nix.github.io/ngipkgs/project/verso)

All packaged projects are available via the NGIpkgs web UI at
[https://ngi-nix.github.io/ngipkgs/](https://ngi-nix.github.io/ngipkgs/).

### NGI Forge repository

The Nix@NGI team packaged the following NGI0 Core projects in the NGI Forge
repository:

- [Alive2](https://ngi.nixos.org/app/alive2)
- [Arcan](https://ngi.nixos.org/app/arcan)
- [BIDS](https://ngi.nixos.org/app/bids)
- [Badkeys](https://ngi.nixos.org/app/badkeys)
- [Cartes](https://ngi.nixos.org/app/cartes)
- [CryptoLyzer](https://ngi.nixos.org/app/cryptolyzer)
- [DataLab](https://ngi.nixos.org/app/datalab)
- [Diesel](https://ngi.nixos.org/app/diesel)
- [Goupile](https://ngi.nixos.org/app/goupile)
- [Himalaya](https://ngi.nixos.org/app/himalaya)
- [IronCalc](https://ngi.nixos.org/app/ironcalc)
- [KiCAD](https://ngi.nixos.org/app/kicad)
- [LabPlot](https://ngi.nixos.org/app/labplot)
- [Licomp Toolkit](https://ngi.nixos.org/app/licomp-toolkit)
- [Lychee](https://ngi.nixos.org/app/lychee)
- [MWOffliner](https://ngi.nixos.org/app/mwoffliner)
- [Mox](https://ngi.nixos.org/app/mox)
- [MultiSoni](https://ngi.nixos.org/app/multisoni)
- [NovyWave](https://ngi.nixos.org/app/novywave)
- [Open Web Calendar](https://ngi.nixos.org/app/open-web-calendar)
- [Pijul](https://ngi.nixos.org/app/pijul)
- [Protomaps](https://ngi.nixos.org/app/protomaps)
- [Py3DTiles](https://ngi.nixos.org/app/py3dtiles)
- [SCION](https://ngi.nixos.org/app/scion)
- [SDCC](https://ngi.nixos.org/app/sdcc)
- [Servo](https://ngi.nixos.org/app/servo)
- [Snix](https://ngi.nixos.org/app/snix)
- [SocksTrace](https://ngi.nixos.org/app/sockstrace)
- [Spade](https://ngi.nixos.org/app/spade)
- [Stalwart](https://ngi.nixos.org/app/stalwart)
- [Stencila](https://ngi.nixos.org/app/stencila)
- [Surfer Waveform Viewer](https://ngi.nixos.org/app/surfer)
- [Tau](https://ngi.nixos.org/app/tau)
- [Teamtype](https://ngi.nixos.org/app/teamtype)
- [Typst](https://ngi.nixos.org/app/typst)
- [Wayland Protocols](https://ngi.nixos.org/app/wayland-protocols)
- [WeasyPrint](https://ngi.nixos.org/app/weasyprint)
- [WobbleWeb](https://ngi.nixos.org/app/wobbleweb)
- [bluetuith](https://ngi.nixos.org/app/bluetuith)
- [cdxgen](https://ngi.nixos.org/app/cdxgen)
- [dep-scan](https://ngi.nixos.org/app/dep-scan)
- [lib1305](https://ngi.nixos.org/app/lib1305)
- [lib25519](https://ngi.nixos.org/app/lib25519)
- [libvips](https://ngi.nixos.org/app/libvips)
- [owi](https://ngi.nixos.org/app/owi)
- [sudo-rs](https://ngi.nixos.org/app/sudo-rs)
- [vm-builder](https://ngi.nixos.org/app/vm-builder)

All packaged projects are available via the NGI Forge application catalog at
[https://ngi.nixos.org/](https://ngi.nixos.org/).

### Nixpkgs repository

As of December 2026, the Nix@NGI team maintains a total of 272 packages in
Nixpkgs across all NGI0 grants.

## Events

The Nix@NGI team organized the Summer of Nix 2025 program and participated as
a partner in the [Outreachy](https://www.outreachy.org/) program in 2025.

Team members gave multiple presentations at NixCon 2025, FOSDEM 2026 and
NixCon 2026.

NixCon 2025 presentations:

- "How NixOS is built: From Pull Request to your `/nix/store`" by Dionysis Grigoropoulos
- "Life without Kubernetes: Hosting Mirrors with NixOS" by Sizhe Zhao

FOSDEM 2026 presentations:

- "Nix Forge - become a Nix smith over the weekend" by Ivan Minčík

NixCon 2026 presentations:

- "NGI Forge - Software Distribution Platform for NGI projects" by Ivan Minčík

## Overview of communication efforts

NGI Team is using following communication channels:

- Team page: https://nixos.org/community/teams/ngi/
- Project management board: https://github.com/orgs/ngi-nix/projects/8
- Discourse: https://discourse.nixos.org/c/dev/ngi-zero/45
