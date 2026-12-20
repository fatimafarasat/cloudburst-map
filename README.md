# Cloudburst priority map

Interactive map from the master's thesis *Cloudburst hazard screening with machine learning and GIS prioritisation of nature-based stormwater solutions in Swedish towns* (MI4002, Dalarna University, 2026) by Fatima Farasat and Pooja Singh Thakur.

**Open the map:** https://fatimafarasat.github.io/cloudburst-map/

## What the map shows

For 68 Swedish towns (52 in Uppsala County, 15 in Jönköping County and Borlänge), on a grid of 50 m cells:

- cloudburst hazard predicted by a machine-learning model (XGBoost) trained on official hydraulic cloudburst maps
- the official cloudburst map, where one exists, with a swipe tool for comparison
- candidate sites for nature-based stormwater solutions (top 20 % priority per town), which can be recomputed with your own weights
- the certainty of each candidate site across 300 random weightings
- a plain-language explanation of any cell, including the main reasons behind its hazard (SHAP)
- a ranked list of candidate sites, downloadable as CSV with SWEREF 99 TM coordinates
- real flood places in Borlänge (2021), Jönköping and Habo (2024)
- a printable one-page sheet per town
- a method and validation page
- English and Swedish text

## Data sources

Lantmäteriet (elevation model, Topografi 50), Naturvårdsverket (Nationella marktäckedata), SGU (soil map), SCB (population on 1 km squares, urban areas), Länsstyrelsen Uppsala and Länsstyrelsen Jönköping (cloudburst maps), Länsstyrelsen Dalarna and Länsstyrelsen Jönköping (reports on real floods). All are open data.

The map shows no property lines, owners or addresses. Population is an estimate per cell.

## Limits

The map is a screening tool. It shows where to look first, not what to build. The hydraulic maps the model learns from do not include drain pipes, and the model ranks hazard; it does not forecast water depth. Every candidate site needs a check on the ground.

## Files

- `index.html`: the map page
- `towns.json`: summary figures for all towns
- `t/`: one data file, one relief image and one street layer per town

The site is static and runs entirely in the browser. It uses no cookies and loads nothing from other websites.

## How to cite

Farasat, F. and Singh Thakur, P. (2026), *Cloudburst priority map: machine-learning hazard and priority sites for nature-based stormwater solutions in 68 Swedish towns* [interactive web map]. Master's thesis project (MI4002), Dalarna University. https://fatimafarasat.github.io/cloudburst-map/
