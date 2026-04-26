# ZCoords – Offline-First GIS Tool

<p align="center">
 <img width="1910" height="980" alt="image" src="https://github.com/user-attachments/assets/05c68852-8f91-441b-b436-a13d7e4c9f24" />
</p>

---

## Overview
ZCoords is a lightweight, browser-based GIS application designed for fast, operational use without installation.

It provides a hybrid online/offline mapping system, coordinate processing, and spatial analysis tools, all inside a single standalone HTML file.

---

## Core Features

### Coordinate Processing
- Batch input of latitude/longitude
- Automatic pairing
- Decimal ↔ DMS conversion
- Compact DMS format (aviation style)
- Rounding to integer seconds

---

### Mapping System

#### Online Mode (Default)
- Satellite (Esri)
- OpenStreetMap
- OpenTopoMap
- CartoDB Light / Dark
- Esri Street / Topo / NatGeo

#### Offline Mode
- Fully local SVG viewer
- No internet required
- Pan, zoom, coordinate tracking

---

### Geometry Engine
- Single point, line, polygon rendering
- Multi-polygon support
- Vertex editing (drag & modify)
- Visual highlighting for visibility on satellite maps

---

### Spatial Analysis
- Polygon intersection (polygon vs polygon)
- Layer intersection
- Minimum distance calculation
- Buffer (nautical miles)
- Vertex table generation
- Full report generation

---

### Elevation System (Online)
- Elevation lookup via API
- Local caching (no repeated calls)
- Supports:
  - Manual input
  - Cursor position
  - City selection
  - Polygon vertices (min / max / average)

---

### Layer System
- Import GeoJSON
- Multi-layer visualization
- Layer classification (FIR, CTR, ZONE)
- Visibility toggles
- Point-in-polygon detection

---

### City Search (Offline)
- ~7,800 Italian municipalities embedded
- Fast lookup
- Actions:
  - Zoom to city
  - Use coordinates
  - Add as point

---

### Export
- CSV
- GeoJSON
- KML (Google Earth)
- Analytical reports

---

## Architecture
ZCoords is built as a single-file application:

- HTML → structure  
- CSS → UI / layout  
- JavaScript → GIS logic  

No installation. No dependencies. No build tools.

---

## Usage
1. Open index.html in a browser
2. Insert coordinates or search a city
3. Draw geometry
4. Switch mode (Base / Advanced / GIS)
5. Run analysis or export results

---

## Limitations
- Elevation requires internet connection (API-based)
- No offline DEM (yet)
- Large datasets may affect browser performance

---

## Roadmap
- Offline elevation (SRTM integration)
- GPX import/export
- Advanced snapping tools
- Measurement tools (bearing, distance live)
- Project persistence improvements

---

## License
This project is licensed under the MIT License.

---

## Author
Rocco Zachele Ierussi
