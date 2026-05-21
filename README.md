# NordSky

NordSky is a minimalist single-page weather interface for Norway. It lets users select a `fylke`, open the related `kommune` list, and view live weather conditions with a 7-day forecast.

## Live Demo

You can test the project live here:

```text
https://morhpanel.github.io/NordSky/
```

The live version is published with GitHub Pages and reflects the current public build of the project.

## Overview

This project is built as a lightweight static frontend with no build step and no backend.

It focuses on:

- clean selection flow from `fylke` to `kommune`
- live forecast data from Open-Meteo
- current Norwegian municipality structure
- fast deployment as a static site

## Features

- Minimal interface with centered branding and local user time
- Full `fylke -> kommune` browsing flow
- Kommune search inside the dropdown
- Current weather conditions
- 7-day weather outlook
- Static deployment friendly

## Stack

- HTML
- CSS
- Vanilla JavaScript
- Open-Meteo Geocoding API
- Open-Meteo Forecast API

## Project Structure

```text
.
├── index.html
└── README.md
```

## Run Locally

You can open `index.html` directly in the browser, or serve the folder with a simple local server.

Example with Python:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Deploy

The project is ready for static hosting.

Recommended options:

- GitHub Pages
- Netlify
- Vercel

## GitHub Pages

After pushing the repository:

1. Open the repository on GitHub
2. Go to `Settings`
3. Open `Pages`
4. In `Build and deployment`, choose:
   - `Source: Deploy from a branch`
   - `Branch: main`
   - `Folder: / (root)`
5. Save
6. Your done

Your site will be published at:

```text
https://YOUR_USERNAME.github.io/YOUR_REPOSITORY_NAME/
```

## Notes

- Weather data depends on Open-Meteo API availability
- Municipality coordinates are resolved through Open-Meteo geocoding
- Place names stay in original Norwegian

## Author

Made by MorhPanel
