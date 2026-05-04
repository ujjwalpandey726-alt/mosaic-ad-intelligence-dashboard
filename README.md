# Mosaic Ad Performance Intelligence Dashboard

An interactive ad intelligence dashboard for the Mosaic Fellowship challenge. The app fetches Mosaic ad data, analyzes campaign performance, and turns raw metrics into clear marketing decisions.

## Live Features

- Fetches live ad data from the Mosaic API
- Summarizes portfolio KPIs including spend, revenue, ROAS, CPA, CTR, conversions, and wasted spend
- Classifies every ad into `Kill`, `Watch`, or `Scale`
- Highlights total wasted spend from underperforming ads
- Shows platform, brand, creative theme, ad type, CPA, CTR, and ROAS analytics
- Provides dynamic recommendations for each ad based on performance signals
- Includes searchable, filterable, sortable, and paginated ad-level data

## Decision Logic

The recommendation engine uses ROAS, spend, and days running to avoid making decisions on too little data.

- `Scale`: strong ROAS with meaningful spend
- `Kill`: low ROAS after enough spend or runtime
- `Watch`: marginal or early-stage ads that need more data

## Numerical Answer

`7303381.46`

This is the total wasted spend across 65 ads classified as `Kill` by the dashboard's verdict engine.

## Tech Stack

- HTML
- CSS
- JavaScript
- Chart.js
- Feather Icons
- Mosaic Ads API

## Run Locally

Open `index.html` in a browser.

## Deploy

This is a static site and can be deployed directly on Vercel.
