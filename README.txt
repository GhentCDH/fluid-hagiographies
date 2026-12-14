Database of Fluid Hagiographies of Long Tenth-Century Lotharingia
M-PATCH, Ghent University
==================================================================

Version:       0.1.0
DOI:           to be assigned
Export date:   2026-12-14 (date of the SQLite export)
Built:         2026-12-14T14:26:05Z (code f42f085, Pihka d1cc57f)

FILES

  hagiographies.sqlite   The dataset: a SQLite 3 database exported from the
                         project's PostgreSQL database. Links to the project's
                         restricted working files and placeholder links are
                         left out of this public copy. Open it with any SQLite
                         tool, e.g. the sqlite3 command line shell or DB Browser
                         for SQLite (https://sqlitebrowser.org/).
                         sha256 8b2cca3fc5cecace6d19d51d25b5fe4c8ee51df70d0577fb511fad0173bd863e

  hagiographies.html     A browser for the same data, in one self-contained
                         file. Double-click it to open it in a current web
                         browser (Chrome, Edge, Firefox, Safari 16.4+). It needs
                         no installation and no server. It embeds an identical
                         copy of hagiographies.sqlite (the front page shows its
                         sha256) and opens it in memory; the deposited database
                         file is never changed.
                         sha256 136afe7bd598fd80ea2a0cb8d10734f81f827b9b9a8f4861bece9e7133154013

  SHA256SUMS             Checksums of both files (check with: sha256sum -c SHA256SUMS).

NETWORK USE

  The browser works offline, with one exception: digitised manuscript images
  are shown with IIIF. Their manifests and images are loaded live from the
  institutions that hold them, and remain under those holders' rights and
  terms of use. Without a network connection those viewers stay empty.

LICENCES

  Data (hagiographies.sqlite and the data shown in the browser): Creative
  Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0),
  https://creativecommons.org/licenses/by-sa/4.0/

  Code of the browser: MIT licence, https://opensource.org/license/mit
  It is built on Pihka (GhentCDH, https://github.com/GhentCDH/pihka, MIT) and
  includes third-party software under its own licences, including Preact (MIT),
  SQLite (public domain), MapLibre GL JS (BSD-3-Clause), PMTiles (BSD-3-Clause)
  and fflate (MIT). The basemap uses OpenStreetMap data (ODbL) via Protomaps.

  TIFY IIIF viewer v0.36.2 is licensed under the GNU Affero General Public
  License v3.0 (AGPL-3.0). Its source code is available at
  https://github.com/tify-iiif-viewer/tify (tag v0.36.2).

  Excluded from these licences: the UGent Panno fonts and the Ghent University
  and GhentCDH logos. They are trademarks and property of Ghent University and
  may not be reused outside this work.

CREDITS

  See the Credits page in hagiographies.html for the M-PATCH project team,
  Ghent Centre for Digital Humanities (GhentCDH) and the funding (FWO
  I004326N), and for the full third-party notices.
