# XGIMI Russian firmware (MINI)

Russian firmware for XGIMI projectors (KIMEDIA "PIGCHIVALROUS" custom layer:
Russian UI, Ru layer in Android/INUI). Flashed from a USB stick; each image is
a single `XGIMI_PIGCHIVALROUS_<model>.bin` file inside a RAR.

## Models, versions and files

Tree on disk and in every asset label: `firmware/<model>/<version>/<orig|ru>/<file name>`.
`ru` = Russian custom build (FULL/MINI), `orig` = original FULLBIN (CN build).
The version directory is the **custom build version** (6.3, 6.4, 3.2, ...);
CN originals without a Russian counterpart keep their CN version (e.g. `H3/1.9.50/orig`).

| Model | Files | Versions (ru/orig) |
|---|---|---|
| **H3** | 2 | 1.9.50 (orig); 7.1 (ru) |
| **H5** | 4 | 3.4 (ru/orig); 5.1 (ru/orig) |
| **H6** | 16 | 4.1 (ru/orig); 5.1 (ru); 6.3 (ru/orig); 6.4 (ru) |
| **M1** | 8 | 3.2 (ru); 3.4 (ru/orig); 4.3 (ru); 5.5.10 (orig); 6.3 (ru/orig); 6.4 (ru) |
| **H3S** | 5 | 5.0 (ru/orig); 6.3 (ru/orig); 6.4 (ru) |
| **Z6x** | 1 | 1.1 (ru) |
| **Z7x** | 15 | 1.2 (ru); 1.3 (ru); 2.0 (ru); 2.2.27 (orig); 3.2 (ru); 3.4 (ru); 4.3 (ru/orig); 5.5.11 (orig); 6.0 (ru); 6.4 (ru/orig) |
| **Z8x** | 1 | 6 (ru) |
| **MIRA** | 3 | 6.3 (ru/orig); 6.4 (ru) |
| **RS10** | 5 | 1.4 (ru); 1.5 (ru); 3.2 (ru/orig); 6.8.25 (orig) |
| **H6 Pro** | 10 | 1.0 (ru); 2.0 (ru); 2.2 (ru/orig); 3.3 (ru); 3.4 (ru); 5.5.11 (orig); 6.3 (ru/orig); 6.4 (ru) |
| **H3S NEW** | 2 | 3.4 (ru); 5.5.11 (orig) |
| **H6 lite** | 7 | 1.0 (ru); 2.3.1 (ru/orig); 3.4 (ru); 5.0 (ru/orig); 5.1.11 (orig) |
| **H6 zoom** | 2 | 3.4 (ru); 5.5.11 (orig) |
| **Z6x Pro** | 2 | 3.4 (ru/orig) |
| **RS Pro 2** | 2 | 5.0 (ru/orig) |
| **RS10 Pro** | 4 | 1.4 (ru); 3.2 (ru/orig); 6.8.25 (orig) |
| **RS10 MINI** | 2 | 1.2 (ru/orig) |
| **RS10 Ultra** | 6 | 1.5 (ru); 3.2 (ru/orig); 3.6 (ru); 3.7 (ru); 6.3.48 (orig) |
| **RS10 Ultra CE** | 4 | 3.2 (ru/orig); 3.6 (ru); 3.7 (ru) |
| **RS10 Ultra ME** | 4 | 3.2 (ru/orig); 3.6 (ru); 3.7 (ru) |
| **RS10 Ultra Elite** | 3 | 1.4 (ru); 1.5 (ru); 6.3.48 (orig) |

Revision twins with identical content exist on purpose (e.g. H6 `G0024`/`PG0037`
and `G0054`/`PG0054`, RU `G0037`/`G0054`): the file names carry the revision
code printed on YOUR unit, content is the same image.

**H6/H6 Pro/RS10: always check which revision YOUR unit is — G0024 / G0037 /
G0014 / G0018 / G0054 (and the XM-code: XM03P/XM03D/XM03E/XM13S/...) — and
take the file built for exactly that one.**

Install order: original FIRST, then the Russian one with the same revision code.

## Activation key generator

On first boot the Russian firmware asks for an activation key (bound to the
serial number). The serial is on the projector body / in `ro.boot.serialno` (ADB).

`generator/xgimi-keygen.exe` — Windows GUI, no console window:
paste the serial (Ctrl+V) → Generate → key. Batch mode: one serial per line
in the input field, the result is a `serial<TAB>key` table. The Selftest button
runs the built-in test vectors.

The key generator was shared by the firmware developer.

## Repository layout

- `generator/xgimi-keygen.exe` — activation key generator (Windows GUI);
- `MD5SUMS.txt` — MD5 checksums of every firmware image (108 files), paths
  `firmware/<model>/<version>/<orig|ru>/<file name>`; the release carries the
  same file as an `MD5SUMS.txt` asset;
- `INSTALL.md` — quick install guide;
- Firmware images (`.rar`) are release assets, not files in the tree:
  label `firmware/<model>/<version>/<orig|ru>/<file name>`, name = original file name.

## Downloading the firmware

Everything lives in ONE release:
[firmware-2026-12](https://github.com/server-lang-lab/xgimi-rus-frimware/releases/tag/firmware-2026-12)
— originals (FULLBIN) + Russian firmware (MINI and FULL), all models and versions.

- Asset **label** = `firmware/<model>/<version>/<orig|ru>/<file name>`, e.g.
  `firmware/H6/6.3/orig/H6 4K版_PG0014_XM03D_FULLBIN(V6.12.43_CN).rar`;
- Asset **name** = the original file name (GitHub dots spaces in names;
  the label always keeps the exact tree path).

## Verifying downloads

Every image has an MD5 checksum in [MD5SUMS.txt](MD5SUMS.txt) (whole set,
paths `firmware/<model>/<version>/<orig|ru>/<file name>`).
Verify your download BEFORE flashing:

- Windows: `certutil -hashfile "file.rar" MD5`
- Linux: `md5sum file.rar`

GitHub also shows a `sha256:` digest on each release asset — you can compare it
with `certutil -hashfile "file.rar" SHA256` or `sha256sum file.rar` to confirm
the download itself is intact.

A corrupted download means a corrupted flash — and a corrupted flash means a dead projector.
