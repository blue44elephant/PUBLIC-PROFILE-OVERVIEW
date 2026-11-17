# Tall Detective

Tall Detective is a browser-based spatial analysis workbench for public, synthetic, historical, or otherwise authorized incident data. The current local repository is named `geoprofile`, and its interface displays **CrimeBench**; the screenshots below retain that in-app name.

## What it does

- Imports and validates incident records from CSV, JSON, and GeoJSON into locally stored cases.
- Provides shared filters, maps, and descriptive summaries for exploring where and when recorded incidents occurred.
- Offers candidate-series review, temporal and link summaries, and geographic model comparisons for analyst interpretation.
- Keeps data observations separate from model output and allows case export and re-import for reproducible review.

**Built with:** JavaScript, Node.js, Leaflet, and IndexedDB. Similarity and geographic rankings are research aids. They do not identify an offender, prove common authorship, or establish a person's location.

## Screenshots

The following screenshots come from an isolated browser GUI audit. All displayed incidents are synthetic test fixtures, not real case records.

### 1. Local case workspace

![Tall Detective local case workspace](01-case-workspace.png)

### 2. Descriptive analytics

![Synthetic incident analytics and filters](02-descriptive-analytics.png)

### 3. Geographic model view

![Synthetic incident locations and relative geographic-model scores](03-geographic-profile.png)

### 4. Temporal and link analysis

![Synthetic incident timeline and link controls](04-temporal-links.png)
