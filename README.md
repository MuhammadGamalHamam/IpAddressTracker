# IpAddressTracker

> IP address tracker - search any IP or domain and see its location, timezone, ISP and map - a Frontend Mentor challenge built with HTML, CSS, JavaScript and Leaflet.

![HTML](https://img.shields.io/badge/HTML-Static-E34F26)
![Leaflet](https://img.shields.io/badge/Leaflet-1.7.1-199900)
![Platform](https://img.shields.io/badge/Platform-Web-0175C2)

## What is it?

Built as a Frontend Mentor challenge solution: an IP address tracker. On load it detects your own IP and shows its location, timezone and ISP on a Leaflet map, and you can search any IP address or domain to look it up.

## Features

- Detects your IP on load via api.ipify.org and looks it up with the ipify Geo API
- Shows 4 fields: IP address, location (city + country), timezone, ISP
- Leaflet map centred on the coordinates with a marker (default view London, zoom 13)
- Search box: "Search for any IP adress or domain"

## Tech stack

| Layer | Technology |
|---|---|
| Markup | HTML (`index.html`, 69 lines) |
| Styling | CSS (`index.css`, Rubik font) |
| JavaScript | Vanilla JS (`index.js`, 84 lines) |
| Map | Leaflet 1.7.1 via unpkg CDN (with SRI) + OpenStreetMap tiles |
| APIs | ipify (`api.ipify.org` for your IP, `geo.ipify.org/api/v2/country,city` for geolocation) |
| Fonts | Google Fonts - Rubik 400;500;700 |

## Getting started

No build step - open `index.html` in a browser, or serve the folder with any static server:

```bash
git clone https://github.com/MuhammadGamalHamam/IpAddressTracker.git
cd IpAddressTracker
```

## Project structure

```
index.html        # Search box + 4 result fields + map container
index.css         # All styles
index.js          # IP lookup + Leaflet map (84 lines)
images/           # favicon, arrow icon, background pattern
design/           # Frontend Mentor design files
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
