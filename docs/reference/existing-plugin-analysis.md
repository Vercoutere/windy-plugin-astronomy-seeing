# Analysis: windy-plugin-astronomy-seeing

Reference analysis of [coderGo93/windy-plugin-astronomy-seeing](https://github.com/coderGo93/windy-plugin-astronomy-seeing) at commit `05515a1` (v1.2.4, Feb 2026). Line numbers refer to `src/plugin.svelte`.

We are not forking this plugin. This document records what it does and what to avoid.

## How it works

- **Structure:** a single ~4,050-line Svelte file. About 750 lines are inline translations (6 languages), about 900 are styles, and the forecasting logic is a few hundred lines. No tests.
- **Data:** `getMeteogramForecastData(model, {step: 3})` for the selected Windy model, plus `getPointForecastData('cams')` for air quality.
- **Seeing (`calculateSeeingScore`, l.1689):** base score from wind speed at 250 hPa (falling back to 300 hPa), minus penalties for surface gusts, the surface–500 hPa lapse rate, camera sampling (pixel size vs focal length) and aperture.
- **Transparency (`calculateTransparencyScore`, l.1754):** cloud estimated from relative humidity at three levels, minus penalties for surface humidity, "PWV", AOD, PM2.5 and dust.
- **Overall score:** deep-sky or planetary imaging weighting, then labels such as "EXCELLENT" or "STAY HOME".

## Bugs and data issues

1. **Wind unit mix-up.** `windSpeed250` is stored in km/h (l.2864), but several functions treat it as m/s:
   - `estimatedSeeing = 1.5 + (windSpeed250 / 40) * 2.5` (l.1728) — the comment assumes m/s. A 47 km/h (13 m/s) jet gives 4.4″ instead of ~2.3″.
   - `getSeeingEstimate` (l.2093) — thresholds 20/35/50/70 are m/s-style values compared against km/h. 47 km/h is shown as "3.5–4.5″ (fair)".
   - The aperture penalty (l.1741), `getRecommendedExposure` and `getOptimalFocalLength` have the same problem.
2. **Surface values probably always missing.** Temperature, dew point, gusts and RH are read from the legacy meteogram as `temp-surface`, `dewpoint-surface`, `gust-surface`, `rh-surface` (l.2867–2889), with a fallback to `0`. The legacy meteogram appears to contain pressure levels only — other plugins (e.g. vicb/windy-plugin-sounding) fetch surface values separately through the point forecast. If so, the plugin always shows 0 °C / 0 °C / 100 % RH, permanently flags dew as "critical", and applies a fixed humidity penalty. Not verified against a live response.
3. **Low cloud under inversions is invisible.** Low cloud is estimated from RH at 850 hPa only (l.2905), with a linear `(RH − 40) × 1.67` mapping. Inversion stratocumulus at 925–950 hPa and surface fog are missed. A `cloudDataCache` for the model's own cloud fields is declared (l.1622) but never used.
4. **Deprecated endpoint.** `getMeteogramForecastData` is marked deprecated in Windy's plugin types ("legacy forecast/meteogram v1.2 endpoint, superseded by the v3 meteogram include … remove after the plugin is migrated"). The plugin may stop working when it is removed.
5. **Inconsistent hourly calculation.** The hourly table (l.2158) uses 200 hPa wind first (the main gauge uses 250/300), passes no gusts or lapse rate, and `calculateSeeingScore` uses the global `windSpeed250` rather than its parameter for the sampling penalty.
6. **Meaningless derived indices.**
   - "Stability index" (l.2927) is a miscomputed K-index (uses 850 hPa dew-point depression where the formula needs 700 hPa) — a thunderstorm index, irrelevant for seeing, and not used in any score.
   - "Precipitable water" (l.2932) is computed from surface RH and temperature only, not integrated over the column.
7. **Other.** The 7-day view samples one hour (23:00) per night; logic is duplicated with different constants (twilight sigmoid 95 vs 90, moon penalties 25/20); weather data refreshes every 30 s; heavy console logging.

## Design limitations

- Seeing is essentially a function of jet-stream speed. Shear and thermal gradients in other layers, the boundary layer and the ground layer are ignored.
- All guidance is for imaging (pixel scale, exposure, focal length). Nothing maps to visual observing (magnification, Pickering scale, limiting magnitude).
- No model comparison, no uncertainty, no explanation of which layer drives the result.

## Useful takeaways

- Windy's newer v3 data types expose, per pressure level, `temp-`, `wind-`, `windDir-`, `rh-`, `dewPoint-`, `cloud-` and `gh-` fields, plus `cloudBase`. Some models ("MLM" levels) provide up to ~60 levels. This is enough for a layered turbulence estimate.
- CAMS air-quality data is available through the point forecast.
- `suncalc` covers Sun and Moon positions; planets need another library.
