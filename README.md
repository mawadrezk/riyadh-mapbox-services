<h1 align="center">🗺️ Riyadh Services Map: Mapbox</h1>
<p align="center"><b>3,039 real services across Riyadh on a Mapbox map, with instant type filters and a full Arabic RTL interface.</b><br>خريطة تفاعلية تعرض 3039 خدمة من OpenStreetMap باستخدام Mapbox GL JS</p>

<p align="center">
  <a href="https://mawadrezk.github.io/riyadh-mapbox-services/"><img src="https://img.shields.io/badge/Live_Demo-Open_the_map-1976d2?style=for-the-badge&logo=mapbox&logoColor=white" alt="Live demo"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Mapbox_GL_JS-3.3.0-000000?logo=mapbox&logoColor=white" alt="Mapbox GL JS">
  <img src="https://img.shields.io/badge/GeoJSON-Data-4caf50" alt="GeoJSON">
  <img src="https://img.shields.io/badge/OpenStreetMap-Data-7ebc6f?logo=openstreetmap&logoColor=white" alt="OpenStreetMap">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3">
</p>

<p align="center"><a href="https://mawadrezk.github.io/riyadh-mapbox-services/"><img src="preview.svg" alt="Riyadh Services Map with Mapbox preview" width="100%"></a></p>

## Overview
A fast, clean view of the public services in Riyadh. Every point is a real place taken from OpenStreetMap. Tap a filter to show only one type, and tap a point to see its name and type.

## Features
- 📍 **3,039 services** loaded from GeoJSON files
- 🎛️ **Type filters with live counts**: hospitals (132), mosques (2,327), pharmacies (108), schools (472)
- 🎨 **Colored points** per service type on a Mapbox basemap
- 💬 **Popup** with the service name and type on click
- 🔤 **Arabic RTL**: the Mapbox RTL text plugin keeps Arabic labels correct (not reversed)
- 📱 Responsive layout

## Data
| Type | Count |
|---|---|
| 🕌 Mosques | 2,327 |
| 🏫 Schools | 472 |
| 🏥 Hospitals | 132 |
| 💊 Pharmacies | 108 |
| **Total** | **3,039** |

Source: OpenStreetMap contributors, stored as GeoJSON in this repo.

## Tech stack
| Area | Tools |
|---|---|
| Languages | JavaScript, HTML5, CSS3 |
| Map | [Mapbox GL JS](https://docs.mapbox.com/mapbox-gl-js/) 3.3.0 |
| Arabic text | mapbox-gl-rtl-text plugin 0.2.3 |
| Data | GeoJSON, OpenStreetMap |
| Hosting | GitHub Pages |

## Run locally
```bash
git clone https://github.com/mawadrezk/riyadh-mapbox-services.git
cd riyadh-mapbox-services
python -m http.server 8000
# open http://localhost:8000
```

## Project structure
```
├── index.html          # map and filters
├── Test.html           # test page
├── hospitals.geojson
├── mosques.geojson
├── pharmacy.geojson
└── school.geojson
```

## Author
**Mohamed Kandil**, Survey and GIS Manager, Riyadh. Learning React and the ArcGIS Maps SDK.
[GitHub](https://github.com/mawadrezk) · [LinkedIn](https://www.linkedin.com/in/mohamed-awad-kandiel)
