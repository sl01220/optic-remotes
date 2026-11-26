# optic-remotes

Infrared remote databases for the **Remote** page of Optic Suite (M5Stack CardputerZero),
packed so the device can fetch them in one small download each.

The app reads `packs.json` from this repository
(`https://raw.githubusercontent.com/zedward856-spec/optic-remotes/main/packs.json`), shows the
packs under **Remote → Extra remotes**, and downloads the archive of the pack you pick. Every
download is checked against the sha256 in `packs.json` before anything is unpacked.

## What is here

| Pack | What | Source | Licence | Download |
|---|---|---|---|---|
| `flipper-irdb` | The main database: 1957 remotes (TVs, audio, projectors, fans, air conditioners ...). This is what **Download all remotes** fetches. | [Lucaslhm/Flipper-IRDB](https://github.com/Lucaslhm/Flipper-IRDB) | CC0 1.0 | 1.2 MB |
| `smartir` | 541 remotes, 142 946 buttons: air conditioners model by model (every mode, temperature and fan speed as its own button), plus fans, media players and lights. | [smartHomeHub/SmartIR](https://github.com/smartHomeHub/SmartIR) | MIT | 10.1 MB (200 MB on the device) |

```
packs.json                              the manifest
packs/<id>/<id>.tar.gz                  the pack
packs/<id>/LICENSE                      the source's licence, word for word
packs/<id>/ATTRIBUTION.md               where it came from, at which commit
packs/<id>/CONVERSION.txt               what went in, what came out, what was left out and why
```

Inside an archive everything is an ordinary Flipper `.ir` file (`Filetype: IR signals file`),
so the remotes also work on a Flipper Zero or anything else that reads that format. The
`smartir` archive additionally holds `index/NNN.txt`, lookup lists for the app's "Find my
remote", and a copy of the licence.

## Sources and licences

This repository is a collection. **Each pack keeps the licence of the database it was made
from**; see `LICENSE` in this folder and the `LICENSE` and `ATTRIBUTION.md` beside each pack.

- **Flipper-IRDB** is dedicated to the public domain (CC0 1.0 Universal). The files are
  unchanged; only the `_Converted_` folder (a machine-made copy of another database) and
  everything that is not a remote are left out.
- **SmartIR** is Copyright (c) 2019 Vassilis Panos and contributors, MIT licence. Its device
  code files (`codes/climate`, `fan`, `media_player`, `light`) were converted from Broadlink
  packets, Pronto hex and raw timings to Flipper raw signals. Codes in formats that could not
  be converted correctly (Xiaomi's packed format, 433 MHz radio codes, damaged entries) were
  left out and are counted in `packs/smartir/CONVERSION.txt`.

Two other databases were looked at and are **not** here:

- **probonopd/irdb**: its licence allows a *product* to include or access the database only
  after informing the project by opening an issue, with a notice in the product and up to three
  free units on request. That is not a licence to republish it in another public repository, so
  nothing of it is included.
- **irext/irext**: the repository holds a README and a licence only; the database itself is
  served by a web service.

The remotes are other people's recordings. They are offered as they are, without any promise
that a given file works with a given device.

## How the packs are built

The tools live in the app's repository under `tools/`:

```
git clone https://github.com/Lucaslhm/Flipper-IRDB   ~/.cache/irdb/Flipper-IRDB
git clone https://github.com/smartHomeHub/SmartIR    ~/.cache/irdb/SmartIR
python3 -I tools/ir_convert.py --selftest
python3 -I tools/make-ir-packs.py --out ~/optic-remotes \
    --flipper ~/.cache/irdb/Flipper-IRDB --smartir ~/.cache/irdb/SmartIR
```

`make-ir-packs.py` rewrites `packs.json` and everything under `packs/`. The archives are made
the same way every time (sorted, no dates, no owners), so the same sources give the same bytes
and the same sha256. `README.md` and `LICENSE` in this folder are kept by hand.

To try a build before publishing it, serve this folder and point the app at it:

```
cd ~/optic-remotes && python3 -m http.server 8765 --bind 127.0.0.1
OPTIC_REMOTES_URL=http://127.0.0.1:8765/ ./velvet
```

## Updating

Pull the sources, run `make-ir-packs.py` again, commit and push. A pack's `version` is
`<source commit date>.<source commit>.<converter revision>`; when it differs from what a
device has, the app offers the update.
