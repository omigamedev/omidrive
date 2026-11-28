# OmiDrive: a SolidCraft plugin (in development)

The driveline to 3D print: shafts of any profile, universal joints, couplings, bearings and adaptors, bevel differentials with the ring gear at the side or the centre, gearboxes and axles.

**Nothing to install yet.** OmiDrive is planned. Its first release will target the SolidCraft release
current when it is ready (0.51 or later), and its progress is tracked in omicore: the
[OmiDrive issues](https://github.com/omigamedev/omicore/issues?q=is%3Aissue+label%3Aomidrive) and the
[milestones](https://github.com/omigamedev/omicore/milestones).

## What it will make

| Command | What it makes |
|---|---|
| `shaft` | Shafts round, D, double D, hex, square, keyed or splined; telescoping; printed or steel |
| `ujoint` | Universal (cardan) joints, single and double, and CV joints |
| `coupling` | Couplings and dogbones between shafts of any two profiles |
| `bearing` | Bearing housings and seats, printed bearings and bushings |
| `adaptor` | Adaptors for bought parts: bearings, steel shafts and pins, hex wheels, servo horns |
| `differential` | Bevel differentials with the ring gear at the side or the centre: open, locked or spur-gear |
| `gearbox` | RC gearboxes: three and four gears, slipper clutch, two speeds |
| `axle` | Beam, portal and stub axles |
| `edit` | Reopens the form of any OmiDrive part, to change it |

Every part is a component you can move, copy and join. Each prints without supports in the
orientation it marks, and takes its fits from the printer profile and its size from the scale
(`omi_scale`), design parameters that every Omi plugin shares. The details, with every parameter and its range, are in the
[plan](https://github.com/omigamedev/omicore/blob/main/docs/vehicle-parts-plan.md).

## How this repository works

OmiDrive's code is in [omicore](https://github.com/omigamedev/omicore), the library all the Omi plugins are built from.
This repository holds it in `core/` as a git submodule, pinned to the commit each release is built
from, beside what is OmiDrive's own: its Workshop listing (`solidcraft-workshop.json`) and
its release notes. Changes to the plugin are made, and issues opened, in omicore.

```bash
git clone --recursive https://github.com/omigamedev/omidrive
cd omidrive
./build.sh          # builds omidrive-<version>.zip from core/, once omicore has OmiDrive
```

## License

[MIT](LICENSE).
