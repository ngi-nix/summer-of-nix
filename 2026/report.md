---
title: Summer of Nix 2026
subtitle: Program report
author:
  - Ivan Minčík
  - Daniel Ramírez
date:
geometry: a4paper, margin=1.5in
linestretch: 1.05
numbersections: true
colorlinks: true
...

Summer of Nix is a coordinated effort to support free and open source
software (FOSS) projects that are funded by the European Commission's
[Next Generation Internet (NGI)](https://www.ngi.eu/about/) initiative through
the [NGI0](https://nlnet.nl/NGI0/) consortium coordinated by the
[NLnet Foundation](https://nlnet.nl/foundation/).

The program's main objective is to make more software available as Nix packages
or NixOS service modules. This is in order to make the projects developed
under NGI0 easier to obtain and run – something that is not a given due to the
complexities involved in software development – and thus help end users and
developers to reap the benefits of the public funding campaign. Nix itself is
a proven technology for highly repeatable software builds and deployments, and
supports an ecosystem of tools for building a fully transparent software supply
chain.

2026 was the sixth edition of Summer of Nix and the first one built around
[NGI Forge](https://discourse.nixos.org/t/nix-ngi-ngi-forge-0-1-released/77213),
the new packaging platform of the Nix@NGI team, which presents packaged software
as ready-to-use apps in the [NGI Forge application catalog](https://ngi.nixos.org/).

The program was announced in a
[call for participants and mentors](https://discourse.nixos.org/t/summer-of-nix-2026-call-for-participants-and-mentors/77261)
on April 27th. Applications closed on May 31st, selected candidates were
notified on July 1st and the program ran from August 3rd to August 28th.

This year, 92 applications were received (the highest number yet!):

- 5 for the mentor role
- 87 for the participant role

Originally, a single team of one mentor and three to four participants was
planned. Due to the high number of outstanding applications, two teams of one
mentor and three participants were formed instead, each member working 100 hours
over four weeks.

The teams had the following goals:

- **NGI Forge team**
  - Packaging software from the
    [curated list of NLnet-funded projects](https://nlnet.nl/project/) using
    NGI Forge
  - Collecting structured feedback from participants to improve the packaging
    workflow
  - Improving the NGI Forge platform itself (fixes, features, documentation)
- **Nixpkgs team**
  - Packaging higher-complexity projects in
    [Nixpkgs](https://github.com/NixOS/nixpkgs)

# Summary

- 8 people in 2 teams (1 mentor and 3 participants in each team)
- Teams' regional and gender distribution (according to the
  [UN M49 standard](https://en.wikipedia.org/wiki/UN_M49)): 6 of the 17 UN
  sub-regions represented, 1 she/her and 7 he/him
  - 3 Western Europe
  - 1 Northern Europe
  - 1 Southern Europe
  - 1 Northern Africa
  - 1 Latin America and the Caribbean
  - 1 Australia and New Zealand

![](./participants-distribution.png)

## Expenses

| Cost Category                        |  Time [h] |    Amount [€] |
| :----------------------------------- | --------: | ------------: |
| Packaging work                       |     439.7 |      7 952.17 |
| NGI Forge development                |     176.9 |      3 560.07 |
| Overhead cost                        |     159.2 |      4 778.29 |
| **Total**                            | **775.8** | **16 290.53** |

- Time worked: 776 h
- Average compensation: 21.00 EUR/h
- Base stipend: 1 875 EUR per participant, 3 125 EUR per mentor

## Packaging work

### Nixpkgs team

Besides many package bumps and updates, the Nixpkgs team landed several
high-complexity packages and NixOS modules in
[Nixpkgs](https://github.com/NixOS/nixpkgs). These projects will be re-exported
to NGI Forge and offered there as apps.

| Project                    | Pull request                                                                                                  |
| :------------------------- | :------------------------------------------------------------------------------------------------------------ |
| DNSvizor                   | [dnsvizor: init at 0-unstable-2026-09-12](https://github.com/NixOS/nixpkgs/pull/559923)                       |
| SuperBOL                   | [vscode-extensions.ocamlpro.superbol: init at 1.0.0](https://github.com/NixOS/nixpkgs/pull/553241)            |
| Loops                      | [loops-server: init at 1.0.0-beta.14; nixos/loops-server: init](https://github.com/NixOS/nixpkgs/pull/548899) |
| Greenlight (BigBlueButton) | [greenlight: init at 3.8.2.4; nixos/greenlight: init](https://github.com/NixOS/nixpkgs/pull/550046)           |
| NodeBB                     | [nodebb: init at 4.15.1](https://github.com/NixOS/nixpkgs/pull/556079)                                        |
| qaul                       | [qaul, qauld: init at 2.0.0-rc.6](https://github.com/NixOS/nixpkgs/pull/549249)                               |
| LibreQoS                   | [libreqos: init at 2.2](https://github.com/NixOS/nixpkgs/pull/549846)                                         |
| TrailBase                  | [trailbase: init at 0.32.2](https://github.com/NixOS/nixpkgs/pull/552737)                                     |
| SSTorytime                 | [sstorytime: init at 0-unstable-2026-08-12](https://github.com/NixOS/nixpkgs/pull/548837)                     |
| Krill                      | [nixos/krill: init](https://github.com/NixOS/nixpkgs/pull/552258)                                             |
| ERIS - Kapla               | [ocamlPackages.kapla: init at 0.4.0](https://github.com/NixOS/nixpkgs/pull/556069)                            |
| Formulas                   | [python3Packages.formulas: init at 1.3.4](https://github.com/NixOS/nixpkgs/pull/552348)                       |

### NGI Forge team

The NGI Forge team packaged over 30 projects in the
[NGI Forge repository](https://github.com/ngi-nix/forge).

New packages:

| Project        | Pull request                                                                                    |
| :------------- | :---------------------------------------------------------------------------------------------- |
| OCaml-QUIC     | [recipes(ocaml-quic): init at 0-unstable-2026-03-16](https://github.com/ngi-nix/forge/pull/819) |
| BeaconDB       | [recipes(pkgs.beacondb): init at v0.2.0](https://github.com/ngi-nix/forge/pull/827)             |
| VulnerableCode | [pkgs: Init vulnerablecode](https://github.com/ngi-nix/forge/pull/867)                          |

New apps (with new packages or Nixpkgs re-exports):

| App              | Pull request                                      |
| :--------------- | :------------------------------------------------ |
| Amaranth HDL     | [#846](https://github.com/ngi-nix/forge/pull/846) |
| Authlib          | [#844](https://github.com/ngi-nix/forge/pull/844) |
| BeaconDB         | [#923](https://github.com/ngi-nix/forge/pull/923) |
| BIDS             | [#834](https://github.com/ngi-nix/forge/pull/834) |
| bluetuith        | [#828](https://github.com/ngi-nix/forge/pull/828) |
| Bottles          | [#824](https://github.com/ngi-nix/forge/pull/824) |
| CoMaps           | [#858](https://github.com/ngi-nix/forge/pull/858) |
| dokieli          | [#860](https://github.com/ngi-nix/forge/pull/860) |
| F3D              | [#859](https://github.com/ngi-nix/forge/pull/859) |
| FreeCAD          | [#955](https://github.com/ngi-nix/forge/pull/955) |
| Graphite         | [#905](https://github.com/ngi-nix/forge/pull/905) |
| KiCad            | [#820](https://github.com/ngi-nix/forge/pull/820) |
| LabPlot          | [#853](https://github.com/ngi-nix/forge/pull/853) |
| lib25519         | [#842](https://github.com/ngi-nix/forge/pull/842) |
| Mustang          | [#942](https://github.com/ngi-nix/forge/pull/942) |
| MWOffliner       | [#852](https://github.com/ngi-nix/forge/pull/852) |
| pcb-rnd, sch-rnd | [#912](https://github.com/ngi-nix/forge/pull/912) |
| PrismaFS         | [#866](https://github.com/ngi-nix/forge/pull/866) |
| Ricochet Refresh | [#941](https://github.com/ngi-nix/forge/pull/941) |
| SCION            | [#865](https://github.com/ngi-nix/forge/pull/865) |
| SDCC             | [#935](https://github.com/ngi-nix/forge/pull/935) |
| SignaturePDF     | [#904](https://github.com/ngi-nix/forge/pull/904) |
| Snix             | [#934](https://github.com/ngi-nix/forge/pull/934) |
| SuperBOL Studio  | [#930](https://github.com/ngi-nix/forge/pull/930) |
| Surfer           | [#825](https://github.com/ngi-nix/forge/pull/825) |
| TeXlyre          | [#823](https://github.com/ngi-nix/forge/pull/823) |
| Ties             | [#854](https://github.com/ngi-nix/forge/pull/854) |
| Typst            | [#926](https://github.com/ngi-nix/forge/pull/926) |
| vm-builder       | [#925](https://github.com/ngi-nix/forge/pull/925) |
| Zrythm           | [#903](https://github.com/ngi-nix/forge/pull/903) |

## Non-packaging work

In addition to packaging, the teams also:

- Contributed improvements to the NGI Forge platform:
  - [fix(ui): handle light and dark mode for inline code blocks](https://github.com/ngi-nix/forge/pull/972)
  - [feat: Added more data types for data.](https://github.com/ngi-nix/forge/pull/919)
  - [Docs: Add discussion on re-exporting packages and make scopes clearer.](https://github.com/ngi-nix/forge/pull/869)
  - [fix build errors when `build.debug` is enabled](https://github.com/ngi-nix/forge/pull/848)
  - [fix: support operating from Git linked worktrees](https://github.com/ngi-nix/forge/pull/822)
  - [feat: Allow application overrides](https://github.com/ngi-nix/forge/pull/843)
  - [Initial addition of scopes based on attrset.](https://github.com/ngi-nix/forge/pull/983)
  - [feat: Testing of app usage instructions](https://github.com/ngi-nix/forge/pull/922)
  - [feat: add package scopes](https://github.com/ngi-nix/forge/pull/880)

- Collaborated across teams: the NGI Forge team contributed fixes to Nixpkgs and
  Nixpkgs team participants wrote NGI Forge recipes. For example, SuperBOL was
  first packaged in Nixpkgs and then turned into an
  [NGI Forge app](https://ngi.nixos.org/app/superbol-studio)

- Provided regular NGI team office hours for the public

- Participated in the NixCon 2026 conference
  - [NGI Forge talk](https://www.youtube.com/watch?v=YQXnXc_DHJY) by Ivan Minčík
  - [Automated function/package/scope creation + override, and modules without `specialArgs`](https://www.youtube.com/watch?v=aAJmQ7pJETM)
    lightning talk by one of the mentors
  - Both mentors volunteered at the conference and two participants attended

# Evaluation

The 2026 edition was the first time NGI Forge was used by contributors outside
the core Nix@NGI team, and it proved to be a productive platform for new
contributors. During roughly one month of work, the two teams added over 30
apps and packages to NGI Forge and landed a dozen high-complexity packages and
NixOS modules in Nixpkgs, while also contributing improvements to the platform
and its documentation. The total cost of the program was approximately 16 300
EUR.

Splitting the cohort into two teams allowed us to accept more outstanding
applicants and to work on both NGI Forge and upstream Nixpkgs at the same time.
Collaboration between the teams happened naturally, but mostly on an ad hoc
basis.

The program aims to give everyone an equal chance to participate regardless of
gender, background or location. However, this year's cohort was mostly he/him
and centered on Europe, which reflects the
[demographics of the wider Nix community](https://nixos.org/surveys/community/2025/#country).

# Future plans

For future editions, we want to encourage more collaboration across teams by
creating more informal spaces where everyone can hang out and brainstorm
together.

Packages contributed to Nixpkgs during this year's program will be re-exported
to NGI Forge and offered there as apps, and the feedback collected from
participants will be used to further improve the NGI Forge packaging workflow.

We also want to especially encourage people from underrepresented groups and
regions to apply next year.
