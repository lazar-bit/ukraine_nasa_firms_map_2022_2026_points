# ukraine_nasa_firms_map_2022_2026_points

## Overview

This repository contains an **interactive Kepler.gl point map** visualizing NASA FIRMS fire detection data over Ukraine between **2022 and 2026**.

Each detection is represented as an individual point, allowing users to explore the **spatial distribution and temporal evolution of fire detections** across the country. The visualization supports interactive exploration through a **time animation slider**, helping identify clusters, trends, and changes over time.

The purpose of this project is **academic, OSINT, and research-oriented visualization** of satellite-detected fire activity that may correlate with conflict-related events.

---

## Features

- **Interactive point map** of NASA FIRMS fire detections  
- **Individual detections visualized as points**
- **Monthly aggregation** of detections for easier temporal analysis 
- **Time animation slider** for exploring temporal changes  
- **Zoom functionality** for detailed spatial inspection  

---

## Usage

### 1. Live Map

Access the interactive point map here:

[Click here to view the FIRMS point map](https://lazar-bit.github.io/ukraine_nasa_firms_map_2022_2026_points/firms_ukraine_point.html)

The map can be explored by:

- zooming and panning across Ukraine  
- using the **time slider** to animate detections over time  
- inspecting spatial patterns of fire detections

---

### 2. Data

- **Source:** NASA FIRMS (Fire Information for Resource Management System)  
- **Coverage:** Ukraine, February 2022 – 2026  
- **Format:** CSV processed and visualized using Kepler.gl  
- **Visualization:** Individual satellite-detected fire events displayed as points

FIRMS provides near real-time active fire data derived from **MODIS and VIIRS satellite instruments**.

---

## Technical Notes

- **Map Hosting:** GitHub Pages  
- **Basemap:** Mapbox GL JS
- **HTML File Size:** 27 MB
- **Browser Recommendations:** Desktop Chrome/Firefox/Safari


This version of the map uses **points instead of 3D hexagonal aggregation**, improving compatibility browsers and reducing rendering load.

---

## References

- NASA FIRMS: https://firms.modaps.eosdis.nasa.gov/  
- Kepler.gl: https://kepler.gl  
- Mapbox GL JS: https://docs.mapbox.com/mapbox-gl-js  

---

## Disclaimer

This visualization is intended for **research, educational, and analytical purposes**.

NASA FIRMS detects thermal anomalies and active fires using satellite sensors. These detections **may originate from multiple sources**, including wildfires, agricultural burning, industrial activity, or conflict-related events. The data should therefore be interpreted cautiously and **does not independently confirm military activity or specific incidents**.
