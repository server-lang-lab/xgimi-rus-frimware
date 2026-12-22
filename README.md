# XGIMI Russian firmware (MINI)

Russian firmware for XGIMI projectors (KIMEDIA "PIGCHIVALROUS" custom layer:
Russian UI, Ru layer in Android/INUI). Flashed from a USB stick; each image is
a single `XGIMI_PIGCHIVALROUS_<model>.bin` file inside a RAR.

## Which projectors have Russian firmware

| Model | Images / revisions | Version |
|---|---|---|
| **H3S** | NEW H3S_G0015_XM13D | MINI V6.12.43 v6.3 |
| **H6** | H6 4K版 G0014_XM03D · H6 4K高亮定焦版 G0024_XM03P · H6 4K高亮定焦版 G0037_XM03P · H6 Pro 4K G0018_XM03E · H6 标准版 G0054_XM03P | MINI V6.12.43 v6.3 |
| **M1** | M1_G0021_XM13F | MINI V6.12.43 v6.3 |
| **MIRA** | 极米100时柔光艺术电视 MIRA_G0020_XM03F | MINI V6.12.43 v6.3 |
| **RS10** | RS10_G0039_XM13M · RS10Pro_G0040_XM03M · RS10Ultra_G0031_XM03S · RS10UltraCE_G0038_XM13S · RS10UltraME_G0064_XM23S | MINI V6.12.28 v3.2 |

### Newer Russian firmware (release `firmware-2026-12.1`)

Russian builds only (FULL, not MINI) — originals for these versions are not
included yet; flash a V6.12.43 original first (release `firmware-2026-12`),
then the Russian build for the same revision.

| Model | Images / revisions | Version |
|---|---|---|
| **H3S** | NEW H3S_G0015_XM13D | FULL V6.12.54 v6.4 |
| **H6** | H6 4K版 G0014_XM03D · H6 4K高亮定焦版 G0024_XM03P · H6 4K高亮定焦版 G0037_XM03P · H6 Pro 4K G0018_XM03E · H6 标准版 G0054_XM03P | FULL V6.12.54 v6.4 |
| **M1** | M1_G0021_XM13F | FULL V6.12.54 v6.4 |
| **MIRA** | 极米100时柔光艺术电视 MIRA_G0020_XM03F | FULL V6.12.54 v6.4 |
| **RS10** | RS10Ultra_G0031_XM03S · RS10UltraCE_G0038_XM13S · RS10UltraME_G0064_XM23S | FULL V6.13.15 v3.6 |

**H6: always check which revision YOUR unit is — G0024 / G0037 / G0014 /
G0018 / G0054 (and the XM-code: XM03P/XM03D/XM03E) — and take the H6 file
built for exactly that one.**

Original full firmware (FULLBIN) and the Russian firmware (MINI) are attached to
the release: the asset label is the firmware tree path
`<model>/<version>/<orig|ru>/<file name>` — the version directory is the
custom Russian build version (6.3, 6.4, 3.2, ...), and both the original
(FULLBIN, CN build) and the Russian build of that version live under it,
e.g. `H6/6.3/orig/...` and `H6/6.3/ru/...`. CN originals that have no
Russian counterpart yet keep their CN version directory (e.g. `H3/1.9.50/orig`).
Install order: original first, then the
Russian one with the same revision code
(XM03D/XM03P/XM03E/XM13D/XM13F/XM03F/XM13M/XM03M/XM03S/XM13S/XM23S).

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
- `MD5SUMS.txt` — MD5 checksums of every firmware image, paths
  `firmware/<model>/<version>/<orig|ru>/<file name>` (each release also
  carries its own `MD5SUMS.txt` asset for its files);
- `INSTALL.md` — quick install guide;
- Firmware images (`.rar`) are release assets, not files in the tree:
  label `<model>/<version>/orig/<file name>` — original full firmware (FULLBIN),
  label `<model>/<version>/ru/<file name>` — Russian firmware (MINI).

## Downloading the firmware

The .rar images are attached to the releases:

- [firmware-2026-12](https://github.com/server-lang-lab/xgimi-rus-frimware/releases/tag/firmware-2026-12)
  — original (FULLBIN) + Russian (MINI) firmware: orig V6.12.43 + RU v6.3,
  RS10 orig V6.12.28 + RU v3.2;
- [firmware-2026-12.1](https://github.com/server-lang-lab/xgimi-rus-frimware/releases/tag/firmware-2026-12.1)
  — Russian firmware only (FULL), V6.12.54 / RS10 V6.13.15.

- Asset **label** = `firmware` tree path `<model>/<version>/<orig|ru>/<file name>`, e.g. `H6/6.3/orig/H6 4K版_PG0014_XM03D_FULLBIN(V6.12.43_CN).rar`; the **name** is the original file name.
- File names: `<model>_<revision>_MINI_V<fw>[_RU<n>][_AOSP].rar`
  (example: `H6_XM03P_MINI_V6.12.43_RU5.1_AOSP.rar` = H6, revision XM03P, firmware 6.12.43, Russian 5.1).

The repository tree keeps only the docs and the key generator; the firmware images live in the release assets.

## Verifying downloads

Every image has an MD5 checksum in [MD5SUMS.txt](MD5SUMS.txt) (whole set,
paths `firmware/<model>/<version>/<orig|ru>/<file name>`); each release also
carries its own `MD5SUMS.txt` asset limited to its files.
Verify your download BEFORE flashing:

- Windows: `certutil -hashfile "file.rar" MD5`
- Linux: `md5sum file.rar`

The MD5 lines are written as `<md5>  firmware/<model>/<version>/<orig|ru>/<file name>`
(matching the release asset labels). GitHub also shows a `sha256:` digest on
each release asset — you can compare it with `certutil -hashfile "file.rar" SHA256`
or `sha256sum file.rar` to confirm the download itself is intact.

A corrupted download means a corrupted flash — and a corrupted flash means a dead projector.
