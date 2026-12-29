# Contributing

## Ways to help

- **Build reports.** Open a *Build report* issue, whether the board worked or not. Say which turntable and cartridge you used.
- **Measurements.** RIAA deviation, noise and THD are all missing. Put plots in `measurements/<name-or-date>/` with a short README about your setup.
- **Documentation.** Installation steps, photos and wiring notes for the 4002 and 4004.
- **Design changes.** Open an issue or discussion before you change the schematic or PCB.

Use [Discussions](../../discussions) for questions and ideas, and issues for bugs, build reports and proposals.

## Working on the KiCad files

- Use KiCad 10.
- Keep each PR to one change.
- Run ERC and DRC, and update the PCB from the schematic (F8) before you open the PR.
- Fill in `Manufacturer` and `MPN` for new parts, and `LCSC PN` if JLCPCB can assemble them.
- Mark hand-soldered parts as *Exclude from BOM*. CI still lists them in the full BOM as `Hand`.
- Add before and after screenshots of what you changed. KiCad diffs are hard to read.
- Don't commit gerbers, zips, BOMs or backups. CI builds them.
- Put project symbols and footprints in `parts/`, with `${KIPRJMOD}` paths.
- Add hardware changes to [CHANGELOG.md](./CHANGELOG.md).

## CI

Every PR runs the *KiCad* workflow. It fails on ERC errors, DRC errors and differences between schematic and board. It also builds the fabrication files, which you can download from the run's `fabrication` artifact.

## Releases

Push a tag named `vMAJOR.MINOR`. CI builds a draft GitHub release with the fabrication files, which a maintainer checks and publishes.

## License

Contributions are licensed like the rest of the project: CERN-OHL-S v2 for hardware, CC BY-SA 4.0 for documentation and GPL-3.0-or-later for scripts.
