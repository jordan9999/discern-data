# diSceRN offline Open Food Facts packs

Per-country subsets of the [Open Food Facts](https://world.openfoodfacts.org) database, built for
offline barcode lookups in diSceRN (Scientifically Rigorous Nutrition). Built 2026-12-17T02:11:13Z from the
Open Food Facts CSV export (`en.openfoodfacts.org.products.csv.gz`).

| Country | Products | Download | Unpacked | File |
|---|---:|---:|---:|---|
| Japan | 46,675 | 5.0 MB | 5.9 MB | `discern-off-jp-v1.sqlite.gz` |
| United States | 891,074 | 141.6 MB | 160.5 MB | `discern-off-us-v1.sqlite.gz` |

Each `.sqlite.gz` is a gzipped SQLite database (pack format 1): tables `meta`, `dict` and
`products(code INTEGER PRIMARY KEY, z BLOB)`, where `z` is a zlib-compressed JSON record (Open Food
Facts API field names) using the preset dictionary in `dict`. `manifest.json` lists the packs
with their SHA-256 checksums.

Only products with ingredients, nutrition or additive data are included, and only the fields
the app uses: name, brand, ingredients, per-100 g/ml nutrition, NOVA group, Nutri-Score grade,
drink categories, serving size and additive tags.

## Licence

Data © Open Food Facts contributors. This derived database is made available under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/); individual
contents under the [Database Contents License](https://opendatacommons.org/licenses/dbcl/1-0/).
See `LICENSE`. If you redistribute or adapt it, keep the attribution and share alike under ODbL.
