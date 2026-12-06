# World Explorer

World Explorer is a country discovery page with a dark glass design, built with HTML, Tailwind utility classes, and beginner-friendly JavaScript.

## Run

Open **index.html** in a browser or use VS Code Live Server. Keep an internet connection on for Tailwind, Font Awesome, flags, and country data.

## Features

- Search by country or capital, filter by region, and sort by name, population, or area.
- Save and remove countries with the bookmark button; saved items stay after refresh.
- Open country details, borders, currencies, languages, and a Google Maps search.
- Compare two saved countries.
- Switch between light and dark themes; the selected theme stays after refresh.
- Show clean loading skeletons, empty results, and a retry message if the API is unavailable.
- Responsive page layout for phones, tablets, and desktops.

## Files

- **index.html**: page layout, Tailwind classes, country-card templates, and popup dialogs.
- **script.js**: API, search, filters, bookmarks, details, comparison, and theme.
- **PRESENTATION-GUIDE.md**: simple explanation of the JavaScript variables and all 26 code sections.

There is no separate CSS file or style block. The design uses Tailwind classes on HTML elements.

## API and saved data

The page loads full country data from https://countries.dev/countries?full=true. Saved country codes use the worldExplorerFavorites localStorage key. The theme uses worldExplorerTheme.

For the class demo order and JavaScript explanation, open [PRESENTATION-GUIDE.md](PRESENTATION-GUIDE.md).
