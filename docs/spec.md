# Visual Seeing — product spec

| | |
|---|---|
| Status | Draft v0.1 — high-level guide, expected to change |
| Owner | Jonathan Vercoutere |
| Created | 2026-12-01 |

## 1. Problem

A visual observer deciding whether to take a telescope out has to piece together several tools, none of which answers the actual question:

- **Clear Outside** forecasts clouds well but says nothing about seeing; its red/orange/green rating is cloud-driven.
- **Astrospheric** has a good seeing model but only covers North America.
- **Meteoblue** offers a seeing index, but it is opaque (why is it bad?) and limited to 3 days for free users.
- **Windy** has all the raw atmospheric data (wind and temperature at every level, soundings, multiple models), but interpreting it requires meteorology knowledge.
- The existing **Windy astronomy-seeing plugin** derives seeing from jet-stream speed alone, is built around astrophotography (pixel scale, exposure times), and has data bugs that make its output unreliable (see `docs/reference/existing-plugin-analysis.md`).

The result: on a calm high-pressure night with a weak jet stream, different sources tell contradictory stories, and the observer can't tell which one is right or why.

## 2. Vision

**A Windy plugin that tells a visual observer, for any location and night: will it be clear, how steady and dark will it be, when is the best window, what is worth observing — and why.**

It should explain its reasoning in observer terms ("the jet stream is weak, but a sharp ground inversion will cause low-level turbulence until about 23:00") rather than presenting a single unexplained score.

## 3. Users

- **Primary:** a visual observer with a medium-to-large aperture telescope (reference setup: 305 mm f/5 Dobsonian) in lowland western Europe (reference site: Zwevegem, Belgium). Observes planets, the Moon, double stars and deep-sky objects.
- **Secondary:** visual observers anywhere Windy's forecast models are available, with any aperture.
- **Not targeted:** astrophotographers. Their needs (sampling, exposure, guiding) are out of scope.

## 4. Questions the plugin answers

1. **Will it be clear?** Cloud by layer, including fog and the low cloud trapped under inversions, with an honest confidence level based on how much models agree.
2. **How steady will the air be?** Seeing in arcseconds, translated into an expected Pickering score (1–10) and a practical magnification ceiling for the user's aperture, both at the zenith and at a target's altitude.
3. **How dark and transparent will it be?** An expected naked-eye limiting magnitude, combining site light pollution, the Moon, aerosols, moisture and thin high cloud.
4. **When, and what?** The best window tonight per target type (planets, Moon, double stars, galaxies, nebulae), taking target altitude into account.
5. **How should I prepare?** Telescope cool-down time based on the evening temperature drop, dew/frost risk on optics, and ground wind (scope shake).

## 5. Principles

- **Physics first, explainable always.** Seeing is derived from the full vertical profile of the atmosphere, not from one proxy. Every number can be traced back to the layers and inputs that caused it.
- **Honest uncertainty.** Show model disagreement and forecast range instead of false precision. Say when an input is missing instead of silently assuming a value.
- **Visual-first language.** Pickering scale, magnification, limiting magnitude, cool-down time — not pixel scale or exposure time.
- **Calibrated against reality.** The user can log what they actually observed. Over time the plugin compares forecasts with logs and can learn a local correction.
- **A tested core, separate from the interface.** The forecasting logic is a pure, unit-tested module that doesn't depend on Windy, so it can be validated against archived soundings and reused elsewhere later. The Windy plugin is a thin data-and-UI layer on top.

## 6. Scope

### MVP

- Location and time from Windy's picker and timeline.
- Data from Windy forecast models (at least ECMWF), using Windy's supported (non-deprecated) data APIs.
- Seeing estimate from the vertical profile, with a breakdown per layer (ground layer, boundary layer, free atmosphere, jet).
- Cloud by layer from the models' own cloud fields, plus cloud base.
- Hourly timeline for the selected night with the best window highlighted.
- Visual outputs: Pickering estimate, magnification ceiling for a configurable aperture, cool-down and dew/frost guidance.
- User settings: aperture, focal length, home site.

### Later

- Model comparison (ECMWF, ICON-EU/D2, AROME, UKV) with an agreement indicator.
- Transparency as limiting magnitude, including light-pollution data and aerosols (CAMS).
- Target planning: planets, the Moon and object types, with altitude-dependent seeing.
- Observing log and forecast-versus-reality calibration.
- Multi-night overview for the coming days.

### Non-goals

- Astrophotography advice (sampling, exposure, guiding).
- Running our own weather model; we interpret existing model output.
- Accounts or a backend for the MVP; any persistence is local to the user's browser.

## 7. Data (high level)

- **Windy forecast models:** temperature, wind speed and direction, humidity, dew point and cloud fraction per pressure level, plus surface values from the point forecast.
- **CAMS** (via Windy): aerosol optical depth, PM2.5, dust.
- **Ephemerides:** Sun, Moon and planets, computed in the plugin.
- **Light pollution:** source to be determined.

The detailed data inventory and its limits (vertical resolution, model availability, forecast range, rate limits) is part of the implementation research.

## 8. Success criteria

- **Accuracy:** on logged nights, forecast seeing within ±1 Pickering step of what was observed on most nights. The exact target will be set once a baseline exists.
- **Explainability:** for any night, a user can see which layer drives the seeing estimate and why.
- **Robustness:** missing inputs are shown as missing, never silently replaced by defaults.
- **Trust:** on nights like 5 December 2026 (strong high, weak jet, possible inversion cloud), the plugin gives a coherent answer where Clear Outside, Meteoblue and the existing plugin disagree.

## 9. Process

1. This spec — the high-level guide.
2. Research: how accurate astronomical seeing forecasting is built (state of the art, methods, validation). See the research issue.
3. Implementation approach: how to implement that research with the data and constraints available in a Windy plugin. See the implementation issue.
4. Architecture and MVP plan, broken into issues.

## 10. Open questions

- Which seeing method gives the best accuracy with only ~13 pressure levels (vs. the ~60 levels some models offer)?
- How well can the near-ground layer, which often dominates on calm winter nights, be estimated from model output at all?
- Which models are available to free Windy users through the plugin API, and how far ahead?
- Where can we get observed seeing data to validate against, beyond the user's own log?
- Plugin name: is "Visual Seeing" the right product name? The repo name `windy-plugin-astronomy-seeing` is already taken as a published Windy plugin name by the plugin we analysed, so the published plugin needs a unique `windy-plugin-…` name.
