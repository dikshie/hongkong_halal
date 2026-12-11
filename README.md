# Hong Kong & Macau Halal Certified Food Premises Directory

Google My Maps & Google Sheets-ready dataset (CSV & Markdown) synced with the official directory published by **The Incorporated Trustees of the Islamic Community Fund of Hong Kong** ([islamictrusthk.org](https://islamictrusthk.org/list-of-halal-certified-restaurants-in-hong-kong--macau-br-) / [halalhk.org](https://halalhk.org/), **Updated 30 November 2026**).

> **Interactive Google Map (all 255 premises):** [Hongkong Halal Food — Open in Google Maps](https://www.google.com/maps/d/edit?mid=17FpHnT5XGwIjmZsHWyZ85STlvvPkxhY&usp=sharing)

## Repository Contents

| File | Description |
| :--- | :--- |
| [`hongkong_halal_certified_premises.csv`](hongkong_halal_certified_premises.csv) | Complete RFC-4180 UTF-8 CSV dataset (**255 premises across 9 regions**), enriched with `Map Address`, verified WGS84 `Latitude`/`Longitude`, official `Google Maps URL`, and `Website` — ready for 1-click upload to **Google My Maps** or **Google Sheets** |
| [`hongkong_halal_certified_premises.md`](hongkong_halal_certified_premises.md) | Full human-readable Markdown directory formatted as tables with clickable website links, Google Maps pins, and official notes |
| [`hongkong_halal_1.jpg`](hongkong_halal_1.jpg) – [`hongkong_halal_4.jpg`](hongkong_halal_4.jpg) | Archived source scans of the 31 October 2026 printed directory |

## Dataset Summary (255 Total Entries — Updated 30 November 2026)

| Region (`Region` Column) | Original Section | Entries |
| :--- | :--- | ---: |
| `Hong Kong Island` | Restaurants with Halal Certification on Hong Kong Island | 65 |
| `Kowloon` | Restaurants with Halal Certification in Kowloon | 76 |
| `New Territories` | Restaurants with Halal Certification in New Territories | 29 |
| `Lantau` | Restaurants with Halal Certification in Lantau | 9 |
| `Lamma Island` | Restaurants with Halal Certification in Lamma Island | 1 |
| `Airport` | Restaurants with Halal Certification at Airport | 6 |
| `Hotel Restaurants` | Hotel Restaurants with Halal Certification | 50 |
| `Theme Park Restaurants` | Theme Park Restaurants with Halal Certification | 10 |
| `Macau` | Restaurants with Halal Certification in MACAU | 9 |
| **Total** | **9 Sections** | **255** |

*(Note: The 2 non-restaurant Airline Kitchens from the 31 October 2026 printed sheet are not included in the public restaurant directory on `halalhk.org`.)*

## CSV Schema

```text
Region,No,Name,Address,Area,Tel,Cuisine,Type,Expiry Date,Map Address,Latitude,Longitude,Google Maps URL,Website
```

- **`Region`**: Normalized section name (see table above).
- **`No`**: Consecutive row number (`1..N`) within each region.
- **`Name`**, **`Address`**, **`Cuisine`**: Double-quoted strings preserving exact names and UTF-8 characters (Chinese, French, Portuguese). Zero blank names or addresses.
- **`Area`**: Area/district name (double-quoted when containing commas, e.g., `"Coloane, Macau"`).
- **`Tel`**: Telephone number formatted as published (empty when not listed).
- **`Type`**: Certification category code:
  - **`H`** — Halal Restaurant
  - **`HK`** — Halal Kitchen Restaurant
  - **`HF`** — Halal Friendly Restaurant
  - Details: https://islamictrusthk.org/categories-of-halal-certificates
- **`Expiry Date`**: Certificate expiry date (`DD-MMM-YY` / `D-MMM-YY`) or `In Process`. Zero missing or occluded dates.
- **`Map Address`**: Standardized, unambiguous geocodable address always qualified with `, Hong Kong` or `, Macau` (typos, truncations, and lease-clause prefixes cleaned).
- **`Latitude`**, **`Longitude`**: Verified WGS84 decimal coordinates for all **255/255** premises (243 extracted directly from the official `maps.app.goo.gl` Google Maps Place links on `halalhk.org`; 12 resolved via the Hong Kong Lands Department Address Lookup Service `als.gov.hk`, OpenStreetMap Nominatim, Wikidata, or exact same-building coordinates, and verified against strict per-region bounding boxes).
- **`Google Maps URL`**: Official `maps.app.goo.gl` place link where provided (243/255 entries).
- **`Website`**: Official restaurant/hotel website URL where provided (167/255 entries).

## Uploading to Google Maps (Google My Maps)

Google Maps accepts CSV uploads through **Google My Maps** (on a desktop browser), and once uploaded you can view the map directly in the regular **Google Maps app** on iOS and Android.

### Step 1: Import the CSV in Google My Maps
1. Open [Google My Maps](https://www.google.com/mymaps) in a desktop browser and sign in with your Google account.
2. Click **+ Create a New Map** (top left).
3. Click **Untitled map** to rename it (e.g., *Hong Kong & Macau Halal Restaurants*).
4. Under **Untitled layer** in the left panel, click **Import**.
5. Drag and drop (or browse for) [`hongkong_halal_certified_premises.csv`](hongkong_halal_certified_premises.csv) from your computer (or import it from Google Drive).

### Step 2: Position & Title the Pins
1. **Choose columns to position your placemarks:**
   - Check **`Latitude`** and **`Longitude`** (usually auto-detected by Google My Maps — confirm `Latitude` is set to *Latitude* and `Longitude` is set to *Longitude*). This places all **255/255** pins immediately with zero geocoding errors.
   - *(Alternative: you can check **`Map Address`** instead to let Google geocode by address.)*
   - Click **Continue**.
2. **Choose a column to title your markers:**
   - Select **`Name`**, then click **Finish**.

### Step 3: Color-Code Pins by Region or Halal Type (Optional)
1. Under the imported layer, click **Uniform style**.
2. Change **Group places by** from *Uniform style* to:
   - **`Type`** — groups and color-codes pins into `H` (Halal Restaurant), `HK` (Halal Kitchen), and `HF` (Halal Friendly), **or**
   - **`Region`** — groups pins by Hong Kong Island, Kowloon, New Territories, Lantau, Airport, Hotel Restaurants, Theme Park Restaurants, Lamma Island, and Macau.
3. Click any pin on the map to view its full details (`Address`, `Area`, `Tel`, `Cuisine`, `Type`, `Expiry Date`, plus clickable **`Google Maps URL`** and **`Website`** links).

### Step 4: View Your Map in the Google Maps Mobile App
1. Open the **Google Maps** app on your phone (signed into the same Google account).
2. Tap **You** (or **Saved**) in the bottom bar.
3. Scroll down and tap **Maps**.
4. Select your saved map (*Hong Kong & Macau Halal Restaurants*) to overlay all 255 Halal pins directly inside Google Maps while navigating around Hong Kong & Macau.

### Sharing Your Map
- Click **Share** in Google My Maps to enable link sharing (anyone with the link can view it in Google Maps).

## Importing into Google Sheets

1. Open Google Sheets and select **File → Import → Upload**.
2. Upload [`hongkong_halal_certified_premises.csv`](hongkong_halal_certified_premises.csv) with **Separator type: Comma** (UTF-8 encoding is detected automatically).

## Disclaimer & Attribution

Source data belongs to **The Incorporated Trustees of the Islamic Community Fund of Hong Kong** (`halal@islamictrusthk.org`). Information is subject to change without prior notice — please check the validity of a premises' Halal certificate before patronising.
