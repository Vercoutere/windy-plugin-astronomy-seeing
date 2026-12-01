# Implementation approach: seeing forecasting inside a Windy plugin

| | |
|---|---|
| Status | Implementation research v1.0 |
| Date | 2026-12-01 |
| Inputs | Spec (`/home/claude/windy-plugin-astronomy-seeing/docs/spec.md`), [`seeing-forecasting-state-of-the-art.md`](seeing-forecasting-state-of-the-art.md) (called **"the research report"** below; its reference numbers are written **[R13]** etc.), `existing-plugin-analysis.md` |
| Scope | How to implement the research report's recommendations with the data, APIs and constraints of a Windy plugin, how to validate it, and the first issues to file |

## How to read this document

Each claim about Windy's API carries one of these tags:

| Tag | Meaning |
|---|---|
| **[V-types]** | Verified in Windy's TypeScript declarations (`@windycom/plugin-devtools` 3.0.5, the latest on npm, published 2026-10-05). The file and line are given. **Types prove the shape of a call or response. They do not prove that a server returns that data to a third-party plugin, for every model, or for free users.** |
| **[V-doc]** | Verified in Windy documentation, the official template repository or a staff post. The URL is given. |
| **[U]** | Unverified or an assumption. Each one maps to a spike in section 8. |

Labels for other claims:

- **Established**: comes from cited literature.
- **Own calculation**: arithmetic I ran in throwaway scripts (`/tmp/seeing/*.py`) using published formulas. Assumptions are stated.
- **Judgement**: my own design recommendation. It has not been validated.

The type-definition root used throughout is `T/ = /home/claude/src/windy-plugin-astronomy-seeing/node_modules/@windycom/plugin-devtools/types/`.

The shell could not reach windy.com, open-meteo.com or the radiosonde archives. So nothing here was checked against a live Windy response. That is why spike S1 comes first.

---

## 1. Summary

**What a plugin can get from Windy (verified shapes, availability per model unverified)**

- The supported data call is `getPointForecastData(model, {lat, lon, step, days, interpolate, extended}, include, httpOptions)`, with an `include` object of `{header, celestial, meteogram, summary, debug, airgram, sounding}` **[V-types: `T/client/fetchForecastHosts.d.ts` L14–49; `T/node-forecast-v3.d.ts` L713–721]**.
- `sounding: true` returns, per level and time step:
  - `temp-*`, `wind-*`, `windDir-*`, `rh-*`, `dewPoint-*`, `cloud-*` and `gh-*`;
  - plus surface `dewPoint` and `cloudBase`.
  - Source: **[V-types: `node-forecast-v3.d.ts` L396–449]**.
- The level set is one of two **[V-types: L62–138]**:
  - 13 "Windy" pressure levels plus surface, **with no 975 hPa and no 250 hPa**;
  - or 59 "MLM" levels from 1060 to 140 hPa plus surface.
- `header.availableLevels` says which set was served, and `header.model` says which model actually answered **[V-types: L164, L184]**.
- **Which products return MLM levels is not documented anywhere I could find [U].**
- The legacy `getMeteogramForecastData` is deprecated **[V-types: `T/client/fetch.d.ts` L25–33]**.

**What is not available to a plugin**

- **No** TKE, heat flux, friction velocity, boundary-layer height, skin temperature or radiation in the point forecast **[V-types: absent from `DataHash2`/`SoundingDataHash2`]**.
- **No** low/mid/high cloud fields in the basic point data. Staff confirmed that missing layers are not provided **[V-doc: community topic 43487]**.
- **No** AOD in CAMS point data **[V-types: `AirQDataHash2` L348–391]**.
- Clear-air turbulence and AOD exist only as map overlays **[V-types: `T/client/rootScope.d.ts` L46]**.

**Method (judgement, building on the research report)**

- Build a layered C<sub>n</sub>² profile from adjacent level pairs, using geopotential height for Δz.
- Use the Osborn & Sarazin (O&S) closure [R13], rewritten in a division-free form.
- Keep Dewan [R15] and HMNSP99 [R16] as switchable closures.
- Add a separate Monin–Obukhov ground-layer module that outputs a regime plus a range.
- Keep mirror cool-down and dew/frost as separate instrument terms.
- Translate to D/r0, a Pickering estimate and a magnification ceiling.
- Use one calibration factor per layer group and per vertical-resolution class.

**The outer-scale "ambiguity" is settled.** O&S set E = S², so L = √(2/Ri) carries an implicit 1 m reference length that the calibrated k absorbs (k<sub>eff</sub> = 6 m<sup>4/3</sup>).

- An independent public implementation computes it exactly this way: S as Δu/Δz in s⁻¹, Δz from geopotential, and |dθ/dz| [Haslebacher et al. code, see §3.2].
- I reproduced the research report's worked inversion number: 2.2×10⁻¹⁶ m<sup>−2/3</sup>, giving 0.44″ (own calculation).

**Resolution matters more than the closure for the boundary layer.** In a synthetic test profile (own calculation):

- Sampling at the 13 Windy levels without the surface node lost about 95% of the turbulence below 1 km.
- It also lost 45% above 1 km.
- Adding the surface node recovered most of the boundary-layer part.
- Consequence: calibrate **per layer group and per resolution class**, and always use the surface node.

**Validation without our own instruments**

- Run a resolution-transfer experiment on high-resolution radiosondes (De Bilt, Uccle, Lindenberg). This needs no seeing truth.
- Validate the ground-layer regime against the Cabauw 200 m mast and surface fluxes (CC BY 4.0, KNMI).
- Benchmark the profile closures against the Calern GDIMM archive (a continental European site).
- Hindcast with Open-Meteo historical and previous-run forecasts, not Windy data (Windy's terms forbid bulk downloading).
- The user's log is the final truth. Detecting a modest night-to-night skill (Spearman ρ = 0.3) needs about 85 logged nights; a strong one (ρ = 0.5) needs about 30 (own calculation).

**Top risks**

1. Whether ECMWF sounding data (and any MLM levels) are actually served to a third-party plugin, and to free users. A 2019 restriction on ECMWF data for plugins is documented [V-doc]; ECMWF went fully open in October 2025.
2. Ground-layer skill may be near zero.
3. The closure and calibration on 13 levels.

S1 (data-access matrix, about 1 day) resolves risk 1. S2 and S3 bound risks 2 and 3.

---

## 2. Data inventory

### 2.1 How a plugin requests data (verified shapes)

```ts
import { getPointForecastData, getReftimeIso } from '@windy/fetch';
const { data: payload } = await getPointForecastData(
  'ecmwf',                                  // PointProducts
  { lat, lon, step: 1, days: 3 },           // PointForecastOptions
  { header: true, sounding: true, debug: true }, // IncludeInQueryString
  { abortSignal },                          // HttpOptions
);
// payload.data      : DataHash2 (surface time series)
// payload.sounding  : SoundingDataHash2 (per-level series)
// payload.header    : availableLevels, model, refTime, elevation, modelElevation, merged, daysAvail
```

- **Signature and options:** `T/client/fetchForecastHosts.d.ts`. `PointForecastOptions` is at L14–36, with `step?: 1 | 3` at L18, `days` at L22, `interpolate` at L26 and `extended` at L31. `getPointForecastData` is at L49 **[V-types]**.
- **Include flags:** `IncludeInQueryString` at `T/node-forecast-v3.d.ts` L713–721 **[V-types]**.
- **Response payload:** `WeatherDataPayload2` at L535–553. `sounding?`, `meteogram?` and `airgram?` are optional properties **[V-types]**.
- **Types vs reality:** `SoundingDataHash2` is the intersection of the meteogram, airgram, `rh-*` and `dewPoint-*` hashes (L438–449). So `sounding: true` should be enough on its own **[V-types for the shape; U for whether the server returns all keys]**.
- **Null handling:** `NumValue` is typed as `number` (`T/types.d.ts` L50), but real responses may contain `null` or `NaN` **[U]**. The adapter must check every value with `Number.isFinite`.
- **Deprecated route:** `getMeteogramForecastData` is marked `@deprecated` as the legacy v1.2 endpoint, "superseded by the v3 meteogram include" (`T/client/fetch.d.ts` L25–33) **[V-types]**. Do not use it.
- **Model run time:** `getReftimeIso(model)` (`fetchForecastHosts.d.ts` L37) detects a new model run cheaply **[V-types]**.
- **Elevation:** `getElevation(lat, lon)` (`T/client/fetch.d.ts` L86) **[V-types]**.
- **Archive:** `loadForecastArchive(model, selRange, latLon)` returns only a surface `DataHash2` (`fetchForecastHosts.d.ts` L70) **[V-types]**. Whether it is free and how far back it goes is **[U]**. It has no profile data, so it is not useful for hindcasting seeing.

### 2.2 Inventory table

The status column says what is proven about the data's shape. Runtime availability per model and tier is **[U]** throughout, and spike S1 resolves it.

| Field (what we need it for) | Source / API | Models (declared) | Levels | Free / Premium | Verified how |
|---|---|---|---|---|---|
| Temperature per level (θ, dθ/dz) | `sounding` → `temp-<level>` (K) | Any `PointProducts` type-wise; real coverage **[U]** | 13 Windy levels or 59 MLM levels, + `surface` | **[U]** | **[V-types]** `node-forecast-v3.d.ts` L421–425; levels L62–138 |
| Wind speed / direction per level (shear) | `sounding` → `wind-<level>` (m/s), `windDir-<level>` (deg, true) | same | same | **[U]** | **[V-types]** L426–435 |
| Geopotential height per level (Δz) | `sounding`/`meteogram` → `gh-<level>` (m) | same | same | **[U]** | **[V-types]** L411–415 |
| RH and dew point per level (PWV, cloud, dew) | `sounding` → `rh-<level>` (%), `dewPoint-<level>` (K) | same | same | **[U]** | **[V-types]** L440–448 |
| Cloud fraction per level | `meteogram`/`sounding` → `cloud-<level>` (0–100) | same | same | **[U]** | **[V-types]** L407–410 |
| Cloud base | `cloudBase` (m), optional "if available" | **[U]** which models | — | **[U]** | **[V-types]** L403–405 |
| Surface dew point | `meteogram`/`sounding` → `dewPoint` (K) | same | surface | **[U]** | **[V-types]** L397–400 |
| 2 m temperature (assumed 2 m) | `data.temperature` (K) | all point products | surface | **[U]** | **[V-types]** `DataHash2` L290–293. The 2 m height is **[U]**, by NWP convention |
| 10 m wind, gust, direction (assumed 10 m) | `data.wind`, `data.windGust`, `data.windDir` (m/s, deg) | same | surface | **[U]** | **[V-types]** L300–313 |
| Surface pressure (θ at surface node) | `data.pressure` (**Pa**) | same | surface | **[U]** | **[V-types]** L315–318 |
| Precipitation, weather icon | `data.precipAmount`, `data.icon` | same | surface | **[U]** | **[V-types]** L259–288 |
| Levels served, model served, run time | `header.availableLevels`, `header.model`, `header.refTime`, `header.update` | — | — | — | **[V-types]** L160–237. `update` is "undefined for MLM responses" (L187–189) |
| Model vs site elevation | `header.elevation`, `header.modelElevation` (m) | — | — | — | **[V-types]** L196–199, L228–231 |
| Spliced models | `header.merged` (`mergedModelStartIndex`, name) | — | — | — | **[V-types]** L201–226. **One response can contain two models** |
| Forecast days available | `header.daysAvail` | — | — | **[U]** whether tier-dependent | **[V-types]** L176–179 |
| Sunrise / sunset / dusk | `celestial` | — | — | — | **[V-types]** `T/interfaces.d.ts` L370–402. Not needed: we compute our own ephemerides |
| PM2.5, PM10, dust, SO₂, CO, O₃, NO₂, AQI | `getPointForecastData('cams' \| 'camsEu', …)` → `AirQDataHash2` | `cams`, `camsEu` | surface | **[U]** | **[V-types]** L348–391; `airQualityProducts` `rootScope.d.ts` L74 |
| **AOD 550 nm** | **Not in point data.** Map overlay `aod550` only | `cams` | — | — | **[V-types]** absent from `AirQDataHash2`; overlay listed in `rootScope.d.ts` L46. Staff confirmed unlisted layers are not served **[V-doc: topic 43487]** |
| Low/mid/high cloud, fog, visibility, CAPE | **Not in point time series.** Overlays `lclouds`/`mclouds`/`hclouds`/`fog`/`visibility` only. `visibility` exists only in `WeatherNow` (current time) | — | — | — | **[V-types]** `DataHash2` lacks them; overlays at `rootScope.d.ts` L46; `WeatherNow.visibility` L644–647 |
| Clear-air turbulence (EDR) | Map overlay `turbulence` only. A point value could only be read via `getLatLonInterpolator()` while that overlay is displayed, which would change the user's map | — | flight levels | **[U]** | **[V-types]** overlay `rootScope.d.ts` L46; interpolator `T/client/interpolator.d.ts` L12. Whether it can be read without being displayed is **[U]** |
| TKE, sensible/latent heat flux, u*, PBL height, skin temperature, radiation | **Not available** | — | — | — | **[V-types]** absent from all point hashes |
| Observed soundings (radiosondes) | Windy has a `radiosonde` POI layer; observation URLs via `getObservationsUrl` | — | — | **[U]** | **[V-types]** `rootScope.d.ts` L199; `fetch.d.ts` L64. Format and terms **[U]**. Not planned for use |
| Per-user cloud storage (observing log) | `@windy/http` `get/put/del` on `/plugins/v1/storage/<authorId>:<pluginName>`. Login required. 64 KB per value. 300 reads and 60 writes per user per minute | — | — | Login, not Premium | **[V-doc]** windy-plugin-template `examples/08-plugin-storage/README.md` (template v5.1.0, commit b4c42e3, 2026-11-11) |

### 2.3 Models, levels, time step and range

- **Declared point products** **[V-types: `T/client/rootScope.d.ts`]**:
  - global: `mblue`, `gfs`, `ecmwf`, `icon` (L82);
  - local: `iconD2`, `iconEu`, `arome`, `aromeFrance`, `ukv`, `czeAladin`, `hrrrConus`, … (L78).
  - The default point product is `mblue` (L70).
  - Store keys for the user's selection: `product` (`d.ts.files/dataSpecifications.d.ts` L250), `timestamp` (L233), `pickerLocation` (L768) **[V-types]**.
- **The two level sets** **[V-types: `node-forecast-v3.d.ts`]**:
  - **Windy set (L62–76):** surface, 1000, 950, 925, 900, 850, 800, 700, 600, 500, 400, 300, 200, 150 hPa.
    - It has **no 975 hPa and no 250 hPa**, although the map supports both (`rootScope.d.ts` L38).
    - Standard-atmosphere heights (own calculation): 1000 → 111 m, 950 → 540 m, 900 → 989 m, 850 → 1457 m, 300 → 9164 m, 200 → 11784 m.
    - The gap between 300 and 200 hPa is about 2.6 km, right where the jet core often sits (around 250 hPa). Jet shear will therefore be smoothed.
  - **MLM set (L78–138):** 59 pressure levels from 1060 to 140 hPa.
    - Spacing is 5–20 hPa (roughly 40–170 m) in the lowest kilometre.
- **What "MLM" is: [U].** The evidence:
  - The header comment says a query to a default model "can return MLM or other model" (L181–184).
  - `update` is undefined for MLM responses (L187–189).
  - The debug block times an "MLM BE", meaning a backend (L151–154).
  - I could not find public documentation. My hypothesis is that MLM is tied to the default `mblue` product, not to ECMWF. If so, the research report's "prefer MLM when available" means "prefer a different model" — a real trade-off, not a free upgrade. S1 settles this.
- **Time step:** `step: 1 | 3` **[V-types: L18]**.
  - A Premium user reported getting 1 h steps with `step: 1` on the old endpoint [V-doc: community topic 37461; user post, no staff reply].
  - Windy markets 1 h steps as a Premium feature in its UI [V-doc: community topic 23730].
  - **Whether free users get 1 h data through the plugin API is [U].**
- **Forecast range:**
  - The client constants are 5 days collapsed for free users, 7 days, and 15 days extended (`rootScope.d.ts` L226–238).
  - The `extended` option says users without Premium get a longer range of real data in the extended view (`fetchForecastHosts.d.ts` L27–31) **[V-types]**.
  - Whether the server truncates `days` for free users is **[U]**.
  - Per-model length (for example ICON-D2 and AROME at about 2 days, ECMWF at 10) must be read at runtime from `header.daysAvail` and the returned `ts` array. Do not hard-code it.
- **Update frequency:** Premium gets at least 4 updates a day; for ECMWF, 4 a day for the first 3 days, then 2 [V-doc: topic 23730, staff reply]. What free users get through the plugin API is **[U]**.
- **ECMWF access for third-party plugins: [U], and the top risk.**
  - In 2019 staff said ECMWF data was not available to non-official plugins, and that the data loader returned placeholder data [V-doc: community topics 8471 and 8416].
  - Since 1 October 2025, ECMWF's whole real-time catalogue is open under CC BY 4.0 [sciencebusiness.net, ECMWF announcement]. That removes the licensing reason.
  - Windy's own template example 06 still calls `getPointForecastData('ecmwf', …)` (template `examples/06-foehn-chart/Chart.svelte` L27).
  - None of this proves that real ECMWF soundings reach a published third-party plugin. S1 compares the plugin's numbers with Windy's own sounding view.

### 2.4 Rate limits, caching, terms

- **Built-in cache:** `HttpOptions` has `cache` (internal LRU cache, on by default), `ttl` and `abortSignal` (`T/client/d.ts.files/http.d.ts` L11–62) **[V-types]**.
  - Use `abortSignal` to cancel stale requests when the picker moves.
  - Rely on the LRU cache with a TTL tied to the model run.
- **Rate limits:** no official limit is documented.
  - A 2026 community post asks whether a reported 3 requests/s limit is enforced. It also reports publishing failures above about 2.7 MB bundles. There is no visible staff answer [V-doc: topic 44557]. Treat both as **[U]**.
  - **Our budget (judgement):**
    - 1 request per model per location change, plus 1 CAMS request.
    - Debounce picker moves by 500 ms.
    - **No polling.** The existing plugin refreshed every 30 s.
    - Re-fetch only when `getReftimeIso` reports a new run, checked at most every 30 min while the plugin is open.
- **Terms of use:**
  - Staff said the same terms apply to all models.
  - They pointed to Terms of Use §4.6 (prohibited activities). They also advised building plugins that work inside Windy rather than exporting data [V-doc: topic 36116].
  - **Consequences (judgement):**
    - No "export forecast" feature.
    - The hindcast harness must **not** use Windy data. It uses Open-Meteo, radiosondes and ECMWF open data instead.
    - Raw Windy responses captured during spikes stay out of the public repo (gitignored fixtures).
    - The observing log stores our derived quantities (per-layer J, regime, Pickering estimate), not raw Windy series.
  - Ask in Windy's plugin-developer Slack before publishing [V-doc: topic 32547 says staff offer invite-only Slack support].
- **Publishing:**
  - The plugin `name` must start with `windy-plugin-` (`T/interfaces.d.ts` L1231–1238) **[V-types]**.
  - New plugins are private by default (template changelog 4.2.2) [V-doc].
  - Local testing: run `npm start`, then load `https://localhost:9999/plugin.js` at `https://www.windy.com/developer-mode` [V-doc: template README].

### 2.5 What the research needs that is missing, and the workaround

| Needed | Status | Workaround (judgement unless cited) |
|---|---|---|
| ≥ 80–100 levels [R17][R41] | Not available. At best 59 MLM levels, otherwise 13 | Per-resolution-class, per-layer-group calibration (§3.5). Show the resolution class in the UI |
| Sensible heat flux, u*, Obukhov length | Not available | Bulk Monin–Obukhov solution from T2m, U10 and the lowest above-ground level (§4.1). Produces a range, not a point value |
| TKE / EDR profile | Not available (CAT is a map overlay only) | Shear and stability from the profile carry the closure. CAT is dropped from the MVP |
| PBL height | Not available | Diagnose it from the profile: lowest level where bulk Ri exceeds 0.25, or the top of the surface-based inversion |
| Surface/skin temperature, net longwave radiation | Not available | 2 m temperature trend as the cooling proxy [R44]. Cloud fraction from `cloud-*` as a radiative-cooling modifier |
| AOD for extinction [R71] | Not in point data | Later scope: (a) read the `aod550` overlay via the interpolator only on explicit user action **[U]**; (b) PM2.5/dust as a coarse proxy, labelled as such; (c) user-entered SQM or NELM |
| Low/mid/high cloud, fog | Not as fields | Integrate `cloud-*` by `gh` into low/mid/high bands. Diagnose fog from surface dew-point depression, wind and lowest-level cloud (§4.4) |
| 250 hPa level | Not in the Windy set | Accept and flag "jet shear under-resolved" when the 300 and 200 hPa winds both exceed 30 m/s. MLM includes 250 hPa |
| Light pollution | Not in Windy | Later scope: user-entered SQM, Bortle class or NELM |

---

## 3. Method and formulas

### 3.1 Feasible methods given the inventory

Judgement, ranked:

| Method (research report §) | Feasible? | Role |
|---|---|---|
| O&S Tatarskii with a shear/stability length [R13] | **Yes**: needs T, P, u, v and gh per level, all declared | **Default free-atmosphere and boundary-layer closure** |
| Dewan 1993 [R15], HMNSP99 [R16] | **Yes**: same inputs | Switchable alternatives for comparison (spike S4) |
| Basu & Holtslag Ri-dependent length [R34] | Partly: needs σ<sub>θ</sub>, which we don't have | Research experiment only. A simplified Ri suppression variant is tested in S4, never the default |
| TKE-based closures [R17][R22] | **No**: no TKE | — |
| HV-5/7 [R36][R37] | Yes | Climatology baseline and sanity prior only |
| Jet-only proxy | Yes | Baseline to beat (it is the existing plugin's method). τ0 indicator input |
| Monin–Obukhov W71 surface layer [R55] | Yes, with bulk-estimated fluxes | Ground-layer module (§4) |
| Statistical correction from user logs | Yes | Shrinkage calibration (§3.6) |
| Multi-model spread | Yes, if S1 confirms several models serve soundings | "Later" uncertainty measure |

### 3.2 Settling the O&S outer-scale ambiguity

**The published equations [R13] (verified on ar5iv):**

- C<sub>T</sub>² = k·L<sup>4/3</sup>·(dθ̄/dz)²
- L = √(2E / ((g/θ)·dθ̄/dz)), with E = S²
- S = [(du/dz)² + (dv/dz)²]<sup>1/2</sup>
- C<sub>n</sub>² = k·(80×10⁻⁶ P/(Tθ))²·L<sup>4/3</sup>·(dθ̄/dz)², with k = 6.0

The paper states no units for the gradients.

**The physics (established + own reasoning):**

- With E a true TKE (m² s⁻²), L = √(2E)/N is the buoyancy length scale, in metres.
- Setting E = S² (s⁻²) makes L = √2·S/N = √(2/Ri), which is dimensionless.
- That is equivalent to E = (S·ℓ)² with ℓ = 1 m.
- Since k is a single calibrated constant, ℓ<sup>4/3</sup> is absorbed into it: **k<sub>eff</sub> = 6 m<sup>4/3</sup> with S in s⁻¹ and dθ/dz in K m⁻¹.** No author code is needed to settle this.

**Independent confirmation:**

- Haslebacher et al. [R41] published their implementation (github.com/CarolineHaslebacher/Astroclimate-future-project, branch `code`, `climxa.py`, functions `E` and `Cn2_func`; I cloned and read it).
- It uses:
  - forward differences between adjacent pressure levels;
  - Δz from geopotential z/g;
  - S² = (Δu/Δz)² + (Δv/Δz)² in s⁻²;
  - **|Δθ/Δz|** inside L;
  - C<sub>n</sub>²·Δz summed per layer.
- They set k = 1 and applied a multiplicative calibration to the final seeing.
- Their T and P come from the lower level of each pair. **I recommend layer-midpoint values instead (judgement).**

**Division-free form (own algebra), used in the implementation.** Substituting L:

> **C<sub>n</sub>² = k<sub>eff</sub> · (80×10⁻⁶ P/(T θ))² · (2 S² θ / g)<sup>2/3</sup> · |dθ/dz|<sup>4/3</sup>**

This is identical to O&S. It is finite when dθ/dz → 0 (it tends to 0) and when S → 0 (it tends to 0), so it needs no special cases. It also shows that, in this closure, C<sub>n</sub>² ∝ (S·|dθ/dz|)<sup>4/3</sup>.

**Reproduction check (own calculation, `/tmp/seeing/checks.py`).** For the research report's inversion (950 hPa, 276 K, dθ/dz = 15.8 K/km, S = 0.004 s⁻¹, 800 m):

- L = 0.241;
- C<sub>n</sub>² = 2.17×10⁻¹⁶;
- layer seeing 0.44″.

These match the report (2.2×10⁻¹⁶, 0.43″).

**Unstable layers (dθ/dz < 0).** O&S do not discuss them. Haslebacher's |dθ/dz| treats them like stable layers.

- **Judgement:** keep |dθ/dz| so the free-atmosphere maths stays continuous.
- But tag such layers "convective" in the explanation.
- In the lowest layer, hand the regime decision to the ground module (§4), which treats unstable surface layers with W71's unstable branch.

### 3.3 Building layers from Windy levels

Concrete algorithm (judgement). For each time step t:

1. **Collect nodes.**
   - Each served level p in `header.availableLevels` with finite `gh`, `temp`, `wind` and `windDir` becomes a node.
   - Drop nodes with gh ≤ modelElevation + 2 m. These are levels below ground; Windy may extrapolate them **[U]**.
   - Also drop nodes where p > surface pressure.
2. **Add the surface node.**
   - T = `data.temperature` at h = 2 m above model ground.
   - Wind = `data.wind`/`windDir` at 10 m.
   - P = `data.pressure`/100.
   - Heights are relative to `header.modelElevation`: h = gh − modelElevation.
   - If T, wind or pressure is missing, the surface node is **missing**. The lowest layer then becomes "not computed", never filled with a default.
3. **Convert wind to components.** u = −w·sin φ, v = −w·cos φ.
   - The from/to convention does not affect shear, because a 180° flip applied to all levels cancels in Δu and Δv.
   - Windy's own helper `wind2obj([u, v])` exists (`T/client/utils.d.ts` L179) **[V-types]**. The core does its own conversion so it stays Windy-free.
4. **Compute each layer** between adjacent nodes a < b:
   - Δz = h<sub>b</sub> − h<sub>a</sub>. Skip if Δz < 5 m, and record why.
   - θ = T·(1000/P)<sup>0.286</sup>.
   - Γ<sub>θ</sub> = (θ<sub>b</sub> − θ<sub>a</sub>)/Δz.
   - S = √(Δu² + Δv²)/Δz. For the surface-to-first-level layer, use Δz<sub>wind</sub> = h<sub>b</sub> − 10 m for shear and Δz<sub>T</sub> = h<sub>b</sub> − 2 m for θ.
   - Midpoint values: T<sub>m</sub> = (T<sub>a</sub> + T<sub>b</sub>)/2, P<sub>m</sub> = √(P<sub>a</sub>P<sub>b</sub>), θ<sub>m</sub> = θ(T<sub>m</sub>, P<sub>m</sub>).
   - Ri<sub>m</sub> = (g/θ<sub>m</sub>)Γ<sub>θ</sub>/S² (used for explanation).
   - C<sub>n</sub>² from the chosen closure. J<sub>layer</sub> = C<sub>n</sub>²·Δz.
5. **Assign to groups** (§3.4), splitting a layer that crosses a group boundary in proportion to Δz.
6. **Track provenance per time step.**
   - Record the model and level set per time step, because `header.merged` can splice two models (`node-forecast-v3.d.ts` L201–226).
   - Steps after `mergedModelStartIndex` get their own resolution class and model label.

**Geopotential vs geometric height (own calculation):** below about 15 km the difference is under 0.3%, which is negligible next to the other uncertainties. Use `gh` directly.

**Closures on midpoint values** (P in hPa, T and θ in K, S in s⁻¹, Γ in K m⁻¹). Constants are from [R13][R15][R16]; I reproduced the worked examples in [R16 via the research report] numerically.

| Closure | C<sub>n</sub>² |
|---|---|
| O&S | as in §3.2, k<sub>eff</sub> = 6 m<sup>4/3</sup> |
| Dewan 1993 | 2.8·M²·0.1<sup>4/3</sup>·10<sup>Y</sup>, with M = 79×10⁻⁶·P/(T θ)·Γ<sub>θ</sub>. Y = 1.64 + 42.0·S in the troposphere; 0.50 + 50.0·S in the stratosphere. Gives 1.97×10⁻¹⁵ on the worked example (report: 2.0×10⁻¹⁵) |
| HMNSP99 | 2.8·M²·L0<sup>4/3</sup>, with log₁₀ L0<sup>4/3</sup> = log₁₀ 0.1<sup>4/3</sup> + 0.362 + 16.728·S − 192.347·dT/dz (troposphere). Gives 5.8×10⁻¹⁸ on the worked example (matches) |

The tropopause for the Dewan/HMNSP stratospheric branch is the lowest level above 500 hPa where the lapse rate stays below 2 K/km. This is a coarse WMO-style test; on 13 levels it is approximate (judgement).

### 3.4 Layer groups (explainability)

Judgement. The research report suggests ground, boundary layer, mid-troposphere and jet. Concrete boundaries:

| Group | Height range (above model ground) | Computed by |
|---|---|---|
| **G0 Ground** | observer aperture height z<sub>obs</sub> (setting, default 1.5 m) → 30 m | Ground module (§4) |
| **G1 Boundary layer** | 30 m → BL top (diagnosed: lowest level where bulk Ri from the surface exceeds 0.25, or the top of the surface-based inversion; clamped to 300–2000 m) | Closure on the profile, including the part of the surface-to-first-level layer above 30 m |
| **G2 Free troposphere** | BL top → 400 hPa height (~7 km) | Closure |
| **G3 Upper troposphere / jet** | 400 hPa → top level (150 hPa Windy, 140 hPa MLM) | Closure. Also drives τ0 |

**Why 30 m:**

- The Arctic and Dome C measurements put most night-time surface-layer turbulence within a few tens of metres [R57][R58].
- No NWP level resolves this range, so it is the ground module's territory.

The G0/G1 split avoids double counting: the closure's surface-to-first-level layer is integrated only above 30 m.

### 3.5 Integrated parameters and resolution-class calibration

**Formulas** (established, [R2][R4][R10]; anchors re-derived in `/tmp/seeing/checks.py`):

- J<sub>g</sub> = c<sub>res,g</sub> · Σ<sub>layers in g</sub> C<sub>n</sub>²Δz.
- J = Σ<sub>g</sub> J<sub>g</sub>.
- r0(500 nm, zenith) = (0.423·(2π/λ)²·J)<sup>−3/5</sup>.
- ε = 0.98 λ/r0.
- Group share = J<sub>g</sub>/J. This is identical to ε<sub>g</sub><sup>5/3</sup>/ε<sup>5/3</sup> [R8].
- τ0 = 0.314·r0/v<sub>eff</sub>, with v<sub>eff</sub> = (Σ J<sub>i</sub> V<sub>i</sub><sup>5/3</sup>/J)<sup>3/5</sup>. For G0, V comes from the log profile at 10 m.
- θ0 = 0.314·r0/h<sub>eff</sub>. Computed for completeness, not shown in the MVP.

Anchor checks:

- HV-5/7 gives r0 = 4.96 cm, ε = 2.04″ (the research report quotes r0 ≈ 5 cm [R37]).
- ε = 0.5″, 1″ and 2″ correspond to J = 2.15×10⁻¹³, 6.83×10⁻¹³ and 2.17×10⁻¹² m<sup>1/3</sup>.

**Resolution classes:**

- `R59` (MLM);
- `R13` (Windy set);
- `R19-OM` (Open-Meteo's 19 levels, used only in the hindcast harness);
- plus a high-resolution reference used only offline.

**Why one constant is not enough (own calculation, synthetic profile in `/tmp/seeing/checks.py`).** The profile has a 300 m surface inversion of +6 K, low-level shear from 2 to 8 m/s, and a 50 m/s jet at 10.5 km, run through O&S with k = 6:

| Sampling | J below 1 km | J above 1 km | Total ε |
|---|---|---|---|
| 50 m reference | 7.6×10⁻¹³ | 2.8×10⁻¹³ | 1.29″ |
| MLM 57 levels (no surface node) | 6.3×10⁻¹³ | 2.8×10⁻¹³ | 1.18″ |
| Windy 13 levels (no surface node) | **3.9×10⁻¹⁴** | 1.6×10⁻¹³ | 0.47″ |
| Windy 13 levels **+ surface node** | 6.8×10⁻¹³ | 1.6×10⁻¹³ | 1.13″ |

**Reading (judgement):**

- Coarse sampling under-reads the boundary layer and the free atmosphere by different factors.
- The surface node is essential.
- The synthetic inversion is linear, which flatters the surface-node case; real inversions are curved near the ground.
- So calibrate c<sub>res,g</sub> separately per group (G1–G3) and per class. G0 has its own module.
- Initial values come from spike S2. **Never show a calibrated factor as if it were physics:** the UI states the class ("13 levels: boundary-layer estimate is coarse").

### 3.6 Calibration from user logs (later scope, design now)

Judgement, following the research report §3.7:

- **Parameters:** log c<sub>G0</sub>, log c<sub>G1</sub>, log c<sub>G23</sub> (one shared factor for the free atmosphere), a Pickering offset δP and the eye factor f<sub>eye</sub>.
- **Priors:** N(0, 0.7²) on each log factor (about ×2 at 1σ). δP ~ N(0, 1).
- **Fit:** MAP by Gauss–Newton on the ordinal residual between logged and predicted Pickering. There are 3–5 parameters, so this runs in milliseconds in the browser.
- **Show a personal correction only after ≥ 10 logged nights.** Always show "uncalibrated" vs "calibrated (n = …)".

---

## 4. Ground layer and local terms

### 4.1 Ground-layer module (G0)

Inputs, all per time step:

- T2m, U10 and surface pressure from `data`;
- the lowest above-ground node (h<sub>1</sub>, T<sub>1</sub>, U<sub>1</sub>);
- the T2m trend over the previous 3 h;
- column cloud from `cloud-*`;
- settings: roughness z0 (from the site type: open grass 0.03, garden/suburban 0.3) and aperture height z<sub>obs</sub>.

**Step 1: regime from the bulk Richardson number.** Robust to coarse levels (judgement):

- Ri<sub>b</sub> = (g/θ̄)·(θ<sub>1</sub> − θ<sub>2m</sub>)·(h<sub>1</sub> − 2) / max(U<sub>1</sub>², 0.1).

| Regime | Condition (initial thresholds, to calibrate) | Expected ground seeing | Source |
|---|---|---|---|
| Convective | Ri<sub>b</sub> < 0 | Bad, decaying after sunset | Muztagh-ata: poor when Ri < 0 [R59] |
| Mechanically mixed (windy) | Ri<sub>b</sub> < 0.05 and U10 ≥ 5 m/s | Bad, worse with a stronger inversion | Maunakea: worse above ~5 m/s, poor above ~10 m/s [R20] |
| Stable, coupled | 0.05 ≤ Ri<sub>b</sub> < 0.25 | Moderate; scales with U10 and Δθ | W71 [R55] |
| Stable, decoupled | Ri<sub>b</sub> ≥ 0.25 (no Monin–Obukhov solution exists) | Usually good, **but** intermittent bursts are possible if U10 < 2.5 m/s | Inversion improves surface seeing [R59]; weak-wind bursts [R20] |

**Step 2: magnitude (coupled regimes).** Solve log-linear stable Monin–Obukhov for L:

- u* = κU10 / (ln(10/z0) + 5·10/L).
- θ* = κΔθ / (ln(z<sub>2</sub>/2) + 5(z<sub>2</sub> − 2)/L).
- L = u*²T/(κgθ*), with z<sub>2</sub> = min(h<sub>1</sub>, 100 m). Solved by bisection.
- The stable functions φ = 1 + 5ζ are the standard Businger–Dyer forms. *These are standard references cited from memory, not re-verified in this session: Businger et al. 1971; Dyer 1974.*
- Then W71 [R55] for stable conditions: C<sub>T</sub>²(z) = 4.9·θ*²·z<sup>−2/3</sup>·(1 + 2.2(z/L)<sup>2/3</sup>).
- This integrates in closed form (own algebra):

  > ∫<sub>z<sub>obs</sub></sub><sup>30 m</sup> C<sub>T</sub>² dz = 4.9·θ*²·[3(z<sub>b</sub><sup>1/3</sup> − z<sub>a</sub><sup>1/3</sup>) + 2.2·L<sup>−2/3</sup>(z<sub>b</sub> − z<sub>a</sub>)]

- Convert with the Gladstone factor (79×10⁻⁶P/T²)² [R14].
- Unstable conditions use W71's unstable branch, g(ζ) = 4.9(1 − 6.1ζ)<sup>−2/3</sup> [R55], with Businger–Dyer unstable functions.

**Step 3: output a range, not a point.**

- Run the solution with z<sub>2</sub> = h<sub>1</sub> and with z<sub>2</sub> = min(h<sub>1</sub>, 100 m).
- Also use z0 at half and double the setting.
- Report the min–max as the G0 range, carried through to an ε range and a Pickering range.

**Sanity numbers (own calculation, `/tmp/seeing/ground.py`).** Ground seeing from 1.5 to 30 m, z0 = 0.05 m, z<sub>2</sub> = 100 m:

| U10 \ ΔT (2 m → 100 m) | 0.5 K | 2 K | 4 K | 8 K |
|---|---|---|---|---|
| 0.5 m/s | decoupled | decoupled | decoupled | decoupled |
| 1 m/s | 0.09″ | 0.09″ | 0.03″ | decoupled |
| 2 m/s | 0.23″ | 0.36″ | 0.45″ | 0.51″ |
| 3 m/s | 0.36″ | 0.58″ | 0.80″ | 1.09″ |
| 5 m/s | 0.54″ | 0.96″ | 1.40″ | 2.09″ |
| 8 m/s | 0.73″ | 1.38″ | 2.12″ | 3.36″ |

**Reading (judgement):**

- The pattern matches the literature qualitatively: calm plus inversion is good, wind plus inversion is bad.
- The magnitudes are plausible for lowland sites, but **unvalidated**.
- W71 on real data reached only r ≈ 0.3 [R55]. Spike S3 checks the regime classification against Cabauw before we trust the magnitudes.

### 4.2 Surface cooling signal

- dT2m/dt over the previous 3 h is shown as an explanation driver: "air cooling 1.5 K/h: inversion building".
- It feeds the mirror term.
- **Judgement:** do not add it as a separate C<sub>n</sub>² term. Its effect is already in Δθ. Rahill uses it as an input [R44], but its weights are unpublished.

### 4.3 Mirror cool-down (instrument term, shown separately)

**Model:** Adler/Greer [R62] (established): ΔT<sub>n</sub> = ΔT₀(1 − z)<sup>N</sup> per minute, with z ≈ 0.0045(V + 3)/thickness, V in ft/s and thickness in inches.

- I implement it as a first-order lag: dT<sub>m</sub>/dt = −(T<sub>m</sub> − T<sub>air</sub>)/τ, with τ = −1/ln(1 − z).
- It is integrated in 5-minute steps along the forecast T2m curve.
- It starts from the indoor storage temperature (setting) at the set-up time (setting).
- **Check:** with a 1.35″ mirror and no fan, the formula gives z = 0.010, matching Adler's measured value. His measured 0.030 with a side fan implies V ≈ 6 ft/s.

**Outputs (own calculation, `/tmp/seeing/mirror.py`):**

| Mirror | τ | Time to go from 8 K to 0.8 K | Steady lag at 0.5 / 1 / 2 K/h of air cooling |
|---|---|---|---|
| 25 mm, no fan | 72 min | 167 min | 0.6 / 1.2 / 2.4 K |
| 38 mm, no fan | 110 min | 254 min | 0.9 / 1.8 / 3.7 K |
| 38 mm, fan | 36 min | 84 min | 0.3 / 0.6 / 1.2 K |
| 50 mm, no fan | 145 min | 335 min | 1.2 / 2.4 / 4.8 K |

**Thresholds [R62]:**

- without a fan, images degrade above about 0.8 K;
- a fan blowing across the mirror tolerates up to about 5.6 K.

**Display:**

- "ready at HH:MM";
- "mirror will lag the air all night by about X K".

Do not convert to arcseconds: the CFHT coefficient [R60] is for a 3.6 m telescope. This is the research report's "the air is fine, your mirror isn't".

**Default thickness by aperture (judgement, setting):** 305 mm → 38 mm (1.5″), with the user able to change it.

### 4.4 Dew/frost, scope shake, fog and inversion cloud

All judgement, with priors to calibrate:

- **Dew/frost on optics:**
  - Estimate optic temperature as T<sub>opt</sub> = T2m − ΔT<sub>rad</sub>, with ΔT<sub>rad</sub> = 2 K × (1 − total cloud fraction) × wind factor (1 at < 2 m/s, falling to 0.3 at ≥ 5 m/s).
  - Risk if T<sub>opt</sub> ≤ Td2m + 0.5 K; frost if also T<sub>opt</sub> ≤ 0 °C.
  - I found no source for ΔT<sub>rad</sub>. It is a prior.
- **Scope shake:**
  - Wind at aperture height U(z<sub>obs</sub>) = U10·ln(z<sub>obs</sub>/z0)/ln(10/z0). That is 0.64·U10 at 1.5 m for z0 = 0.05.
  - Use the gust ratio from `windGust`/`wind`.
  - Flag above 5 m/s gusts at aperture height (to calibrate).
- **Fog / inversion stratus:**
  - Use `cloud-*` on levels with h < BL top, plus `cloudBase`.
  - Flag "fog risk" when T2m − Td2m < 1 K, U10 < 3 m/s and the lowest node's cloud is above 50%.
  - Flag "cloud trapped under inversion" when cloud above 50% sits within 200 m below the diagnosed inversion top.
  - This fixes the existing plugin's 850 hPa-only cloud estimate (its bug 3).

---

## 5. Visual outputs

### 5.1 Chain

From the research report §2.2 and §6 (established formulas; mapping constants are the report's hypothesis):

1. ε<sub>500,zenith</sub> and r0<sub>500</sub> from J (§3.5).
2. r0<sub>550</sub> = r0<sub>500</sub>·(550/500)<sup>6/5</sup> = 1.121·r0<sub>500</sub>. ε<sub>550</sub> = 0.981·ε<sub>500</sub> [R1].
3. **Altitude:** r0(alt) = r0<sub>zen</sub>·X<sup>−3/5</sup> and ε(alt) = ε<sub>zen</sub>·X<sup>3/5</sup> [R3][R10]. X is the refraction-corrected airmass.
   - Use Kasten & Young (1989): X = 1/(cos z + 0.50572·(96.07995° − z)<sup>−1.6364</sup>).
   - *Standard formula cited from memory, not re-verified in this session.*
   - Own check of factors: 60° → 1.09, 45° → 1.23, 30° → 1.52, 20° → 1.90, 15° → 2.25, matching the report.
4. D/r0(alt) for the user's aperture D. For 305 mm (own calculation, matches the report): 0.5″ → 1.35, 1″ → 2.69, 1.5″ → 4.04, 2″ → 5.38, 3″ → 8.07.
5. **Pickering estimate.**
   - Monotone piecewise-linear interpolation in ln(D/r0) through the research report's hypothesis table: P10 ≤ 1, P9 1.2, P8 1.5, P7 2, P6 2.5, P5 3, P4 5, P3 8.
   - Plus the calibration offset δP.
   - Output an integer plus a range, from the G0 range and the model spread.
6. **Magnification ceiling.** M<sub>max</sub> = min(2·D<sub>mm</sub>, K/ε<sub>eff</sub>(alt)).
   - K = 275″ (midpoint of the report's 250–300″) and ε<sub>eff</sub> = f<sub>eye</sub>·ε<sub>550</sub>(alt).
   - Defaults are f<sub>eye</sub> = 1 and K = 275, both calibration parameters.
   - Round down to a practical eyepiece-friendly value only in the UI.
7. **τ0 indicator.** "Fast boiling / twinkling" when τ0 < 3 ms (judgement threshold).
   - τ0 is where jet wind genuinely matters [R39][R40].

### 5.2 Ephemerides in the browser

| Library | Licence | Size | Coverage | Verdict |
|---|---|---|---|---|
| **astronomy-engine** 2.1.19 | MIT (npm metadata) | Own measurement: a bundle importing Equator, Horizon, Observer, Body, Illumination, SearchRiseSet and SearchAltitude is **57 KB minified, 25 KB gzipped** (esbuild) | Sun, Moon, planets, topocentric alt/az with refraction (`"normal"` = Meeus), illumination, rise/set, altitude searches (twilight) | **Recommended.** One dependency covers everything. Tested in `/tmp/eph/t.mjs` for Zwevegem on 2026-12-05 21:00 UTC |
| suncalc 2.1.4 | BSD-2 in 1.x; the 2.x npm metadata shows no licence field (check) | 60 KB unpacked | Sun and Moon only | Not needed if astronomy-engine is used |
| astronomia 4.3.1 | MIT | 19 MB unpacked (VSOP87 data) | Meeus, full | Too heavy |
| ephemeris 3.2.1 | GPL-3.0 | 0.5 MB | Moshier | Licence incompatible with a permissive plugin |

The plugin template's rollup config bundles npm dependencies (`@rollup/plugin-node-resolve` + `commonjs`; `@windy/*` kept external), and the existing plugin bundles `suncalc` the same way [V-doc: template `rollup.config.js`; existing `src/plugin.svelte` L809].

**The night window:**

- astronomical twilight: Sun at −18° (`SearchAltitude`);
- nautical twilight: Sun at −12°;
- the Moon's altitude and illuminated fraction for each hour.

### 5.3 Best window

Judgement. For each hour in the forecast night and each target class:

- **Planets/Moon:** usable if total cloud < 30% and the target's altitude is above 15°. Score = predicted Pickering at the target's altitude.
- **Double stars:** zenith and 45° Pickering.
- **Deep sky:** within astronomical darkness, Moon down or below 10% illumination, low cloud. Seeing is secondary.
- **Best window:** the longest contiguous run within one Pickering step of the night's maximum. It is highlighted in the timeline.

---

## 6. Architecture

### 6.1 Module layout

```
src/
  core/                 # PURE TypeScript. No @windy/*, no svelte, no DOM. ESLint no-restricted-imports enforces it.
    units.ts            # branded types: Kelvin, Hectopascal, MetresPerSecond, Metres, Arcsec (stops the existing plugin's km/h–m/s bug)
    value.ts            # Value<T> | Missing (below)
    thermo.ts           # theta, Gladstone factor, uv from speed/dir, airmass
    profile.ts          # nodes → layers (§3.3), below-ground filtering, provenance, resolution class
    closures/           # osbornSarazin.ts, dewan93.ts, hmnsp99.ts (common interface)
    groundLayer.ts      # bulk Ri, regime, MO solver, W71 integral, range
    integrate.ts        # groups, J, r0, ε, τ0, θ0
    calibration.ts      # constants per resolution class & group; user-log MAP fit
    visual.ts           # λ scaling, altitude scaling, D/r0, Pickering, M_max
    instrument.ts       # mirror lag, dew/frost, shake
    clouds.ts           # cloud bands, fog / inversion stratus flags
    ephemeris.ts        # thin wrapper over astronomy-engine (pure)
    explain.ts          # Driver records → template keys + params
    night.ts            # orchestrates NightForecast for one model
  adapters/
    windy/              # @windy/fetch calls, runtime validation, mapping to core types, cache/abort, merged-model split
    node/               # used only by tools/: open-meteo, radiosonde (UWyo/IGRA/KNMI), cabauw, calern
  ui/                   # Svelte 4 components (timeline, layer breakdown, settings, per-target view)
  plugin.svelte, pluginConfig.ts
tools/hindcast/         # Node CLI (tsx) reusing src/core
test/                   # vitest unit/golden/property tests; fixtures/ (public: synthetic + open data; private: gitignored Windy captures)
```

### 6.2 Key types

Sketch:

```ts
type Missing = { kind: 'missing'; field: string; reason: 'notServed' | 'nonFinite' | 'belowGround' | 'notApplicable' | 'userSetting' };
type Ok<T> = { kind: 'ok'; value: T; source: Provenance };
type Value<T> = Ok<T> | Missing;
interface Provenance { model: string; levelSet: 'R13' | 'R59' | 'R19-OM' | 'hires'; refTime?: string; derived?: string }

interface Node { p: Hectopascal; h: Metres; T: Kelvin; u: MetresPerSecond; v: MetresPerSecond; rh?: number; Td?: Kelvin; cloud?: number }
interface ProfileAtTime { ts: number; surface: Value<SurfaceNode>; nodes: Node[]; dropped: { level: string; reason: Missing['reason'] }[]; provenance: Provenance }

interface LayerContribution { zBottom: Metres; zTop: Metres; J: number; cn2: number; Ri: number; S: number; dThetaDz: number; flags: ('convective' | 'thinSkipped' | 'jetUnderResolved')[] }
interface GroupResult { group: 'G0' | 'G1' | 'G2' | 'G3'; J: Value<{ lo: number; mid: number; hi: number }>; share?: number; layers: LayerContribution[]; drivers: Driver[] }
interface Driver { kind: 'shear' | 'inversion' | 'surfaceWind' | 'cooling' | 'jet' | 'convective' | 'decoupled' | 'lowResolution' | 'missingInput'; zRange?: [Metres, Metres]; magnitude: number; textKey: string; params: Record<string, number | string> }

interface HourForecast {
  ts: number;
  seeing: Value<{ epsZenith500: Range; r0Zenith550: Range; tau0: number }>;
  groups: GroupResult[];
  regime: Value<'convective' | 'mixed' | 'stableCoupled' | 'decoupled'>;
  clouds: Value<CloudBands>; flags: string[];
  instrument: { mirrorLagK: Value<number>; dew: Value<'none' | 'risk' | 'frost'>; shake: Value<boolean> };
}
interface NightForecast { model: string; resolution: Provenance['levelSet']; hours: HourForecast[]; window?: [number, number] }
// Per-target view is derived in the UI layer from HourForecast + ephemeris + Settings (aperture, eye factor).
```

**Rules:**

- A `Missing` input propagates. If the surface node is missing, G0 is `Missing` and the total is shown as "partial: ground layer not computed (no 2 m temperature from <model>)". It is never a number computed from a default.
- Group totals carry `lo/mid/hi`. Only G0 has a real range in the MVP; G1–G3 get a range later from the multi-model spread.
- Every `Driver` is produced in the core with numeric parameters. The UI only renders `textKey` templates, which keeps translations out of the core.
  - Example: "A 6 K inversion at 0–400 m with 2 m/s shear adds ~0.4″".
- Explanation ranking: sort drivers by contribution to J. Show the top 2 in the hour summary, and all of them in the layer view.

### 6.3 Windy adapter responsibilities

- **Inputs:** `pickerLocation`, `product` and `timestamp` from the store (§2.3); picker events `pickerOpened`/`pickerMoved`/`pickerClosed` (`T/client/picker.d.ts` L6–13) **[V-types]**. Debounce by 500 ms.
- **Model choice:** Map the selected `product` to a point product that serves soundings. Use the S1 matrix; fallback order (judgement): `ecmwf` → `icon` → `gfs`. **Always tell the user which model was used.**
- **One call per model:** `{header, sounding, debug}` with `step` 1 (fall back to 3), and `days` up to `header.daysAvail`. Abort the previous call on a new location.
- **Validation:**
  - Verify every per-level series has the same length as `ts`.
  - Map non-finite values to `Missing('nonFinite')`.
  - Check units by range: K between 150 and 340, wind between 0 and 150 m/s.
  - Record `header.model`, `availableLevels`, `refTime` and `merged`.
- **Elevation:** if |`header.elevation` − `header.modelElevation`| > 100 m, raise the flag "model terrain differs from your site by X m".
- **CAMS:** a second call, only when the transparency feature is on (later scope).
- **Run updates:** check `getReftimeIso(model)` on open and every 30 minutes; refetch only on change.
- **Persistence:**
  - Settings live in `localStorage`. That fits the spec's non-goal of having no backend.
  - Optionally, the observing log can sync through Windy plugin storage for logged-in users [V-doc, §2.2]. This is a spec decision: it is Windy's storage, not ours.

### 6.4 Build, test, CI

- **Base:** start from `windy-plugin-template` 5.1.0. Its toolchain is rollup + rollup-plugin-svelte + swc + svelte-preprocess/less + `@windycom/plugin-devtools`; Svelte is ^4.2.9 per the devtools `package.json` [V-doc/V-types]. Keep its `npm start` / dev-mode flow unchanged.
- **Additions (judgement):**
  - `vitest` for `src/core` and the adapters' mapping functions. Vitest transpiles TypeScript itself, so the rollup config is untouched.
  - `fast-check` for property tests.
  - `tsx` for `tools/hindcast`.
  - `svelte-check` and `tsc --noEmit` in CI.
  - ESLint `no-restricted-imports` banning `@windy/*`, `svelte` and DOM globals inside `src/core`.
- **CI (GitHub Actions):** lint → typecheck → test → build. Fail the build if `dist/plugin.min.js` exceeds 1 MB; unofficial publishing failures were reported above about 2.7 MB [U].
- **Test categories:**
  1. **Golden numbers** from the literature and §3–5:
     - HV-5/7 r0 4.96 cm;
     - J for 0.5/1/2″;
     - the O&S inversion at 2.17×10⁻¹⁶ and 0.44″;
     - the Dewan and HMNSP99 worked values;
     - the altitude factors;
     - the D/r0 table;
     - the Adler z for a 1.35″ mirror = 0.010.
  2. **Property tests:**
     - C<sub>n</sub>² ≥ 0;
     - O&S is monotone in S and in |Γθ|;
     - group shares sum to 1;
     - ε scales as X<sup>3/5</sup>;
     - unit brands cannot be mixed (compile-time).
  3. **Missing-input tests:** every required field removed in turn produces `Missing` with the right reason. No test may observe a silent default.
  4. **Adapter contract tests** against private, gitignored captured Windy JSON from S1, plus a public synthetic fixture with the same shape.
  5. **Regression tests** for the existing plugin's bugs: units, surface keys, 850-only cloud.

---

## 7. Validation strategy

### 7.1 Datasets usable without our own instruments

| Dataset | What it tests | Access (verified where stated) | Notes |
|---|---|---|---|
| **User's observing log** (Pickering, time, target, altitude, magnification, mirror state) | End-to-end skill, calibration | In plugin, from day one (§9) | The only lowland truth. Subjective |
| **High-resolution radiosondes**: De Bilt 06260 (KNMI), Uccle 06447 (ozonesondes, 3×/week), Beauvechain 06458 (daily around midnight), Lindenberg (GRUAN), Trappes 07145 | Resolution transfer (S2), closure behaviour in real inversions, BL-top diagnosis | Belgian schedule: Beauvechain daily around midnight, Uccle three times a week with ozonesondes [V-doc: meteo.be "Radio soundings in Belgium"]. De Bilt runs twice daily per a KNMI brochure title [search result only]. UWyo text archive and IGRA2 coverage of each WMO id **[U]**; the shell could not reach them | UWyo gives mandatory and significant levels only; full resolution needs BUFR (KNMI data platform, GRUAN) **[U]** |
| **Cabauw 200 m mast** (validated 10-min profiles of wind, temperature, dew point and visibility since 2000) and **surface fluxes** (sensible heat, momentum, …, 10 min) | Ground module: regime classification and bulk u*/θ* vs observed fluxes; observed near-surface Δθ vs model | KNMI data platform; profiles CC BY 4.0, open [V-doc: dataset `cesar_tower_meteo_lb1_t10`]. Flux files via the open-data API, which needs a free API key [V-doc: `cesar_surface_flux_lc1_t10`] | About 150 km from Zwevegem, flat lowland: the best available analogue |
| **Calern CATS** (GDIMM seeing since 2015; PML profiler) | Profile closures and calibration at a continental European site (about 1270 m) | Public GDIMM archive and query form [V-doc: astep.oca.eu CATS page] | Better analogue than Paranal, but still elevated |
| **ESO Paranal ambient archive** (MASS-DIMM, Stereo-SCIDAR) | Reproduce O&S at Paranal with our code and Open-Meteo/ECMWF inputs: a regression test of the implementation | Public query forms [V-doc: archive.eso.org ambient conditions] | Sanity check against published r = 0.30 / 0.64 [R13] |
| **ING RoboDIMM La Palma** | Additional DIMM | Only data before 6 Dec 2007 is public [V-doc: ing.iac.es] | Low priority |
| **Open-Meteo historical forecast / previous-runs API** (ECMWF IFS, ICON-EU/D2, AROME, UKV; 19 pressure levels with geopotential, plus PBL height) | Hindcast inputs that mimic what Windy serves; Day-1/Day-2 lead times | [V-doc: open-meteo.com docs] — ECMWF IFS 0.25° from 2024-02-03; ICON from 2022-11-24; UKV from 2022-03-01 | Not Windy data, so no terms conflict. To emulate Windy's 13 levels, drop 975 and 250 hPa. Licence: non-commercial free tier **[U]** exact terms |
| **Published test cases**: O&S inversion, Dewan/HMNSP99 examples, HV-5/7 | Unit tests | Research report | Already reproduced (§3) |

### 7.2 Metrics

Judgement, following [R43][R51]:

- **Primary (spec):** the share of logged nights with |predicted − logged Pickering| ≤ 1.
- **Ordinal skill:**
  - Gerrity skill score on 4 classes (≤ P3, P4–5, P6–7, ≥ P8);
  - Spearman ρ of night-to-night ranking;
  - MAE in Pickering steps;
  - bias.
- **Probabilistic (once ranges or spread exist):** ranked probability skill score vs climatology.
- **Baselines (must be beaten, and always reported):**
  - climatology (the user's median Pickering, by season once n allows);
  - persistence (last logged night);
  - **surface-wind-only** (it beat a 4-level model at Paranal [R43]);
  - **jet-only** (the existing plugin's method);
  - HV-5/7 constant.
- **Physics-level metrics (S2/S3):**
  - log₁₀ ratio of J per group, at coarse vs reference resolution (median and IQR);
  - regime hit rate vs Cabauw observed z/L classes;
  - correlation of bulk u* and θ* vs observed fluxes.
- **Sample size (own calculation, Fisher-z, α = 0.05, power 0.8):** detecting Spearman ρ = 0.2 / 0.3 / 0.4 / 0.5 needs about 194 / 85 / 47 / 29 nights. **Expect at least one observing season before any claim of skill.** Say so in the UI and README.

### 7.3 Hindcast harness design

- **CLI:** `tools/hindcast` (Node, tsx) imports `src/core` unchanged.
- **Input adapters** (`src/adapters/node`): Open-Meteo, radiosonde text/BUFR, Cabauw NetCDF, Calern CSV, observing-log JSON (exported from the plugin). All map to the same `ProfileAtTime`.
- **Cases** are a YAML list of (site, night, truth source). Examples:
  - "Zwevegem 2026-12-05, user log";
  - "Calern 2025-01..03, GDIMM";
  - "De Bilt 00 UTC soundings, winter 2025/26, pseudo-truth".
- **Each run:**
  - is evaluated with each closure × resolution class × lead time;
  - writes CSV (per hour: group J, ε, D/r0, Pickering, regime) and a Markdown scorecard with baselines.
- **Golden case:**
  - The reference night of 5 Dec 2026 is still in the future as of this writing.
  - Capture Windy's response for it during S1 (private fixture).
  - Capture Open-Meteo Day-1 data for the same night (public fixture).
  - Compare both to the user's log of that night.
- **Determinism:** pin the Open-Meteo responses as cached files so scorecards are reproducible.

---

## 8. Risks and spikes

Ordered by risk × cost to resolve.

| # | Risk | Why it matters | Spike (cheap experiment) | Exit criterion |
|---|---|---|---|---|
| **S1** | **Data access:** which products serve `sounding` to a third-party plugin; which serve MLM; whether ECMWF values are real; whether free users get them; step 1 h vs 3 h; whether surface keys exist; null patterns | The whole method depends on it. The research report's "prefer MLM" may mean another model. ECMWF has a documented historical restriction | A throwaway dev-mode plugin, about 1 day. For 3 locations (Zwevegem, Paris, Munich) × every `pointProducts` entry × step 1 and 3 × {logged out, free, Premium if available}, call `getPointForecastData(..., {header, sounding, debug})`. Log **metadata only**: keys present, `availableLevels`, `header.model`, `daysAvail`, `refTime`, `merged`, `ts` length and spacing, null counts. Cross-check one ECMWF profile against Windy's own sounding view | A matrix committed to `docs/research/data-access-matrix.md`. At least one model with real per-level data for free users at our site; otherwise re-scope |
| **S2** | **Resolution transfer:** the 13-level and MLM factors c<sub>res,g</sub> are unknown; they could be unstable (large scatter) | Without them, absolute values on 13 levels are meaningless (§3.5) | About 2 days. Take 50–100 winter night soundings (De Bilt / Lindenberg high-res). Smooth to ~100 m as a "137-level-like" reference; resample to the R59 and R13 level sets plus a surface node; compute J per group with O&S | Median and IQR of log₁₀(J<sub>ref</sub>/J<sub>res</sub>) per group. If the IQR exceeds 0.5 (×3) for G1 at R13, show G1 on 13 levels as qualitative only |
| **S3** | **Ground-layer skill may be near zero** | It dominates calm winter nights at lowland sites (research report §2.3, §4) | About 2–3 days. One winter at Cabauw: Open-Meteo ICON-EU/ECMWF Day-1 inputs → our regime and u*/θ*. Compare with observed fluxes and mast Δθ (2→40→200 m) | Regime hit rate ≥ 60% (vs ~25% for 4 random classes) and a monotone relation of predicted vs observed C<sub>T</sub>². Otherwise G0 shows the regime only, with a wide range |
| **S4** | **Closure choice in inversions** (a factor of ~30 between closures, research report §3.3) | It decides the reference-night answer | About 2 days after S2. Run O&S, Dewan, HMNSP99 and an Ri-suppressed O&S variant over (a) the S2 soundings (distribution of inversion-layer J) and (b) 2–3 months of Calern GDIMM nights with Open-Meteo inputs (rank correlation vs GDIMM) | Pick the default by Calern ρ and plausibility on soundings. Keep the others switchable in the harness |
| **S5** | **Pickering mapping and eye factor** are hypotheses | The visible output | Ongoing. A structured log protocol: same planet or double, fixed magnifications, Pickering plus "max useful magnification". 10 nights before the first fit | δP and f<sub>eye</sub> posterior width; ±1-step agreement rate |
| **S6** | **API drift:** the v3 include and MLM are undocumented internals | Silent breakage, like the existing plugin's deprecated endpoint | Built into the adapter: runtime shape checks raise a visible "data format changed" state, plus contract tests on S1 captures | — |
| **S7** | **Terms of use** for storing derived data and for open-source fixtures | Publication risk | Ask in Windy's plugin-developer Slack, with the S1 findings and the storage design | Written staff answer |
| **S8** | **Mobile/rhpane layout and bundle size** | Usability | Prototype the timeline in `rhpane` and `fullscreen` with dummy data | Usable at 360 px wide. Bundle under 1 MB |

**Top 3 risks:** S1 (data access, especially ECMWF and MLM for free users), S3 (ground-layer skill), S2+S4 (calibration and closure on coarse levels).

---

## 9. MVP issue breakdown

Ordered. "Dep" lists blocking issues. Sizes: S ≈ 1 day, M ≈ 2–4 days, L ≈ 1 week.

1. **Spike S1: Windy data-access matrix** (M)
   - **Goal:** settle §2's [U] items.
   - **AC:**
     - matrix document as in §8;
     - private fixtures captured (gitignored) for ECMWF plus one local model at Zwevegem;
     - the MLM question answered;
     - the free vs Premium step and range documented.
   - **Dep:** none.
2. **Scaffold repo from windy-plugin-template 5.1.0 + core boundary + CI** (S)
   - **AC:**
     - `npm start` loads in developer mode;
     - vitest runs;
     - ESLint blocks `@windy/*` in `src/core`;
     - GitHub Actions run lint, typecheck, test and build with the bundle-size gate;
     - unique plugin name chosen (spec §10 open question).
   - **Dep:** none.
3. **Core types, units and `Value`/`Missing`** (S)
   - **AC:**
     - branded units;
     - `Provenance`;
     - tests proving that mixing units fails to compile and that `Missing` propagates.
   - **Dep:** 2.
4. **Profile builder** (M)
   - **AC:**
     - nodes from levels plus the surface node;
     - below-ground filtering;
     - u/v conversion;
     - midpoint layer properties;
     - merged-model split;
     - resolution class;
     - tests on synthetic and fixture-shaped data.
   - **Dep:** 3, informed by 1.
5. **Closures: O&S (default), Dewan, HMNSP99** (S)
   - **AC:**
     - division-free O&S;
     - golden numbers from §3 pass;
     - property tests pass.
   - **Dep:** 4.
6. **Integration and optics** (S)
   - **AC:**
     - groups G1–G3;
     - J, r0, ε, τ0;
     - λ scaling;
     - HV-5/7 and J anchors pass.
   - **Dep:** 5.
7. **Spike S2: resolution transfer** (M)
   - **AC:**
     - c<sub>res,g</sub> table with IQR committed to `calibration.ts` with provenance;
     - the decision rule on "qualitative only" applied.
   - **Dep:** 6, plus the node radiosonde adapter (part of this issue).
8. **Spike S3: Cabauw ground-layer check** (M)
   - **AC:** regime hit rate and flux comparison reported; G0 output mode decided (range vs regime-only).
   - **Dep:** 9a below (the solver can be built inside the spike).
9. **Ground-layer module** (M)
   - **AC:**
     - bulk Ri regime;
     - Monin–Obukhov solver;
     - W71 closed-form integral;
     - lo/mid/hi range;
     - decoupled and convective handling;
     - the §4.1 table reproduced in tests.
   - **Dep:** 4. Final thresholds come from 8.
10. **Windy adapter** (M)
    - **AC:**
      - picker/product/timestamp wiring;
      - debounce and abort;
      - model fallback per the S1 matrix;
      - runtime validation;
      - elevation flag;
      - no polling;
      - contract tests on S1 captures.
    - **Dep:** 1, 4.
11. **Clouds by layer, cloud base, fog and inversion-stratus flags** (S)
    - **AC:**
      - low/mid/high from `cloud-*` by height;
      - flags as in §4.4;
      - test where cloud at 925–950 hPa under an inversion is flagged (existing bug 3).
    - **Dep:** 4.
12. **Ephemerides and night window** (S)
    - **AC:**
      - astronomy-engine wrapper;
      - twilight times;
      - Moon and planet alt/az per hour;
      - airmass;
      - tests against published almanac values for one date.
    - **Dep:** 2.
13. **Visual translation** (S)
    - **AC:**
      - D/r0, Pickering interpolation, M<sub>max</sub>, altitude scaling;
      - all constants in one calibratable parameter object;
      - §5 tables reproduced.
    - **Dep:** 6, 12.
14. **Instrument terms: mirror lag, dew/frost, scope shake** (S)
    - **AC:**
      - Adler model with settings;
      - "ready at" time and steady lag;
      - §4.3 table reproduced.
    - **Dep:** 3.
15. **Explanation engine** (S)
    - **AC:**
      - drivers ranked by J contribution;
      - template keys with parameters;
      - every hour shows its top 2 drivers;
      - missing inputs appear as drivers.
    - **Dep:** 6, 9, 11, 14.
16. **UI: night timeline, layer breakdown, settings** (L)
    - **AC:**
      - hourly row with cloud bands, Pickering (range), M<sub>max</sub>, regime icon and best window;
      - layer view with group shares and drivers;
      - settings: aperture, focal length, mirror thickness, fan, site type/z0, aperture height, home site;
      - resolution class and model always visible;
      - works in `rhpane` and mobile `fullscreen`.
    - **Dep:** 10, 13, 15.
17. **Minimal observing log** (S–M; *pulled forward from "Later" — judgement, because validation needs logs from day one*)
    - **AC:**
      - one-tap log: Pickering, target, magnification, mirror state, notes;
      - it stores our derived forecast snapshot (not raw Windy data);
      - localStorage, with an optional Windy plugin-storage sync behind a setting;
      - JSON export for the harness.
    - **Dep:** 16.
18. **Hindcast harness and scorecard** (M)
    - **AC:**
      - CLI as in §7.3;
      - baselines (climatology, persistence, surface-wind, jet-only, HV);
      - metrics as in §7.2;
      - reproducible from cached inputs.
    - **Dep:** 6, 9, 13. Uses 7 and 8 outputs.
19. **Spike S4: closure selection on Calern and soundings** (M)
    - **AC:** default closure chosen with evidence in a short report; the alternatives remain switchable.
    - **Dep:** 7, 18.
20. **Private beta release** (S)
    - **AC:**
      - published as private;
      - README states the method, the unvalidated status and the sample-size expectation;
      - Terms answer from S7 recorded.
    - **Dep:** 16, 17, S7.

**Later** (spec): multi-model agreement (re-run the core per model; spread as the uncertainty), transparency/limiting magnitude (AOD route from §2.5), per-user calibration fit (§3.6), multi-night overview.

---

## 10. References

### Windy API and tooling (primary sources for API claims)

Type definitions. `@windycom/plugin-devtools` 3.0.5 is the latest per `npm view` (published 2026-10-05). Root is `/home/claude/src/windy-plugin-astronomy-seeing/node_modules/@windycom/plugin-devtools/types/`:

- `node-forecast-v3.d.ts`:
  - L62–76 Windy levels;
  - L78–138 MLM levels;
  - L145–155 debug;
  - L160–237 header;
  - L259–319 `DataHash2`;
  - L348–391 `AirQDataHash2`;
  - L396–416 meteogram;
  - L421–436 airgram;
  - L438–449 sounding;
  - L535–553 payload;
  - L588–668 `WeatherNow`;
  - L713–721 include.
- `client/fetchForecastHosts.d.ts`: L14–36 options; L37 `getReftimeIso`; L49 `getPointForecastData`; L70 `loadForecastArchive`.
- `client/fetch.d.ts`: L25–33 deprecated `getMeteogramForecastData`; L64 `getObservationsUrl`; L86 `getElevation`.
- `client/rootScope.d.ts`:
  - L38 map levels;
  - L46 overlays;
  - L50–95 product lists;
  - L70 `DEFAULT_POINT_PRODUCT`;
  - L74 air-quality products;
  - L199 radiosonde POI;
  - L226–238 forecast-length constants.
- `client/d.ts.files/http.d.ts`: L11–62 `HttpOptions`; L67–87 `HttpPayload`.
- `client/d.ts.files/dataSpecifications.d.ts`: L233 `timestamp`; L250 `product`; L768 `pickerLocation`.
- `client/picker.d.ts`: L6–13 events.
- `client/interpolator.d.ts`: L12.
- `client/utils.d.ts`: L179 `wind2obj`.
- `client/subscription.d.ts`: L28 `hasAny`.
- `client/user.d.ts`: L18 `isLoggedIn`.
- `interfaces.d.ts`: L370–402 `Celestial`; L1231–1351 `ExternalPluginConfig`.
- `types.d.ts`: L50 `NumValue`.
- `../package.json`: svelte ^4.2.9.

Template, docs and community:

- Windy plugin template v5.1.0 (cloned 2026-12-01, commit b4c42e3): README; `examples/06-foehn-chart/Chart.svelte`; `examples/08-plugin-storage/README.md`. https://github.com/windycom/windy-plugin-template
- Windy plugin docs (not fetchable from this session): https://docs.windy-plugins.com
- Community, missing cloud layers and AOD in getPointForecastData (2026): https://community.windy.com/topic/43487/missing-cloud-layers-and-aod-data-in-getpointforecastdata
- Community, 1 h steps with getMeteogramForecastData (2024): https://community.windy.com/topic/37461/1-hour-resolution-with-getmeteogramforecastdata
- Community, ECMWF data and plugins (2019): https://community.windy.com/topic/8471/only-official-windy-plugins-can-have-ecmwf-data ; https://community.windy.com/topic/8416/ecmwf-data-are-not-available-through-plugings
- Community, reusing data from plugins and the terms (2024): https://community.windy.com/topic/36116/please-clarify-downloading-reusing-data-from-plugins-and-windy-terms-conditions
- Community, plugin technical limits question (2026): https://community.windy.com/topic/44557/technical-limits-lightning-data-and-feedback-on-plugin-skill-document/
- Community, Premium features: https://community.windy.com/topic/23730/be-one-step-ahead-with-the-advanced-features-of-windy-premium-en
- Community, making a plugin (template, docs, Slack): https://community.windy.com/topic/32547/improve-windy-com-and-make-your-own-windy-plugin
- Windy Point Forecast API docs (a separate paid product; used only as a hint of parameter names and levels): https://api.windy.com/point-forecast/docs
- ECMWF open data from 1 Oct 2025, CC BY 4.0: https://sciencebusiness.net/network-updates/ecmwf-makes-its-entire-real-time-catalogue-open-all

### Method sources

- Research report references [R1]–[R72]: see `seeing-forecasting-state-of-the-art.md` §9. Used here:
  - [R1] Tokovinin 2002; [R2] Vázquez Ramió; [R3] Davies & Kasper; [R4] Perera et al.; [R8] Abahamid et al.; [R10] Petrovich;
  - [R13] Osborn & Sarazin 2018 (equations verified at https://ar5iv.arxiv.org/html/1809.08005);
  - [R14] Ye 2011; [R15] Dewan et al. 1993; [R16] Quatresooz et al. 2023; [R17] Quatresooz et al. 2023 (Optics Express);
  - [R20] Lyman et al. 2020; [R22] Masciadri et al. 1999; [R34] Basu & Holtslag;
  - [R36]/[R37] HV-5/7;
  - [R39]/[R40] García-Lorenzo et al.;
  - [R41] Haslebacher et al. 2022; [R43] Ahmed 2026 (preprint); [R44] ECCC; [R51] de Sepibus et al. (preprint);
  - [R55] Pierzyna et al. (OTCliM, W71 form); [R57] Hickson et al.; [R58] Aristidi et al. 2009; [R59] Gu et al. 2024;
  - [R60] Racine et al.; [R62] Adler 2002; [R71] Negi et al.
- Haslebacher et al. code (O&S implementation read for §3.2): https://github.com/CarolineHaslebacher/Astroclimate-future-project (branch `code`, `climxa.py`, functions `E`, `Cn2_func`, `ERA5_seeing_calc`).
- Cited from memory, **not re-verified in this session**:
  - Kasten, F. & Young, A. T. (1989), *Revised optical air mass tables and approximation formula*, Applied Optics 28, 4735;
  - Businger, J. A. et al. (1971), *Flux-profile relationships in the atmospheric surface layer*, J. Atmos. Sci. 28, 181;
  - Dyer, A. J. (1974), *A review of flux-profile relationships*, Boundary-Layer Meteorology 7, 363.

### Validation data

- RMI/KMI, radio soundings in Belgium (Beauvechain daily, Uccle 3×/week): https://www.meteo.be/en/instruments-and-observation-techniques/radiosondes/radio-soundings-in-belgium
- KNMI data platform, Cabauw tower profiles (CC BY 4.0, since 2000): https://dataplatform.knmi.nl/dataset/cesar-tower-meteo-lb1-t10-v1-3
- KNMI data platform, Cabauw surface fluxes (API key): https://dataplatform.knmi.nl/dataset/access/cesar-surface-flux-lc1-t10-v1-0
- OCA Calern CATS (GDIMM archive, PML): https://astep.oca.eu/en/cats-en
- ESO Paranal ambient query forms: https://archive.eso.org/cms/eso-data/ambient-conditions/paranal-ambient-query-forms.html
- ING RoboDIMM (public data before Dec 2007): https://www.ing.iac.es/Astronomy/development/seeing/robodimm.html
- Open-Meteo historical forecast API (pressure levels, model start dates): https://open-meteo.com/en/docs/historical-forecast-api ; previous runs: https://open-meteo.com/en/docs/previous-runs-api

### Libraries

- astronomy-engine (MIT, 2.1.19): https://www.npmjs.com/package/astronomy-engine
- suncalc: https://www.npmjs.com/package/suncalc
- astronomia (MIT): https://www.npmjs.com/package/astronomia
- ephemeris (GPL-3.0): https://www.npmjs.com/package/ephemeris

### Scratch verification scripts (not part of the repo)

- `/tmp/seeing/checks.py`: anchors, the O&S reproduction, the resolution test, D/r0 and altitude factors.
- `/tmp/seeing/ground.py`: the Monin–Obukhov/W71 ground-layer table.
- `/tmp/seeing/mirror.py`: the Adler cool-down table.
- `/tmp/eph/t.mjs` and `e.mjs`: the astronomy-engine test and bundle size.
