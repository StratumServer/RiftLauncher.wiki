# RiftLauncher Wiki

Start with Installation, then Usage covers everything from your first Vintage Story version to backups and mods.

## Pages

- [What is RiftLauncher?](https://github.com/StratumServer/RiftLauncher/wiki/What-is-RiftLauncher)
- [Installation](https://github.com/StratumServer/RiftLauncher/wiki/Installation)
- [Usage](https://github.com/StratumServer/RiftLauncher/wiki/Usage)
- [Translation](https://github.com/StratumServer/RiftLauncher/wiki/Translation)
- [Contributors](https://github.com/StratumServer/RiftLauncher/wiki/Contributors)
- [Roadmap](https://github.com/StratumServer/RiftLauncher/wiki/Roadmap)

## Source of Truth

- Releases and installers: the [GitHub Releases page](https://github.com/StratumServer/RiftLauncher/releases)
- App behavior and source: the [RiftLauncher repository](https://github.com/StratumServer/RiftLauncher)
- Open work and known issues: the [issue tracker](https://github.com/StratumServer/RiftLauncher/issues)

Each page should map a claim about the app to one of these, not to how VS Launcher (the project RiftLauncher forked from) used to behave.

## Reading Order

1. [What is RiftLauncher?](https://github.com/StratumServer/RiftLauncher/wiki/What-is-RiftLauncher)
2. [Installation](https://github.com/StratumServer/RiftLauncher/wiki/Installation)
3. [Usage](https://github.com/StratumServer/RiftLauncher/wiki/Usage)
4. [Translation](https://github.com/StratumServer/RiftLauncher/wiki/Translation), if you want to help translate RiftLauncher

## Writing Rule

If a step or a claim in this wiki cannot be verified against the app's current behavior or the repository, treat it as a hypothesis and do not write it as fact. This includes screenshots and linked videos: note plainly when one predates a UI or branding change instead of leaving the reader to guess why what they see doesn't match.

## Page Naming Rule

Wiki page titles become filenames in the wiki git repo, so keep them clonable on Windows:

- Do not use `<`, `>`, `:`, `"`, `/`, `\`, `|`, `?`, or `*`.
- Do not end a title with a space or a dot.
- Do not use reserved Windows device names (`CON`, `PRN`, `AUX`, `NUL`, `COM1`-`COM9`, `LPT1`-`LPT9`).

A title containing any of these makes `git clone` of this wiki fail with `error: invalid path` on Windows.

## Need Help?

Report bugs on the [issue tracker](https://github.com/StratumServer/RiftLauncher/issues) or ask on the [Stratum Discord server](https://discord.gg/vQm6z2urZs).
