# The glass bowl

Picture all 8.3 billion people as glass balls in a bowl. Draw one at random and see who they are, where they live, and how their life compares with a typical life in your country. Would you swap?

Everything runs in the visitor's browser and the page contacts no outside website. Serve the folder from a web server (for example GitHub Pages); opening `index.html` straight from disk will not load the town list.

Files: `index.html` (the page, with the country data and name lists inside), `places.json` (towns and villages), `world.json` (country borders), `geo.js` (map code: d3-geo and topojson-client, ISC licence).

## Data sources

- World Bank, World Development Indicators (data updated 11 November 2026): population, growth, urban share, life expectancy, age shares, electricity, basic drinking water, internet use, adult literacy, deaths before age 5, labour force participation and unemployment by sex, educational attainment of adults 25+ and out-of-school rates (UNESCO), jobs in farming, industry and services, paid jobs, price levels. CC BY 4.0.
- World Bank, Poverty and Inequality Platform: 2026 median income and share under $3 a day per country. CC BY 4.0.
- Eurostat, HICP euro-area annual index, for converting to 2025 euros.
- GeoNames (geonames.org): towns and villages. CC BY 4.0.
- Natural Earth via world-atlas: country borders. Public domain.
- sigpwned/popular-names-by-country-dataset (CC0), built from Wikipedia's lists of most common given names and surnames.

Values with no real source are Claude's estimates and appear in grayish black on the page. People are simulated: a real name and a real place are combined at random.
