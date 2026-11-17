# Blue Elephant

Blue Elephant is a Python desktop application for reviewing satellite imagery and historical observations. It helps a researcher save areas of interest, inspect imagery and acquisition metadata, compare dates, and record where coverage or image quality limits an interpretation.

## What it does

- Maintains a library of research areas and opens georeferenced optical imagery for visual review.
- Searches satellite catalogues and presents acquisition metadata, historical coverage, and gaps.
- Supports time-based imagery comparison and research workflows for maritime and airfield observations.
- Displays experimental spectral-change candidates with their source and quality context. These are **not verified aircraft counts** or operational findings.

**Built with:** Python, NumPy, SciPy, Rasterio, PyProj, Matplotlib, and Tkinter. Maritime site-specific results and private source data are omitted here. The source project documents Blue Elephant as a derivative rebrand of Keelix, originally authored by Sairaj Balaji.

## Screenshots

The custom-area and catalogue views show no operational results. The civilian Alice Springs examples use public satellite imagery and label their change candidates as unverified. Contains modified Copernicus Sentinel data (2020) in the civilian imagery examples; see the [Copernicus data notice](https://sentinels.copernicus.eu/documents/247904/690755/Sentinel_Data_Legal_Notice).

### 1. Saved research area

![Blue Elephant custom area viewer](01-custom-area.png)

### 2. Civilian imagery viewer

![Blue Elephant view-only Sentinel-2 imagery at a civilian airport](02-civilian-imagery.png)

### 3. Historical change review

![Unverified spectral-change candidates in a civilian example](03-change-review.png)

### 4. Satellite catalogue

![Satellite catalogue search interface with no selected result](04-satellite-catalogue.png)
