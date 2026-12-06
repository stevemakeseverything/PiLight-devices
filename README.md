# PiLight laser devices

The online list of laser devices for [PiLight](https://github.com/stevemakeseverything/PiLight-issues). PiLight reads
it only when you choose **Look Online…** (File ▸ Laser Devices…, or Add Laser).

- `packages/<id>-<version>.pidev`: the laser devices, one version of each.
- `from.json`: which manufacturer sent each package. A package not named there is PiLight's own.
- `index.json`: the list PiLight reads. `index.json.sig` is its signature.

PiLight uses the list only if it's signed with PiLight's key, and a package only if its size and checksum are the
ones the list gives. A manufacturer's package shows as "from <manufacturer>" because the signed list says so.

## Sending a laser device

Make a `.pidev` in PiLight (File ▸ New Laser Device…, or Laser Settings ▸ Share This Laser ▸ Save as File…) and
open an issue or pull request here with it. Manufacturers: say so, and it will be listed as yours.

## Keeping the list (maintainer)

From a PiLight checkout:

```bash
npm run -s device-index -- add ../PiLight-devices path/to/device.pidev
npm run -s device-index -- build ../PiLight-devices ~/pilight-device-index.key
```

`build` checks every package and signs `index.json`. Commit `packages/`, `from.json`, `index.json` and
`index.json.sig` together.
