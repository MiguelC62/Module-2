# Overview

My plan is to develop a data analysis program that focuses on environmental measurements in order to create climatology maps of Argentina. This program will cluster cloud cover frequency, aerosol optical depth, and surface albedo. The first module will use R programming and statistical analysis tools to produce quality indicators. The second module uses QGIS software to generate maps of these variables and the main map with the typology. This final map incorporates the 24 capital provinces as marker. Each map is in geoJSON format for use on a webpage. Clicking on the main map marker will pull up all the information from this site.

[Software Demo Video](https://youtu.be/FFuJo4Qj77c)

# Development Environment

This project was developed using a combination of GIS tools, programming tools, and version-control platforms:

QGIS 3.36+
Used to generate and visualize geospatial layers of Argentina, create clustering-based solar typologies, compute thematic maps (AOD, albedo, cloudiness), clean CSV files, and perform spatial joins.

Excel / LibreOffice Calc
For creating and cleaning the CSV file containing Argentina’s 24 provincial capitals with latitude/longitude.

Visual Studio Code
Main development environment for the web application.

Data Source:
CSV of 24 provincial capitals (24+ markers to satisfy project requirements).
Unified polygon dataset of Argentina containing:

CSV of Argentina with Typology class (5 solar typologies), AOD, Albedo, and Cloudiness
Created in QGIS using Join attributes by location (Spatial Join).

Additional thematic map layers exported as GeoJSON from QGIS.

# Useful Websites

- [QGIS Documentation](https://docs.qgis.org)
- [EPSG Coordinate System Database](https://epsg.io/)

# Future Work

{Make a list of things that you need to fix, improve, and add in the future.}

- GeoJSON simplification to improve front-end map performance.
- Interactive filter controls to display only specific typologies or threshold-based conditions (e.g., AOD > 0.3).
- Export QGIS styles into React/Leaflet for full visual consistency
