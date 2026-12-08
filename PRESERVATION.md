# Stationsbord on disc 💿

In July 2026, after Sony announced the end of PlayStation game discs from 2028, GitHub offered a limited run of public repositories on physical media. Stationsbord got one. No download bar, no licence server, just a DVD.

![Scan of the blue GitHub DVD, labelled @davevancauwenberghe, 2026-11-23](docs/stationsbord-dvd.jpg)

*Proof of physical existence. It says "GitHub CD" and "DVD-ROM", because naming things is hard.*

| | |
| --- | --- |
| Medium | DVD-ROM |
| Archived on | 23 November 2026 |
| Contents | The `stationsbord` project files, without submodules |
| Commit | [`73b0bbf`](https://github.com/davevancauwenberghe/stationsbord/tree/73b0bbf5e998cbccccc45f01bdb3777f045dce6c) (`73b0bbf5e998cbccccc45f01bdb3777f045dce6c`) |

## What the disc can and cannot do

The disc preserves the source as it was at that commit. It does not preserve the world around it:

- npm dependencies are not committed to the repository, so `npm ci` needs a package registry.
- Timetables come live from [iRail](https://irail.be). A disc cannot tell you that your train is late, though history suggests a safe guess.
- Later changes exist only in Git. The disc will never receive a Dependabot PR, which some may consider a feature.

The licences in the snapshot still apply: [MIT](LICENSE) for the code, and CC BY-NC-SA 3.0 for the [train artwork](server/src/public/assets/trains/ATTRIBUTION.md).
