# Hong Kong Halal Certified Food Premises Directory

Structured dataset (CSV & Markdown) digitized from the printed directory published by **The Incorporated Trustees of the Islamic Community Fund of Hong Kong** (*Updated 31 October 2026*).

## Repository Contents

| File | Description |
| :--- | :--- |
| [`hongkong_halal_certified_premises.csv`](hongkong_halal_certified_premises.csv) | Complete RFC-4180 UTF-8 CSV dataset (255 premises across 10 sections), ready for direct import into Google Sheets or Excel |
| [`hongkong_halal_certified_premises.md`](hongkong_halal_certified_premises.md) | Full human-readable Markdown directory formatted as tables with original section headers and document notes |
| [`hongkong_halal_1.jpg`](hongkong_halal_1.jpg) | Source scan — Page 1 (Hong Kong Island #1–63, Kowloon #1–4) |
| [`hongkong_halal_2.jpg`](hongkong_halal_2.jpg) | Source scan — Page 2 (Kowloon #5–78) |
| [`hongkong_halal_3.jpg`](hongkong_halal_3.jpg) | Source scan — Page 3 (New Territories #1–28, Lantau #1–9, Lamma Island #1, Airport #1–6, Hotel Restaurants #1–22) |
| [`hongkong_halal_4.jpg`](hongkong_halal_4.jpg) | Source scan — Page 4 (Hotel Restaurants #23–50, Theme Park Restaurants #1–10, Airline Kitchens #1–2, Macau #1–8, Notes) |

## Dataset Summary (255 Total Entries)

| Region (`Region` Column) | Original Printed Section | Entries |
| :--- | :--- | ---: |
| `Hong Kong Island` | Restaurants with Halal Certification on Hong Kong Island | 63 |
| `Kowloon` | Restaurants with Halal Certification in Kowloon | 78 |
| `New Territories` | Restaurants with Halal Certification in New Territories | 28 |
| `Lantau` | Restaurants with Halal Certification in Lantau | 9 |
| `Lamma Island` | Restaurants with Halal Certification in Lamma Island | 1 |
| `Airport` | Restaurants with Halal Certification at Airport | 6 |
| `Hotel Restaurants` | Hotel Restaurants with Halal Certification | 50 |
| `Theme Park Restaurants` | Theme Park Restaurants with Halal Certification | 10 |
| `Airline Kitchens` | Airline Kitchens with Halal Certification | 2 |
| `Macau` | Restaurants with Halal Certification in MACAU | 8 |
| **Total** | **10 Sections** | **255** |

## CSV Schema

```text
Region,No,Name,Address,Area,Tel,Cuisine,Type,Expiry Date
```

- **`Region`**: Normalized section name (see table above).
- **`No`**: Original consecutive row number within each section (`1..N`).
- **`Name`**, **`Address`**, **`Cuisine`**: Double-quoted strings preserving original printed text (including Chinese, French, and Portuguese characters). Dash-only placeholders (`-`, `-----`) are normalized to empty fields.
- **`Area`**: Area/district name as printed (double-quoted when containing commas, e.g., `"Coloane, Macau"`).
- **`Tel`**: Telephone number formatted as printed (empty when blank or `-`).
- **`Type`**: Certification category code:
  - **`H`** — Halal Restaurant
  - **`HK`** — Halal Kitchen Restaurant
  - **`HF`** — Halal Friendly Restaurant
  - Category details: https://islamictrusthk.org/categories-of-halal-certificates
- **`Expiry Date`**: Certificate expiry date as printed (`DD/Mon/YY`, `D/Mon/YY`, `DD-Mon-YY`), `In Process`, or empty where physically obscured.

## Importing into Google Sheets

1. Open Google Sheets and create a new spreadsheet.
2. Select **File → Import → Upload** and choose [`hongkong_halal_certified_premises.csv`](hongkong_halal_certified_premises.csv).
3. Choose **Separator type: Comma** (UTF-8 encoding is detected automatically).

## Data Quality & Physical Occlusion Notes

All 255 rows (2,295 cells) were transcribed from high-resolution cropped bands and independently cross-checked via macOS Vision OCR plus native-resolution visual review. Seven cells were physically obscured in the source photographs (page-corner folds on Pages 2–3 and a metal staple on Page 4) and are intentionally left empty rather than guessed:

| Region | No | Premises | Field | Cause / Visible Fragment |
| :--- | ---: | :--- | :--- | :--- |
| Kowloon | 5 | Bushra | Expiry Date | Covered by Page 3 corner fold |
| Kowloon | 6 | Casablanca Restaurant & Bar | Expiry Date | Only `24/` visible beneath Page 3 fold |
| Kowloon | 7 | Carat Fine Indian Cuisine | Expiry Date | Only `20/J...` visible beneath Page 3 fold |
| Kowloon | 8 | Chicken Planet | Expiry Date | Only `27/May...` visible beneath Page 3 fold |
| Kowloon | 9 | Chilli Lime | Expiry Date | Only `22/Sep/2...` visible beneath Page 3 fold |
| New Territories | 1 | *(occluded)* | Name | Only suffix `...o Pizza` visible beneath Page 2 fold |
| Hotel Restaurants | 24 | Hopewell Hotel - Lobby Café | Expiry Date | Metal staple covers tens digit (`?2/Feb/27`) |

Additional notes:
- `New Territories #2` (`Ebeneezer's - Chinese University HK`) and `#3` (`Ebeneezer's - HKUST`) had their leading characters clipped by the Page 2 fold and were reconstructed from their visible suffixes and adjacent `Ebeneezer's` rows (#4–#6).
- `Kowloon #6` (`Casablanca Restaurant & Bar`) prints `460 3060 /2111 0508` with the leading digit before `460` clipped in the original printed spreadsheet.
- Printed column edge-truncations (e.g., `The University of Hong Ko`, `Happy Valley Racecou`, `Coloane, Taipa, Ma`) are preserved verbatim.

## Disclaimer & Attribution

Source data belongs to **The Incorporated Trustees of the Islamic Community Fund of Hong Kong** (`halal@islamictrusthk.org`). Information is subject to change without prior notice — please verify the validity of a premises' Halal certificate before patronising.
