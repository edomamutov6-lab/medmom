# MedMom KG

> A healthcare discovery interface prototype for Bishkek, Kyrgyzstan.

**Status:** Front-end prototype · Sample data only

**[Open the live demo →](https://edomamutov6-lab.github.io/medmom/)**

## Overview

MedMom explores a single interface for finding pharmacies and medical facilities, browsing medication listings, and demonstrating appointment and chat workflows. The prototype brings these views together in a lightweight single-page website.

## Features

| View | Implementation |
| --- | --- |
| Home | Search routes into the medication catalog and quick navigation cards |
| Map | Leaflet map centered on Bishkek with example pharmacy markers and pharmacy filtering |
| Medication catalog | Sample medicine cards with local text filtering and an empty-results state |
| Hospitals | Example facility cards and appointment interaction mockups |
| Chat | Simulated messages for demonstrating the interface, with no medical guidance |
| Responsive layout | Mobile breakpoints, flexible navigation, cards and map layout |

## Technology

- HTML5, CSS3 and vanilla JavaScript
- Leaflet and OpenStreetMap for mapping
- Font Awesome icons
- GitHub Pages static deployment; no backend required for this version

## Run locally

1. Clone or download this repository.
2. Open `index.html` in a browser, or serve it with a local static web server.
3. An internet connection is required for external map tiles, icons and libraries.

## Manual smoke tests

The live demo was checked for a successful catalog search, an empty result, and a simulated chat reply. Responsive CSS is included; broader device and accessibility testing remains future work.

## Project scope

This is a demonstration, not a live healthcare service. Listings, prices, availability, appointment confirmations and chat responses are illustrative. The app does not connect users with real doctors, process medical records or provide medical advice. Do not enter personal or medical information.

## Next improvements

- Verified directory data and additional filters
- Full cross-device and accessibility testing
- Automated tests for navigation and filtering

## Credits

A student project exploring healthcare discovery and front-end development, with AI assistance during development. Map data © OpenStreetMap contributors.
