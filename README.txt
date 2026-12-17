# Database of Fluid Hagiographies of Long Tenth-Century Lotharingia

M-PATCH, Ghent University

- **Version:** 0.1.4
- **DOI (all versions):** https://doi.org/10.5281/zenodo.25332133
- **Export date:** 2026-12-17 (date of the SQLite export)
- **Built:** 2026-12-17T14:46:04Z (code 2d1639e, Pihka c0cbff6)
- **Online (always the latest version):** https://ghentcdh.github.io/fluid-hagiographies/
- **Repository:** https://github.com/GhentCDH/fluid-hagiographies

## Files

- **`hagiographies.sqlite`**: the dataset, a SQLite 3 database exported from
  the project's PostgreSQL database. Links to the project's restricted working
  files and placeholder links are left out of this public copy. Open it with
  any SQLite tool, e.g. the sqlite3 command line shell or DB Browser for
  SQLite (https://sqlitebrowser.org/).
  sha256 `8b2cca3fc5cecace6d19d51d25b5fe4c8ee51df70d0577fb511fad0173bd863e`
- **`docs/hagiographies.html`**: a browser for the same data, in one self-contained file.
  Double-click it to open it in a current web browser (Chrome, Edge, Firefox,
  Safari 16.4+). It needs no installation and no server. It embeds an
  identical copy of `hagiographies.sqlite` (the front page shows its sha256)
  and opens it in memory; the deposited database file is never changed.
  sha256 `13021865f823e7e766ccac0292fc19d5dc1a801cb1f3838c5b9600cbbd6836f8`
- **`SHA256SUMS`**: checksums of both files (check with: `sha256sum -c SHA256SUMS`).
- **`README.md`** and **`README.txt`**: this text (identical files).

`docs/` is published with GitHub Pages: `docs/index.html` forwards to `docs/hagiographies.html`, so the online address always shows the latest release.

## Network use

The browser works offline, with one exception: digitised manuscript images are
shown with IIIF. Their manifests and images are loaded live from the
institutions that hold them, and remain under those holders' rights and terms
of use. Without a network connection those viewers stay empty.

## Licences

- **Data** (`hagiographies.sqlite` and the data shown in the browser): Creative
  Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0),
  https://creativecommons.org/licenses/by-sa/4.0/
- **Code of the browser:** MIT licence, https://opensource.org/license/mit .
  It is built on Pihka (GhentCDH, https://github.com/GhentCDH/pihka, MIT) and
  includes third-party software under its own licences, including Preact (MIT),
  SQLite (public domain), MapLibre GL JS (BSD-3-Clause), PMTiles (BSD-3-Clause)
  and fflate (MIT). The basemap uses OpenStreetMap data (ODbL) via Protomaps.
- **TIFY IIIF viewer v0.36.2** is licensed under the GNU Affero General Public
  License v3.0 (AGPL-3.0). Its source code is available at
  https://github.com/tify-iiif-viewer/tify (tag v0.36.2).
- **Excluded from these licences:** the UGent Panno fonts and the Ghent
  University and GhentCDH logos. They are trademarks and property of Ghent
  University and may not be reused outside this work.

## Credits

See the Credits page in the browser for the M-PATCH project team, Ghent Centre
for Digital Humanities (GhentCDH) and the funding (FWO I004326N), and for the
full third-party notices.
