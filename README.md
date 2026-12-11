# Asian Barometer Survey Explorer

An interactive explorer for public opinion on democracy, governance and society across East and Southeast Asia, built on the [Asian Barometer Survey](https://www.asianbarometer.org/) (ABS).

**Live:** <https://abs-explorer-sigma.vercel.app> · **Part of:** [marcowidodo.com](https://marcowidodo.com/#projects)

## What you can do

- **Single wave:** response distributions for any question, by country, in one survey wave.
- **Time series:** harmonized questions tracked across waves.
- **Map:** country-level results on a map.
- **Correlations:** how answers to two questions move together within each country.

## How it works

A static React app (React 19, Vite, D3, Recharts). All estimates are precomputed from the ABS microdata and shipped as JSON in `public/data/` (per-wave distributions, correlations and metadata, plus a harmonized time series). The browser only loads the files a view needs. No survey microdata is included in this repository.

| Path | Contents |
| --- | --- |
| `src/views/` | The four explorer views and the landing page |
| `src/components/` | Layout and shared chart components |
| `public/data/` | Precomputed estimates (generated; do not edit by hand) |

## Run locally

```bash
npm install
npm run dev
```

`.npmrc` sets `legacy-peer-deps` because `react-simple-maps` has not declared support for React 19.

## Versions

`main` is the version that is live (Waves 1–5). The `v2` branch is a rebuild covering Waves 1–6 with an R pipeline that computes every published number and an independent verification script; it will replace `main` when it is released.

## Data and license

Survey data © the Asian Barometer Survey; cite ABS when using results from this tool and see its data-release terms before reusing the estimates. The code is released under the [MIT License](LICENSE).
