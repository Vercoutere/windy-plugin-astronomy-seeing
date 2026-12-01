# Seeing forecasting: state of the art, and what it means for Visual Seeing

| | |
|---|---|
| Status | Research report v1.0 |
| Date | 2026-12-01 |
| Scope | How accurate astronomical-seeing forecasts are built, how well they work, and which approach fits a browser-based Windy plugin for visual observers |
| Related | [`../spec.md`](../spec.md), [`../reference/existing-plugin-analysis.md`](../reference/existing-plugin-analysis.md) |

How to read this document:

- Numbers in square brackets, such as [13], point to the reference list in section 9. Every factual claim and number carries one.
- **Established** results come from the cited literature.
- Text marked **Judgement** is my own assessment and has not been validated.
- Text marked **Own calculation** is arithmetic I did with published formulas. The assumptions are stated each time.
- Where something could not be verified, the text says so.

---

## 1. Executive summary

**What works (established)**

- **At professional mountain sites, seeing forecasts are a solved engineering problem with modest skill.** Two families dominate:
  - mesoscale models with a turbulence closure: Astro-Meso-NH/MOSE/ALTA [23][25][27], WRF at Maunakea [20] and the Canaries [31];
  - simple gradient-and-shear parameterisations applied to global-model profiles (Osborn & Sarazin's ECMWF method) [13].
- **The global-model approach is about as good as the mesoscale one for whole-night seeing.** At Paranal, ECMWF at 137 levels, with a single site-calibrated constant, gave:
  - total-seeing RMSE 0.31″ and bias ≈0 [13];
  - but a correlation of only 0.30 with measured total seeing;
  - correlation 0.64 for the free atmosphere above 1 km, and 0.24 for the lowest 1 km [13].
  - Mesoscale systems report seeing σ of about 0.4–0.5″ over long validation samples [25].
- **Most of the remaining error is in the ground and boundary layer.** This is true at every site studied:
  - The lowest kilometre holds a large share of the turbulence: about 40% below 600 m at Paranal [7], and 41–71% at the E-ELT candidate sites [2].
  - At Maunakea the ground layer is about two-thirds to three-quarters of total seeing [20].
  - Night-time boundary-layer turbulence is the weakest point even of a 1 km, 100-level WRF run. Night-time r0 correlations were 0.11–0.22 [17].
- **Jet-stream wind alone does not predict seeing.** At several observatories the 200 hPa wind correlates with the coherence time τ0, but not with seeing. At Teide the correlation with seeing was close to zero [39][40].
- **Short-range statistical correction against real-time measurements beats both pure models and persistence.** Seeing RMSE at a 1 h lead was 0.08″ [27]. This needs a live seeing monitor, which we do not have.
- **Pure machine learning on weather inputs reached r ≈ 0.6** at Maunakea, after training on 10 years of MASS-DIMM data [21]. That is not available for a lowland amateur site.

**What is realistic for us (judgement)**

- **Nobody has published a validated seeing forecast for a lowland amateur site.** That includes Rahill/Environment Canada (Astrospheric, Clear Sky Charts), meteoblue and 7Timer. None of them publishes validation statistics [44][45][46][48].
- So our accuracy is unknown, and we should present it that way.
- **We can expect useful categorical skill, not arcsecond precision.** The plugin should be able to separate:
  - clearly bad nights: strong upper-level shear, windy or convective boundary layer, rapid evening cooling with wind;
  - from candidate good nights.
- It should also show which layer is responsible.
- Absolute errors of roughly 0.5–1″ before local calibration would not be surprising. That inference is based on [13], [14], [17] and [43].
- Hitting the spec's target of ±1 Pickering step on most nights will depend on calibrating against the user's own logs.

**Recommended approach (judgement, detailed in section 8)**

1. **Free atmosphere and boundary layer.** Build a layered C<sub>n</sub>² profile from Windy's pressure-level data:
   - Use a Tatarskii-type formula whose outer scale depends on stability (Osborn & Sarazin [13], with Dewan/HMNSP99 [15][16] as alternatives).
   - Prefer the ~60-level MLM data when available.
   - Calibrate one constant for each vertical-resolution class.
   - Show the contribution of each layer, so the user can see which layer causes the seeing.
2. **Ground layer, as a separate module.** Use Monin–Obukhov surface-layer similarity [55] to get stability from the 2 m temperature, the 10 m wind and the lowest model levels. Add empirical wind guardrails from Maunakea experience [20].
3. **Local and instrument terms.** Add separate terms for:
   - mirror cool-down lag, from the forecast 2 m temperature drop and a published Newtonian cooling model [62];
   - a building or rooftop flag [4][57].
4. **Combine and translate.**
   - Combine layers via the ε<sup>5/3</sup> sum [8].
   - Scale by (sec z)<sup>3/5</sup> [3].
   - Express the result as D/r0 for the user's aperture.
   - Map that to a Pickering estimate and a magnification ceiling. This mapping is my own hypothesis; see section 6.
5. **Bias correction from user logs, and a multi-model spread as the uncertainty.** Always benchmark against climatology and persistence [43][51].

**The reference night (5 Dec 2026 type: strong high, weak jet, sharp inversion)** is the worst case for any method.

- In my own calculation (section 3.3), three published outer-scale formulations give inversion-layer seeing of about 0.05″, 0.4″ and 1.6″. They are applied to the same 6 K-per-km inversion.
- The answer depends almost entirely on the wind shear across the inversion and on how stability is treated. A 13-level profile resolves neither well.

---

## 2. Physics primer

### 2.1 From temperature fluctuations to C<sub>n</sub>²

- Optical turbulence comes from small-scale temperature fluctuations, which cause refractive-index fluctuations.
- The temperature structure constant C<sub>T</sub>² converts to C<sub>n</sub>² through the Gladstone relation [8][14]:

  **C<sub>n</sub>² = (79×10⁻⁶ · P / T²)² · C<sub>T</sub>²**, with P in hPa and T in K.

- A variant replaces T² with T·θ, where θ is potential temperature. Two groups argue that this is more accurate in the upper troposphere [13][18].
- Humidity matters for infrared and microwave work. Its contribution is usually neglected in the visible: OTCliM's correction factor (1 + 0.03/β)² depends on the Bowen ratio β [55].

### 2.2 Integrated parameters

The standard forms are given below, with λ in metres and C<sub>n</sub>² in m<sup>−2/3</sup> [2][10].

| Quantity | Formula | Notes |
|---|---|---|
| Fried parameter | r0 = 0.185 · λ<sup>6/5</sup> · (cos z)<sup>3/5</sup> · (∫C<sub>n</sub>²(h) dh)<sup>−3/5</sup> | z is the zenith angle [10]. r0 ∝ λ<sup>6/5</sup> [1][3] |
| Seeing (FWHM, long exposure) | ε = 0.98 λ / r0 = 5.25 λ<sup>−1/5</sup> (∫C<sub>n</sub>² dh)<sup>3/5</sup> (radians, zenith) | [1][2] |
| Wavelength dependence | ε ∝ λ<sup>−1/5</sup> | [1] |
| Zenith-angle dependence | ε ∝ (sec z)<sup>3/5</sup>, i.e. airmass<sup>0.6</sup> | follows from r0 ∝ (cos z)<sup>3/5</sup> [3][10] |
| Isoplanatic angle | θ0 = 0.314 r0 / h<sub>eff</sub>, with h<sub>eff</sub> = [∫C<sub>n</sub>² h<sup>5/3</sup> dh / ∫C<sub>n</sub>² dh]<sup>3/5</sup> | [4]; integral form in [2] |
| Coherence time | τ0 = 0.314 r0 / v<sub>eff</sub>, with v<sub>eff</sub> = [∫C<sub>n</sub>² V<sup>5/3</sup> dh / ∫C<sub>n</sub>² dh]<sup>3/5</sup> | [4]. Some papers round the constant to 0.31 [5] |
| Layer combination | ε<sub>tot</sub> = (Σ ε<sub>i</sub><sup>5/3</sup>)<sup>3/5</sup>. Layer i's share is ε<sub>i</sub><sup>5/3</sup>/ε<sub>tot</sub><sup>5/3</sup> | [8]. Equivalent to adding the C<sub>n</sub>² integrals |
| Finite outer scale L0 | ε<sub>vK</sub> ≈ ε0 · √(1 − 2.183 (r0/L0)<sup>0.356</sup>) | [1][6]. Gives about 21% smaller FWHM for r0 = 15 cm and L0 = 20 m [1] |

Useful anchors (own calculation, from the formulas above at λ = 500 nm):

- 1″ seeing corresponds to ∫C<sub>n</sub>² dh ≈ 7×10⁻¹³ m<sup>1/3</sup>.
- 2″ corresponds to about 2.2×10⁻¹² m<sup>1/3</sup>.
- 0.5″ corresponds to about 2.2×10⁻¹³ m<sup>1/3</sup>.
- Visual observing is around 550 nm, where seeing is about 2% smaller than the 500 nm value (λ<sup>−1/5</sup>).
- Altitude factors for (sec z)<sup>0.6</sup>:

  | Target altitude | Factor |
  |---|---|
  | 60° | 1.09 |
  | 45° | 1.23 |
  | 30° | 1.52 |
  | 20° | 1.90 |
  | 15° | 2.25 |

### 2.3 Which layers matter

**Mountain observatories (established)**

- **Paranal, Stereo-SCIDAR [7]:**
  - Median turbulence fraction below 300 m is 0.25, below 600 m 0.40, and below 1200 m 0.49.
  - On individual nights the fraction below 2 km ranges from about 0.2 to 0.8.
  - Median seeing is 0.64″, θ0 1.75″ and τ0 4.18 ms.
- **E-ELT candidate sites [2]:**
  - The boundary layer's share of total seeing was 41–71%.
  - Median seeing was 0.80–1.00″.
- **Maunakea [20]:**
  - The ground layer makes up roughly two-thirds to three-quarters of total seeing.
- **The free atmosphere:**
  - Seeing above the ground layer is fed mainly by shear near the tropopause and jet stream [10].
  - The jet controls τ0 more than ε. See [39][40] and section 3.1.

**Lowland and amateur sites (much less known)**

- I found **no published turbulence profiles (SCIDAR, MASS or lunar scintillometer) for a lowland western-European amateur-type site.** What exists:
  - **Climatology:** a commonly quoted r0 of about 5 cm for "typical sea-level sites" [9]. That is about 2″ seeing, but the source is Wikipedia and it gives no primary data.
  - **The textbook HV-5/7 continental profile** is defined so that r0 ≈ 5 cm [37]. By my calculation that is about 2.0″ at 500 nm.
  - **Near-ground measurements.** At DLR Oberpfaffenhofen, a horizontal scintillometer 20 m above ground measured a night-time mean C<sub>n</sub>² of about 4.6×10⁻¹⁵ m<sup>−2/3</sup>, with a ±1σ range of about 1.3×10⁻¹⁵ to 1.7×10⁻¹⁴ [38]. The site is 600 m above sea level on the Bavarian plateau, not a coastal lowland.
- **Own calculation:** a slab with C<sub>n</sub>² = 5×10⁻¹⁵ that is only 50 m thick already gives about 0.54″ of seeing. The near-ground layer alone can therefore matter at the 0.5″ level.
- **Height above ground is critical in stable surface layers:**
  - **Dome C, Antarctica:** a surface layer with a median height of 23–27 m holds about 95% of the turbulence. Winter seeing at 8 m was about 1.65″ inside the layer, against 0.36″ above it [58].
  - **Canadian High Arctic:** median ground-layer seeing at 40 m was about half that at 7 m [57].
  - **Pamir, 4500 m tower:** at night, seeing fell with height, and a near-surface inversion was present in about 98% of night hours [59].
- **Judgement:** these extreme sites show the physics. A lowland observer at 1–2 m above the ground on a clear, calm winter night sits inside the radiatively cooled surface layer. That layer is likely to be a significant and very local contributor. How large it is in Belgium is unknown; see section 4.

### 2.4 Aperture, r0 and what a visual observer sees

**Established**

- **When D < r0, the image is diffraction-limited.** When D > r0, resolution is capped at what an aperture of size r0 would give [9].
- **The SPIE *Field Guide to Binoculars and Scopes* [11] gives these regimes:**
  - Image motion dominates for D/r0 < 3.7, and blur dominates above that.
  - Visual resolution is best near D/r0 ≈ 3.
  - The eye integrates over roughly 50 ms.
  - Bloch's-law sources give about 100 ms as the critical duration of visual temporal integration [66].
- **Fried's (1966) result, as cited in [6]:** the largest resolution gain from removing tip-tilt occurs near D/r0 ≈ 3.6.
- **Seeing quoted as long-exposure FWHM overstates what the eye perceives** in the D/r0 ≈ 1–5 regime. The eye partly "freezes" image motion.
  - An amateur optics reference estimates long-exposure blur expansion as D/r0, and short-exposure expansion as D/(2r0) [12].
  - That reference is not peer reviewed. Treat it as a rule of thumb.

**Own calculation for the reference 305 mm aperture (550 nm)**

| Seeing ε (500 nm, zenith) | r0 at 550 nm | D/r0 for 305 mm | Regime |
|---|---|---|---|
| 0.5″ | 22.7 cm | 1.35 | near diffraction-limited; slow image wander |
| 1.0″ | 11.3 cm | 2.7 | mixed: motion plus a disc that is sometimes sharp |
| 1.5″ | 7.6 cm | 4.0 | blur starts to dominate |
| 2.0″ | 5.7 cm | 5.4 | blurred and boiling |
| 3.0″ | 3.8 cm | 8.1 | heavily degraded |

- The Airy radius of a 305 mm aperture at 550 nm is 0.45″.
- **Judgement:** a 12-inch Dobsonian works in the most sensitive part of this range. A forecast should therefore be expressed as D/r0, not as raw arcseconds.

---

## 3. Methods catalogue

Each method is rated for fit with our inputs:

- ~13 pressure levels: surface, 1000, 950, 925, 900, 850, 800, 700, 600, 500, 400, 300, 200 and 150 hPa;
- optionally ~60 MLM levels;
- surface point-forecast values;
- browser compute.

### 3.1 Jet-stream-only proxies

- **How it works:** seeing is a monotonic function of the wind speed at 200–300 hPa. The existing Windy plugin does this, using 250 hPa wind [existing-plugin-analysis]. meteoblue also uses jet speed as a qualitative input: above 35 m/s usually bad, and below 5 m/s also bad according to its help page [46].
- **Inputs:** one wind value.
- **Evidence:**
  - At five observatories, earlier work found no connection between the 200 mbar wind (V200) and seeing at any site. V200 relates to the turbulence velocity, roughly V0 = 0.4·V200 at Paranal and Pachón, and therefore to τ0, but not to image quality [39].
  - At Teide, over 100 nights, the Pearson correlation between V200 and seeing was close to zero. Ground-level wind did better, though with large scatter [40].
  - A climate study found that a 200 hPa-wind seeing proxy (after Vernin 1986, as cited) matched in-situ seeing at La Palma slightly better than an ERA5 profile model. Neither did well, and the proxy only covers 2–20 km by design [41].
- **Fit:** trivial to compute.
- **Complexity:** minimal.
- **Verdict (judgement):** not usable as the seeing estimate.
  - Keep jet wind as **one input**, to the free-atmosphere term and to a "twinkling and fast image motion" indicator through τ0.
  - Never use it as the whole answer. This is exactly the failure mode the spec describes.

### 3.2 Empirical climatological C<sub>n</sub>² models (Hufnagel–Valley and similar)

- **How it works:** a fixed analytic profile.
- **HV formula [36]:**

  C<sub>n</sub>²(h) = 0.00594 (v/27)² (10⁻⁵ h)¹⁰ e<sup>−h/1000</sup> + 2.7×10⁻¹⁶ e<sup>−h/1500</sup> + A e<sup>−h/100</sup>

  - h is height above ground in m.
  - v is an rms upper wind speed.
  - A is the ground C<sub>n</sub>².
  - HV-5/7 uses v = 21 m/s and A = 1.7×10⁻¹⁴ m<sup>−2/3</sup>. It is designed to give r0 ≈ 5 cm and θ0 ≈ 7 µrad [36][37].
- **Inputs:** one wind value and a ground C<sub>n</sub>².
- **Evidence:**
  - HV is a planning and climatology tool, not a forecast.
  - Fitting HV to local scintillometer data at Oberpfaffenhofen improved link-budget fits, but the fitted parameters did not consistently carry over to another year [38].
  - In Dewan's thermosonde comparisons, the Hufnagel model underestimated C<sub>n</sub>² in weak wind [15].
- **Fit:** trivial.
- **Verdict (judgement):**
  - Useful as a **fallback prior** and as a **sanity check** on magnitudes.
  - Useful as the **climatology baseline** the forecast must beat.
  - Not a forecast method.

### 3.3 NWP-profile parameterisations (gradients, shear, outer scale)

This family is the realistic core for us. All members compute C<sub>T</sub>² from the potential-temperature gradient and an outer scale L0, which is the size of the largest turbulent eddies.

**Tatarskii form [8][16]:** C<sub>n</sub>² = a² L0<sup>4/3</sup> M², with a² ≈ 2.8 and M = −(79×10⁻⁶ P/(Tθ)) · dθ/dz.

The members differ mainly in how they set L0, and that choice is crucial.

| Variant | Outer scale / closure | Inputs | Evidence | Notes |
|---|---|---|---|---|
| **Dewan et al. 1993 (AFGL)** [15] | Regression on 300 m radiosonde shear S: log₁₀(L0<sup>4/3</sup>) = 1.64 + 42.0 S (troposphere); 0.50 + 50.0 S (stratosphere); then C<sub>n</sub>² = 2.8 M² (0.1)<sup>4/3</sup> 10<sup>Y</sup> | T, P, wind profile | Regression scatter is a factor of about 1.6–2.9 in C<sub>n</sub>² [15]. Validated for near-vertical paths against thermosondes [15] | Designed for radiosonde resolution of about 300 m |
| **HMNSP99** (Dewan extension) [16] | log₁₀(L0<sup>4/3</sup>) = log₁₀(0.1<sup>4/3</sup>) + 0.362 + 16.728 S − 192.347 dT/dz (troposphere) | same | Used for ERA5 seeing at Timau. There ERA5 seeing was low against radiosonde seeing (median 0.79″ vs 1.01″, slope 1.47) because of smoothed shear [42] | The dT/dz term strongly shrinks L0 in inversions; see the worked example below |
| **Coulman et al. 1988** universal L0(h) | A fixed L0 profile with height | T, P | Used in an earlier sounding-based model with a ~0.3″ bias against DIMM, attributed to the missing ground layer [8] | I could not retrieve the formula from a primary source, so it is not reproduced here |
| **Trinquet & Vernin AXP (2006–07)** | C<sub>T</sub>² = ⟨C<sub>T</sub>²⟩(h)·[A(h)·dθ/dz]<sup>p(h)</sup>, with height-dependent coefficients fitted to balloon data [14] | T, P (θ) | Driven by GFS on about 15 layers: seeing RMSE mostly 0.2–0.4″ at 7 sites, but "poor" correlation [14]. Also used with WRF at La Palma [32] | Coefficients are on a height grid and have to be remapped to pressure levels [14]. I could not obtain the original coefficient tables |
| **Osborn & Sarazin 2018 (ECMWF)** [13] | L = √(2E / ((g/θ) dθ/dz)), with E = S² and S = √((du/dz)² + (dv/dz)²). Then C<sub>n</sub>² = k·[80×10⁻⁶ P/(Tθ)]²·L<sup>4/3</sup>·(dθ/dz)², with a single calibrated k = 6.0 | T, P, u, v on 137 model levels | Paranal, 83 nights against Stereo-SCIDAR. Total seeing: r = 0.30, bias −0.01″, RMSE 0.31″. Free atmosphere: r = 0.64, RMSE 0.16″. Ground layer: r = 0.24, RMSE 0.33″. τ0: r = 0.63. θ0: r = 0.40 [13] | Computation is negligible: "seconds" [13]. Validity of k at other sites is explicitly open [13]. L is dimensionally ambiguous as written; see the note below |
| **Basu & Holtslag 2021** revised Tatarskii [34] | L0 replaced by a hybrid length that moves from the Corrsin scale (low Ri) to the Ozmidov scale (high Ri). The turbulent Prandtl number rises with the gradient Richardson number Ri | T, P, u, v, and σ<sub>θ</sub> | Theory only; applications "planned" [34] | Physically the most appropriate treatment of strongly stable layers. Not validated |
| **Statistical-definition model** (Quatresooz et al.) [16] | C<sub>n</sub>² from the structure function of high-resolution n(z), with an empirical scale factor | P, T at about 10 m resolution | Against thermosondes, log₁₀ RMSE 0.85, similar to Tatarskii [16] | Needs radiosonde-like resolution, so **not usable** with NWP levels |
| **Regime-dependent composite** (Ata et al.) [35] | Monin–Obukhov surface layer + convective ABL + dissipation closure, blended | Fluxes, h<sub>i</sub>, ε, χ | Synthetic inputs only, with **no validation** [35] | Preprint. Shows how the pieces fit together, but is not evidence |

**Note on Osborn & Sarazin's outer scale.** As printed, E = S² (units s⁻²) divided by N² (units s⁻²) makes L dimensionless. The paper does not address this [13].

- *Own calculation:* if S is taken as the gradient in s⁻¹, the resulting numbers (L ≈ 0.1–0.5 "m" in inversions) give plausible seeing once k = 6 is applied.
- Whoever implements it must settle this, ideally from the authors' code, and recalibrate k for our own vertical resolution.

**Vertical resolution is a first-order effect, not a detail (established).**

- Osborn & Sarazin use 137 levels, with spacing of tens of metres near the ground [13].
- A follow-up climate study states that their method was recommended for more than 100 levels. It found ERA5's 37 pressure levels too coarse to resolve ground-layer turbulence [41].
- Ye attributes part of GFS/AXP's weakness to about 15 layers, against the roughly 80 that Cherubini et al. suggested [14].
- In WRF, gains in r0 skill levelled off at roughly 80–100 levels [17].
- An open-source tool using only four pressure levels (850, 700, 600, 500 hPa) plus 250 hPa needed a Tatarskii coefficient of 5.7, nearly twice the published range. In a 20-month hindcast its night-to-night seeing ranking (Spearman ρ = 0.24 at Paranal) was **worse than surface wind alone (0.27) and worse than persistence (0.42)** [43]. This is a 2026 single-author preprint and is not peer reviewed.
- **Judgement:** the calibration constant absorbs resolution-dependent under-resolution of gradients and shear. A k fitted at 137 levels **will not** transfer to 13 levels. We need one constant per resolution class (13-level, MLM), or a resolution-aware correction.

**Worked example: the reference inversion (own calculation)**

Assumptions:

- An 800 m deep layer around 950 hPa, at T ≈ 276 K.
- dT/dz = +6 K/km, from 0 °C at the surface to +6 °C at about 1 km, so dθ/dz ≈ 15.8 K/km.
- Shear S = 0.004 s⁻¹, i.e. 2 m/s over 500 m.

Seeing contributed by that layer alone:

| Formulation | C<sub>n</sub>² in layer | Layer seeing (500 nm) |
|---|---|---|
| Dewan 1993 (shear-only L0) [15] | 2.0×10⁻¹⁵ | ≈1.6″ |
| HMNSP99 (L0 shrinks with dT/dz > 0) [16] | 5.8×10⁻¹⁸ | ≈0.05″ |
| Osborn & Sarazin, k = 6, S as gradient [13] | 2.2×10⁻¹⁶ | ≈0.43″ |

- Doubling the shear to 0.008 s⁻¹ (Ri ≈ 9) moves the Osborn & Sarazin value to about 0.76″ and the Dewan value to about 2.1″. HMNSP99 barely changes.
- **Interpretation (judgement):** for exactly the night type the spec cares about, the choice of outer-scale closure changes the inversion's contribution by a factor of about 30. Physically:
  - a strongly stable layer with weak shear (high Ri) should suppress turbulence in its core, as Basu & Holtslag's Ozmidov limit implies [34];
  - turbulent sheets can still form where shear concentrates, often at the inversion top. Isolated turbulent layers tied to inversions are seen in radiosonde-derived profiles [16].
- A model that ignores stability, like plain Dewan, will flag every sharp inversion as bad seeing.
- With 13 pressure levels, the inversion, and especially the shear across it, falls between 950 and 900 hPa (about 400–450 m apart) or is smeared out. **The MLM levels are therefore important for this case.**

**Fit and complexity (whole family).**

- All variants need only T, P (or geopotential height), u and v per level. Windy exposes all of these.
- Each runs in microseconds per profile.
- The open problems are calibration and resolution, not compute.

### 3.4 NWP turbulence-closure fields (TKE, EDR)

- **How it works:** use the NWP model's own turbulence output instead of reconstructing turbulence from mean gradients.
  - Meso-NH computes C<sub>T</sub>² = 0.58 φ₃ L<sup>4/3</sup> (∂θ/∂z)², with a Bougeault–Lacarrère mixing length and a stability function φ₃ derived from TKE [22].
  - The Maunakea system uses TKE dissipation and heat fluxes from the PBL scheme [19].
  - Quatresooz et al. use MYNN TKE [17].
- **Evidence:** TKE-based C<sub>n</sub>² captured isolated layers better than a Tatarskii-plus-boundary-layer model, against thermosondes. Over six days at Paranal its overall r0 correlation was 0.59, with 0.75 by day but only 0.22 at night [17].
- **Fit:** Windy does not expose TKE profiles. This is my understanding of the data inventory in the spec and has not been checked against the API.
- **ECMWF CAT/EDR.** ECMWF issues a clear-air-turbulence product as eddy dissipation rate (EDR) on selected flight levels [53], and Windy shows a CAT layer by flight level [54].
  - Whether it is reachable through the plugin data API, and at which levels, is **unverified**.
  - EDR gives ε<sup>1/3</sup> but not the temperature-variance dissipation, so it cannot give C<sub>n</sub>² on its own.
  - **Judgement:** at most a qualitative flag for upper-level turbulence.

### 3.5 Mesoscale optical-turbulence forecasting at observatories

| System | Model and setup | Validation | Operational status |
|---|---|---|---|
| **Astro-Meso-NH / MOSE** (ESO: Paranal, Armazones) | Meso-NH nested 10 km → 2.5 km → 0.5 km (optionally 100 m), 62 levels with the first at 5 m, ECMWF-forced [23] | Summer seeing σ 0.43–0.48″ against DIMM, bias almost negligible. POD for seeing < 1″ was 62–73% [25]. On the 20-night calibration sample, model–GS σ was 0.34″, comparable to the GS–DIMM σ of 0.30″ [25] | Calibrated per site. Calibration fits a minimum TKE in three vertical slabs and depends on season [25] |
| **ALTA Center** (LBT, Mt Graham) | Astro-Meso-NH plus autoregressive correction [26][27] | See section 3.7 | Operational and used by LBT's scheduling tool [26] |
| **Maunakea Weather Center** | MM5, then WRF, nested to 1 km, about 40 levels in the 2008 MM5 version; TKE-based C<sub>n</sub>² [19][20] | Combined forecaster + model product: overall rms about 0.4″; about 0.24″ when seeing < 1″; 50% of forecasts within 0.1″ [20] | Operational. Human forecasters are involved, so pure model skill is not isolated [20] |
| **ForO (IAC, Canary Islands)** | WRF 4.5 [31]. An earlier WRF + Trinquet–Vernin system was described by Giordano et al. [32] | Preliminary total-seeing R = 0.71 (ORM) and 0.65 (Teide), RMSE 0.27″ and 0.14″ [31]. Earlier WRF at ORM: RMSE 0.58″ (Giordano et al. 2013, as tabulated in [13]) | Operational web product, "under validation" [31] |
| **Antarctic Meso-NH** | 100 km vs 1 km grids | Surface-layer thickness 66 m (low resolution) vs 49 m (high resolution), against an observed 35 m [30] | Research |

- **Mesoscale vs global (established):** where global models are reliable, above the first few km, Meso-NH and ECMWF had similar bias and RMSE for the meteorological variables [23]. Osborn & Sarazin's ECMWF approach matched or beat the published mesoscale seeing RMSEs [13].
- **Fit:** impossible in a browser and outside our non-goals (we don't run a weather model). We can only use high-resolution limited-area models that Windy already provides (ICON-D2, AROME, UKV) as better inputs to section 3.3.

### 3.6 Operational public products

| Product | Method (as documented) | Validation published? | Notes |
|---|---|---|---|
| **Environment Canada / Allan Rahill** (used by Clear Sky Charts; Astrospheric shows CMC-based seeing) | GEM Regional. Inputs: cloud, "weighted wind shear", boundary-layer momentum flux, surface temperature trend, topography [44][45]. The combination and weights are not published | No. Calibrated against a study with 28 and 35 cm telescopes. A 4/5 for a 15 cm telescope corresponds to 3/5 for 25–35 cm [44][45] | Output is a categorical 1–5 scale for the zenith over North America. "May not be fully developed in mountains" [44]. **Notable: it is the only public product that explicitly models the boundary layer and surface cooling, and it is explicitly aperture-aware.** I could not retrieve Astrospheric's own method page, so how it processes CMC data is unverified |
| **meteoblue** | Two indices from "integration of turbulent layers", plus an arcsecond value derived from both indices and the "bad layers". Bad layers are defined by a temperature gradient threshold of 0.5 K/100 m [46] | No. In 2018 a scientific validation was "planned" for 2019 [47]. I found no published result | Formulas and models are not published, consistent with the spec's "opaque" complaint |
| **7Timer! ASTRO** | GFS-based, 8 seeing classes from < 0.5″ to > 2.5″ [48] | Not on the product page [48] | Development "long ceased" [48]. Its author published the GFS + Trinquet–Vernin AXP evaluation (RMSE 0.2–0.4″ at mountain sites) [14]. That 7Timer uses exactly that method is **plausible but not stated** in [48] |

**Judgement:** none of the amateur products publishes evidence of skill at lowland sites. Rahill's documentation is the only one aimed at amateur apertures and at the boundary layer. It is closest in spirit to what we need, but the formulas are not published.

### 3.7 Statistical and machine-learning post-processing

| Approach | Inputs | Result | Relevance to us |
|---|---|---|---|
| **Autoregressive correction (ALTA/MOSE)** | Mesoscale forecast plus real-time measurements from recent nights | Seeing RMSE 0.08″ at 1 h and 0.19″ at 2 h. A 2.6–3.8× gain over the raw model and 1.7–2.2× over persistence at 1 h. The gain fades after a few hours [26][27] | Requires a live seeing monitor. Shows the value of **hybrid physics plus local data** |
| **Random forest on local sensors** (Paranal) | DIMM/MASS and weather mast, no NWP | Seeing RMSE 0.24″ (1 h), 0.32″ (2 h). Often worse than persistence and worse than AR [28][27] | Pure ML without NWP is not enough |
| **Bayesian ridge on GFS features** (Maunakea) | 33 GFS fields such as θ, wind, PWV and 600–200 hPa shear; trained on 2009–2020 MASS-DIMM | Total seeing r = 0.61, RMSE 0.20″, bias ≈0. Free atmosphere r = 0.49 [21] | Shows NWP features carry signal, but needs years of ground truth |
| **Nowcasting** (Paranal RF/MLP; Maunakea LSTM, normalizing flows) | Past seeing only, or local sensors | RMSE about 0.20–0.22″ at ≤ 2 h [49][50] | Not applicable (no monitor) |
| **Near-surface C<sub>n</sub>² from reanalysis** (OTCliM) | ERA5 surface fields: wind, u*, sensible heat flux, radiation, clouds, T differences | Gradient boosting r ≈ 0.78 with one year of local training data. Monin–Obukhov W71 r ≈ 0.30. Urban-trained models generalise poorly [55] | **The ground-layer problem is learnable from NWP-type surface variables, but only with local C<sub>n</sub>² data** |
| **Baselines** | Persistence and "precasting" (recent mean) | Seeing RMSE 0.16–0.20″ at 1 h at VLT and LBT [51] | Any forecast must report skill against such baselines |

**Judgement:** for us, "post-processing" means **learning a small number of correction parameters from the user's logged Pickering estimates**. Examples are a multiplicative factor per layer group and a site ground-layer offset.

- This is a low-data, noisy-label problem. A Bayesian or shrinkage approach that starts at physics defaults is much safer than free ML.
- The ML literature [21][55] shows signal exists, but its data volumes (years of instrument data) are far beyond what one observer will log.

---

## 4. The ground and boundary layer

This is likely both the most important and the least solved part for our users.

### 4.1 What the evidence says

- **Models are weakest exactly here:**
  - ECMWF ground-layer seeing correlation at Paranal was 0.24 [13].
  - With WRF at 1 km and 100 levels, night-time r0 correlation was 0.11–0.22 [17].
  - Mesoscale stable-boundary-layer studies find that models produce continuous fluxes and miss intermittency, low-level-jet timing (about 3 h off) and oscillations [56].
  - WRF tends to overestimate night-time friction velocity and downward heat flux (a cited result in [56]).
- **Stable layers can be good or bad. The sign depends on shear:**
  - **Dome C (strong inversion and katabatic wind):** a thin surface layer holding about 95% of the turbulence, with seeing inside it about 1.65″ in winter [58].
  - **Muztagh-ata tower:** stronger near-surface inversions went with **better** surface-layer seeing. Seeing was poor (median about 0.4″ in the 6–30 m layer) when Ri < 0 and improved as Ri rose above 0 [59].
  - **Maunakea:** seeing worsens for winds above about 5 m/s and is poor and variable above about 10 m/s. Very weak winds (below about 2.5 m/s) can trigger shear-driven instability and intermittent bursts of bad seeing [20].
- **Turbulence is concentrated very near the ground at night:**
  - At the Arctic site, C<sub>n</sub>² follows a power law of about h<sup>−1.7</sup> above about 16 m, and seeing halves between 7 m and 40 m [57].
  - At Dome C about 50% of the surface-layer energy is in the lowest 10–15 m [58].
  - **Judgement:** for an observer at 1–2 m, the bottom few metres, which no NWP model resolves, may matter most on calm clear nights.
- **What Environment Canada uses.** Rahill's operational product includes boundary-layer momentum flux and surface temperature trend as inputs [44]. This suggests that wind-driven mixing and rapid radiative cooling are the main signals an operational forecaster chose for amateur seeing. The weights are unpublished.

### 4.2 How to estimate it from NWP output (options)

**A. Monin–Obukhov surface-layer similarity (W71) [55]**

- **Formula:**
  - C<sub>T</sub>² = (−w′θ′/u*)² · z<sup>−2/3</sup> · g(ζ), with ζ = z/L.
  - g(ζ) = 4.9(1 − 6.1ζ)<sup>−2/3</sup> for ζ < 0, and 4.9(1 + 2.2ζ<sup>2/3</sup>) for ζ ≥ 0.
  - L = −u*³ T̄ / (κ g w′θ′).
- **Inputs:** Windy's point forecast does not give heat flux or u* (my understanding; not verified). We would have to estimate them with bulk formulas from:
  - 2 m temperature and 10 m wind;
  - the lowest model level or 1000/975/950 hPa temperatures;
  - roughness length (a user or site setting).
- **Caveats:**
  - Performance on real data was weak: r ≈ 0.30 against measured near-surface C<sub>n</sub>² [55].
  - Similarity theory degrades in very stable, intermittent conditions; the inertial range can disappear [55][35].
  - **Judgement:** acceptable as a physically grounded first term with explicit uncertainty, not as a precise estimate.

**B. Bulk-Richardson regime classifier plus empirical magnitudes (judgement)**

- Compute a bulk Ri between 2 m and the first one or two levels above. MLM levels are much better here.
- Classify the boundary layer as one of:
  - convective or unstable (bad, typical just after sunset in summer);
  - neutral and windy (bad when the 10 m wind is above about 5 m/s, per [20]);
  - stable and weakly sheared (potentially good);
  - stable with near-zero wind (risk of intermittent bursts [20]).
- Attach magnitude ranges from published near-ground C<sub>n</sub>² values. For example, night-time C<sub>n</sub>² at 20 m of about 10⁻¹⁵–10⁻¹⁴ in central Europe [38].
- Transparent and explainable, but the numbers are priors to be calibrated.

**C. Surface cooling rate**

- Use the forecast 2 m temperature trend, which is one of Rahill's inputs [44], as a proxy for the strength of radiative cooling and for the build-up of the surface inversion.
- It also drives the telescope cool-down term (section 4.3).

**D. Learned local correction**

- As OTCliM shows, surface NWP fields can predict near-surface C<sub>n</sub>² with r ≈ 0.78 when trained locally [55].
- We have only the user's log as ground truth, so this can only be a slow, regularised correction.

### 4.3 Local effects outside the model

- **Mirror seeing**
  - At CFHT, a mirror warmer than the dome air added about 0.40″ FWHM per °C<sup>6/5</sup> of temperature difference. Dome-air-to-outside differences added about 0.1″ per °C<sup>6/5</sup> [60].
  - Gemini Planet Imager data show wavefront error growing with mirror–air ΔT [61].
  - These are large professional telescopes. Scaling to a 305 mm Newtonian is **unverified**.
- **Newtonian thermal boundary layer (amateur-specific)**
  - Schlieren studies (credited to Greer) found heat plumes at mirror–air differences of only about 2 °F (≈1.1 °C) [62].
  - Without a fan, ΔT above about 1.5 °F (≈0.8 °C) degrades high-power images. With a fan blowing across the mirror, good images are possible up to about 10 °F (≈5.6 °C) [62].
  - Cooling follows ΔT = ΔT₀(1 − z)<sup>N</sup> per minute, with z ≈ 0.0045(V + 3)/thickness. V is airflow in ft/s and thickness is in inches. Measured z was 0.010 for a 1.35-inch 8″ mirror without a fan, and 0.030 with a side fan [62].
  - Typical night-time air cooling is about 2 °F/h, and more in dry climates [62].
  - **Judgement:** this gives a directly implementable cool-down estimate. Inputs are:
    - the forecast 2 m temperature curve;
    - indoor storage temperature (setting);
    - mirror thickness (setting, default by aperture);
    - fan yes/no.
  - A mirror that cannot keep up with falling air temperature (thick mirror, no fan) creates a persistent "local seeing" term. That matches the spec's "cool-down" question and is probably a large real-world factor for a 12″ Dobsonian on winter evenings.
- **Buildings and surfaces**
  - A rooftop SHIMM saw systematically more ground-level turbulence than the central Stereo-SCIDAR. This was attributed to local effects such as building heat, wind shear or the telescope tube [4].
  - In the Arctic, seeing was worse when the instrument was downwind of a heated laboratory [57].
  - **Judgement:** an observing site setting ("open field / garden near house / rooftop / paved") with a fixed penalty prior is reasonable. The penalty would be refined by logs.

---

## 5. Validation and achievable accuracy

### 5.1 How seeing is measured

- **DIMM** measures differential image motion between two sub-apertures. It is insensitive to telescope shake and to the outer scale. Its biases come from readout noise, exposure time and centroiding [1][6].
- **MASS** gives a coarse six-layer free-atmosphere profile, and is often combined with DIMM [19][21]. MASS underestimated free-atmosphere seeing by about 32% relative to Generalized SCIDAR at Paranal [25].
- **SCIDAR and Stereo-SCIDAR** give high-resolution profiles; Stereo-SCIDAR uses 250 m bins [13]. **SLODAR** and **lunar scintillometers** resolve the ground layer [57].
- **Thermosondes** measure C<sub>T</sub>² in situ [15][16][17].
- **Agreement between instruments is itself limited:**
  - GS–DIMM σ was 0.30″ at Paranal [25].
  - MASS vs G-SCIDAR rms difference was about 0.1″, with 50–100% errors per layer in the lowest MASS layers [19].
  - Instruments at the platform edge see more local turbulence [7][4].
- **Observer reports** are used by Rahill's calibration with 28 and 35 cm telescopes [44]. No quantitative validation using visual Pickering estimates was found in the literature.

### 5.2 Accuracy table (established numbers)

| Method | Site and altitude | Truth | Total seeing | Free atmosphere | Ground layer |
|---|---|---|---|---|---|
| ECMWF 137 levels + Tatarskii/shear-L, site k [13] | Paranal 2635 m | Stereo-SCIDAR, 83 nights | r 0.30, bias −0.01″, RMSE 0.31″ | r 0.64, RMSE 0.16″ | r 0.24, RMSE 0.33″ |
| GFS ~15 layers + AXP [14] | 7 mountain sites | DIMM/MASS | Mean diff −0.15 to +0.46″, RMSE 0.26–0.50″, "poor" correlation | RMSE 0.22–0.42″ | not separated |
| Astro-Meso-NH [25] | Paranal | DIMM | σ 0.43–0.48″, bias ≈0, POD(<1″) 62–73% | — | — |
| WRF (ForO) [31] | ORM 2400 m / Teide | DIMM | R 0.71/0.65, RMSE 0.27/0.14″ (preliminary) | — | — |
| MKWC forecaster + WRF [20] | Maunakea 4200 m | DIMM | rms ≈0.4″ overall; 0.24″ when < 1″ | — | — |
| ML (Bayesian ridge, GFS) [21] | Maunakea | MASS-DIMM | r 0.61, RMSE 0.20″ | r 0.49, RMSE 0.25″ | — |
| WRF 1 km, 100 levels, TKE C<sub>n</sub>² [17] | Paranal (6 days) | r0 instrument | night r0: r 0.22 | — | — |
| 4-level open tool [43] (preprint) | Paranal / La Silla | MASS/DIMM | ρ 0.24 / 0.16, below persistence | ρ 0.35 against MASS | — |
| Mesoscale + AR, 1 h [27] | Paranal | DIMM/MASS/SCIDAR | RMSE 0.08″ | — | GLF RMSE 6% |

### 5.3 Mountain observatories vs lowland amateur sites

- **Everything in 5.2 is from high, often coastal-desert mountain sites** with dedicated instruments, excellent median seeing (about 0.4–1.0″) and mostly marine or trade-wind boundary layers that sit below the site.
- **For lowland amateur sites, I found no published validation of any seeing forecast**, including Rahill, meteoblue and 7Timer.
- **Judgement:**
  - At a lowland site, the ground and boundary layer (the weakest-forecast part, r ≈ 0.1–0.3) carries a **larger** share of the total than at mountain sites.
  - Total-seeing skill is therefore likely to be **lower** than the r ≈ 0.3 that Osborn & Sarazin achieved at Paranal, unless the boundary-layer module adds real skill.
  - Lowland seeing also spans a wider range (for example 1–4″). Large variance can make categorical forecasts *look* better in RMSE-relative terms. Skill must always be reported against climatology and persistence [51].

### 5.4 How much vertical resolution matters (summary)

- **Strong evidence that it matters:**
  - recommendation of more than 100 levels [41];
  - plateau at 80–100 levels in WRF [17];
  - poor results and inflated constants with 4–15 layers [14][43];
  - ERA5 underestimates seeing because of smoothed shear [42].
- **Judgement for Windy data:**
  - **13 levels:** usable for the jet and upper-troposphere shear contribution, where layers are naturally thick. Poor for inversions and the boundary layer.
  - **MLM (~60 levels between ~1060 and 140 hPa):** much better below 700 hPa. Should be the default whenever available.
  - Report which resolution was used, as part of the spec's honesty principle.

---

## 6. Translating to visual observing

### 6.1 The Pickering scale is aperture-relative

- Pickering defined the scale with a 5-inch (127 mm) refractor [63][64].
- Levels are described by the appearance of the diffraction pattern [63]:
  - 1–2: the image is about twice the diameter of the third ring, about 13″;
  - 3: the image is about the size of the third ring, about 6.7″;
  - 5: the Airy disc is always visible, with frequent arcs;
  - 7: the disc is sometimes sharply defined, with long arcs or full rings;
  - 9: the inner ring is stationary;
  - 10: the whole pattern is stationary.
- *Own calculation:* the third-ring diameter of a 127 mm aperture at 550 nm is about 6.6″, consistent with Peach's 6.7″.
- The diffraction pattern scales as λ/D. The same seeing in arcseconds therefore produces a **lower** Pickering number in a 305 mm telescope than in a 127 mm one.
- Environment Canada's aperture caveat says the same thing for their scale [44].

**Proposed mapping (own hypothesis, unvalidated; must be calibrated by logs).** Map Pickering to D/r0 at 550 nm, anchored so that P3 matches Peach's 6.7″ for 127 mm.

| Pickering | D/r0 (550 nm) | ε for 127 mm | ε for 305 mm |
|---|---|---|---|
| 3 | ~8 | ~7.0″ | ~2.9″ |
| 4 | ~5 | ~4.4″ | ~1.8″ |
| 5 | ~3 | ~2.6″ | ~1.1″ |
| 6 | ~2.5 | ~2.2″ | ~0.9″ |
| 7 | ~2 | ~1.75″ | ~0.7″ |
| 8 | ~1.5 | ~1.3″ | ~0.55″ |
| 9 | ~1.2 | ~1.05″ | ~0.45″ |
| 10 | ≤1 | ≤0.9″ | ≤0.36″ |

ε is the long-exposure 550 nm seeing at the target's altitude.

- The P5 to P9 boundaries are my judgement, based on the D/r0 regimes in section 2.4. The eye's partial "freezing" of image motion may shift them by roughly 1 step. That shift is exactly what user calibration should learn.
- For reference, Environment Canada's diffraction-based five-class scale uses > 4″, 2–4″ (one table says 3–4″), 1–2″, 0.4–0.9″ and < 0.4″ [44][45].

### 6.2 Magnification ceiling

**Established guidance**

- **Practical high-power limits:**
  - about 20–30× per inch for planets, and up to 50× per inch (0.5 mm exit pupil) for doubles [65];
  - rarely more than 300–500× on any telescope [65];
  - apertures above about 9 inches seldom reach their theoretical resolution because of seeing [65].
- **From telescope-optics.net (non-peer-reviewed) [12]:**
  - The eye needs each stellar FWHM to appear about 4–5 arcmin for practical resolution, which corresponds to about 50× per inch.
  - As seeing worsens, the effective aperture shrinks toward r0.
  - Example: a 16″ telescope in 2″ seeing behaves like about 3″ of effective aperture, which supports about 150×.

**Proposed rule (judgement):**

- M<sub>max</sub> ≈ min(2·D<sub>mm</sub>, K / ε<sub>eff</sub>).
- ε<sub>eff</sub> is the perceived (partly short-exposure) seeing at the target altitude.
- K ≈ 250–300″. This makes the seeing disc subtend about 4–5 arcmin, consistent with [12].
- Example: ε<sub>eff</sub> = 2″ gives about 125–150×, consistent with the 16″/2″ example in [12].
- K and ε<sub>eff</sub>/ε should be calibration parameters.

### 6.3 Altitude dependence

- Apply ε(z) = ε<sub>zenith</sub>·(sec z)<sup>3/5</sup> [3][10]. See section 2.2 for factors: ×1.52 at 30° altitude and ×1.90 at 20°.
- Use a refraction-corrected airmass near the horizon.
- **Judgement:** for low winter-evening planets this term alone can cost 2–3 Pickering steps. It should be prominent in the per-target view.
- Strictly, low-altitude paths also sample the ground layer over a longer horizontal distance, where local sources such as roofs and chimneys matter. That is not captured by sec z.

---

## 7. Transparency (short)

- **Extinction.** Aerosol optical depth τ converts to extinction as k ≈ 1.086·τ mag per airmass [71]. Ångström scaling gives τ(λ) = τ₀(λ/λ₀)<sup>α</sup> to move from 550 nm (CAMS) to V [71].
  - Add Rayleigh and ozone terms. A standard sea-level total V extinction of 0.33 mag is the "clarity K = 1" atmosphere in the light-pollution atlas [70].
  - Caution: satellite aerosol indices correlated poorly with observatory extinction, except in strong dust events [72]. CAMS AOD is a model field, and its night-time skill for this use is unverified.
- **Sky brightness.**
  - **Artificial:** the World Atlas gives zenith artificial brightness from VIIRS radiance with a Cinzano/Garstang-type propagation model. Natural background is taken as 22.0 mag/arcsec². Residuals against about 10,000 SQM-type observations had σ 0.17 mag/arcsec² [70].
  - Aerosols change light-pollution brightness, because the atlas assumes a standard atmosphere [70]. A correction is possible in principle but I found no validated simple formula.
  - **Moon:** Krisciunas & Schaefer (1991) model V-band scattered moonlight from Moon phase, Moon and target zenith distances, separation and the extinction coefficient. Agreement with data is 8–23% [67].
- **Naked-eye limiting magnitude.**
  - Crumey (2014) gives a linear fit: m₀ = 0.4260·μ<sub>sky</sub> − 2.365 − 2.5 log F for 21 < μ<sub>sky</sub> < 25 mag/arcsec² (a variant applies for 20–22).
  - F is an observer "field factor"; F ≈ 2 is notional typical and gives about 6.2 mag at a dark site [69].
  - Crumey reports better accuracy than Schaefer's (1990) model on historical data [69][68].
  - Telescopic limit: m ≈ 5 log D(cm) + 8.45 − 2.5 log F [69].
- **Thin cirrus.** Use NWP high-cloud fraction. No validated model for converting it to extinction was found in this search. **Judgement:** flag it qualitatively.
- **Judgement:** transparency is a straightforward "sum of extinction and brightness terms" model. F, and the user's site sky brightness, are the obvious calibration knobs. A one-time SQM reading or a logged NELM would anchor them.

---

## 8. Recommendation

### 8.1 Ranked shortlist

**1. Layered physics core: Tatarskii-type C<sub>n</sub>² with a stability-aware outer scale, on the best available vertical grid. (Recommended)**

- **Formulation:**
  - Start with Osborn & Sarazin [13]. It is published, validated against Stereo-SCIDAR, uses only T, P, u and v, and runs in negligible time.
  - Implement HMNSP99 [16] and Dewan [15] as switchable alternatives, so they can be compared on archived cases.
  - Treat Basu & Holtslag's Ri-dependent length [34] as the physically preferred direction for inversions. It still needs validation.
- **Data:**
  - Use MLM levels whenever available. Fall back to 13 pressure levels with a separate calibration constant and an explicit "low vertical resolution" warning.
- **Output:**
  - Per-layer contributions: ground (< 50 m), boundary layer (to inversion or PBL top), mid-troposphere, and jet/tropopause. This directly serves the spec's explainability requirement.
  - θ0 and τ0 come almost for free [4]. τ0 is where jet wind genuinely matters [39][40].
- **Trade-offs:**
  - Strong on the free atmosphere (r ≈ 0.6 at Paranal [13]).
  - Weak on the boundary layer.
  - The calibration constant is resolution- and possibly site-dependent [13][43].

**2. Separate ground-layer module (Recommended, highest uncertainty)**

- Combine a Monin–Obukhov surface-layer term [55] with bulk-Ri stability from 2 m / 10 m / lowest-level data.
- Add regime guardrails:
  - wind above 5 m/s is bad;
  - wind below about 2.5 m/s risks bursts [20];
  - the 2 m cooling rate is a signal [44].
- Express it as a range, not a point value.
- **Trade-off:** physically motivated and explainable, but evidence of skill is weak: W71 r ≈ 0.3 [55], and night-time NWP boundary-layer r ≈ 0.1–0.2 [17].

**3. Local and instrument terms (Recommended; cheap and probably high value for visual users)**

- Mirror cool-down model [62] driven by the forecast temperature curve.
- A site-type penalty [4][57].
- Shown separately from atmospheric seeing ("the air is fine, your mirror isn't").

**4. Translation layer (Recommended)**

- (sec z)<sup>3/5</sup> [3]; D/r0 at 550 nm.
- Pickering hypothesis (section 6.1); magnification ceiling (section 6.2).
- All constants are exposed as calibratable parameters.

**5. Calibration from user logs (Recommended, from day one of the log feature)**

- A Bayesian or shrinkage update of a few parameters, starting at physics defaults:
  - multiplicative factors for the ground-layer, boundary-layer and free-atmosphere groups;
  - the Pickering offset;
  - the ε<sub>eff</sub>/ε ratio.
- This is the amateur analogue of the hybrid model-plus-measurement approach that clearly works professionally [26][27].
- **Trade-off:** noisy, subjective labels and small samples. Results must not overfit.

**6. Multi-model ensemble spread as the uncertainty measure (Recommended, "Later" scope)**

- Run the same core on ECMWF, ICON-EU/D2, AROME and UKV, and show the spread.
- Limited-area models also give better boundary-layer structure as inputs.

**Not recommended**

| Approach | Reason |
|---|---|
| Jet-only proxies | No relation to seeing found at several sites [39][40] |
| HV as a forecast | Climatological only [36][38]. Keep it as a baseline and prior |
| Mesoscale modelling | Impossible in a browser and a non-goal [23][25] |
| Frehlich structure-function method | Needs horizontal fields around the site, not point profiles [33]. Possible later with neighbouring points, but unproven at night |
| Free-form ML | No ground truth at the volumes needed [21][55] |

### 8.2 Validation plan implied by this research (judgement)

1. **Unit-test the physics core against published worked numbers:**
   - HV-5/7 should give r0 ≈ 5 cm [37];
   - seeing integrals per [2];
   - the outer-scale correction example per [1].
2. **Replay archived cases.**
   - Radiosonde profiles from nearby stations such as Uccle and De Bilt, if obtainable.
   - Archived NWP for logged nights, including the 5 Dec 2026 reference case.
   - Compare the three outer-scale closures (section 3.3).
3. **Score against baselines.** Every skill score should be reported against climatology (a fixed ~2″ or the user's median) and persistence (last logged night) [51][43].
4. **Seek external ground truth** for the spec's open question:
   - nearby solar or optical-communication sites with seeing monitors;
   - scintillometer networks;
   - lunar or solar limb measurements.
   - This search found none for Belgium.

### 8.3 Open risks

1. **No ground truth for lowland sites.** Ground- and boundary-layer skill may be close to zero. If so, the plugin's honest output on calm inversion nights is a wide range plus an explanation, not a confident number.
2. **Vertical resolution and calibration.** Constants calibrated at high resolution do not transfer [43].
   - Osborn & Sarazin's outer-scale formula is dimensionally ambiguous as printed [13].
   - The inversion case is extremely sensitive to the closure: a factor of about 30 in my worked example.
3. **Visual perception mapping.** The Pickering to D/r0 to arcsecond mapping and the eye's short-exposure advantage are unvalidated hypotheses. Pickering estimates are subjective, and observer-dependent like the F factor in [69].
4. **Data access** (outside this research's scope; flagged for the implementation issue):
   - whether MLM levels, the CAT/EDR layer and the limited-area models are available to plugins and to free users;
   - surface heat flux and u* are not in the inventory, so the ground-layer module relies on bulk estimates.
5. **Recent preprints.** Several cited works (GOWC [43], de Sepibus et al. [51], Ata et al. [35], Medlej et al. [50]) are 2025–2026 arXiv preprints whose peer-review status I could not confirm. Conclusions drawn from them are marked accordingly.

---

## 9. References

**Physics and measurement**

1. Tokovinin, A. (2002). *From Differential Image Motion to Seeing.* PASP 114, 1156–1166. https://www-n.oca.eu/carbillet/enseignement/M1-MASS/session-05/Tokovinin-PASP-2002.pdf
2. Vázquez Ramió, H., Vernin, J., Muñoz-Tuñón, C., et al. *European Extremely Large Telescope Site Characterization II: High angular resolution parameters.* arXiv:1207.4229. https://arxiv.org/pdf/1207.4229
3. Davies, R. & Kasper, M. *Adaptive Optics for Astronomy.* arXiv:1201.5741. https://arxiv.org/pdf/1201.5741
4. Perera, S., Wilson, R. W., Butterley, T., Osborn, J., Farley, O. J. D., Laidlaw, D. J. *SHIMM: A Versatile Seeing Monitor for Astronomy.* MNRAS; arXiv:2303.00153. https://arxiv.org/pdf/2303.00153
5. Aristidi, E., et al. *Turbulence monitoring at the Plateau de Calern with the GDIMM instrument.* arXiv:1811.07310. https://arxiv.org/pdf/1811.07310
6. Martinez, P., Kolb, J., Tokovinin, A., Sarazin, M. *Atmospheric image blur with finite outer scale or partial adaptive correction.* arXiv:1003.4593. https://arxiv.org/pdf/1003.4593
7. Osborn, J., Wilson, R. W., Sarazin, M., et al. (2018). *Optical turbulence profiling with Stereo-SCIDAR for VLT and ELT.* MNRAS (submitted); arXiv:1806.02585. https://arxiv.org/pdf/1806.02585
8. Abahamid, A., Vernin, J., Benkhaldoun, Z., et al. (2004). *Seeing, outer scale of optical turbulence, and coherence outer scale at different astronomical sites using instruments on meteorological balloons.* A&A 422, 1123–1127. https://www.aanda.org/articles/aa/pdf/2004/30/aa0215-04.pdf
9. Wikipedia, *Astronomical seeing* (secondary source; used only for general statements). https://en.wikipedia.org/wiki/Astronomical_seeing
10. Petrovich, C. (2011). *Optics of the Atmosphere and Seeing* (Princeton AST542 lecture slides). https://www.astro.princeton.edu/~gk/AST542/cristobal.pdf
11. SPIE. *Field Guide to Binoculars and Scopes* (FG19), sample pages 57–61. https://astronomicaltelescopes.spiedigitallibrary.org/samples/FG19.pdf
12. Sacek, V. *Telescope magnification*, telescope-optics.net (non-peer-reviewed reference). https://www.telescope-optics.net/telescope_magnification.htm

**NWP-based and empirical C<sub>n</sub>² methods**

13. Osborn, J. & Sarazin, M. (2018). *Atmospheric turbulence forecasting with a General Circulation Model for Cerro Paranal.* MNRAS; arXiv:1809.08005. https://arxiv.org/pdf/1809.08005 (HTML: https://ar5iv.arxiv.org/html/1809.08005)
14. Ye, Q.-z. (2011). *Forecasting Cloud Cover and Atmospheric Seeing for Astronomical Observing: Application and Evaluation of the Global Forecast System.* PASP, doi:10.1086/658201; arXiv:1011.3863. https://arxiv.org/pdf/1011.3863
15. Dewan, E. M., Good, R. E., Beland, R., Brown, J. (1993). *A Model for Cn² (Optical Turbulence) Profiles Using Radiosonde Data.* Phillips Laboratory PL-TR-93-2043. https://apps.dtic.mil/sti/pdfs/ADA279399.pdf
16. Quatresooz, F., Vanhoenacker-Janvier, D., Oestges, C. (2023). *Computation of Optical Refractive Index Structure Parameter from its Statistical Definition Using Radiosonde Data.* Radio Science, doi:10.1029/2022RS007624; arXiv:2204.00349. https://arxiv.org/pdf/2204.00349
17. Quatresooz, F., Griffiths, R., Bardou, L., Wilson, R., Osborn, J., Vanhoenacker-Janvier, D., Oestges, C. (2023). *Continuous daytime and nighttime forecast of atmospheric optical turbulence from numerical weather prediction models.* Optics Express 31(21), 33850–33872. https://durham-repository.worktribe.com/OutputFile/1750344
18. Cherubini, T. & Businger, S. (2013). *Another look at the refractive index structure function.* JAMC 52, 498–506. https://www.soest.hawaii.edu/met/Faculty/businger/PDF/Another_Look_Refractive.pdf
19. Cherubini, T., Businger, S., Lyman, R., Chun, M. (2008). *Modeling Optical Turbulence and Seeing over Mauna Kea.* JAMC 47, 1140–1155. https://www.soest.hawaii.edu/met/Faculty/businger/PDF/Modeling_Optical_Turbulence_MaunaKea.pdf
20. Lyman, R., Cherubini, T., Businger, S. (2020). *Forecasting seeing for the Maunakea Observatories.* MNRAS 496, 4734–4748. https://www.soest.hawaii.edu/met/Faculty/businger/PDF/LymanEtAl_2020.pdf
21. Cherubini, T., Lyman, R., Businger, S. (2022). *Forecasting seeing for the Maunakea observatories with machine learning.* MNRAS 509, 232–245. https://www.soest.hawaii.edu/met/Faculty/businger/PDF/CherubiniMachineLearning.pdf
22. Masciadri, E., et al. (1999). *3D mapping of optical turbulence using an atmospheric numerical model* (Meso-NH C<sub>n</sub>² parameterisation), A&AS. https://aas.aanda.org/articles/aas/full/1999/10/ds7850/node3.html
23. Masciadri, E., Lascaux, F., Fini, L. (2013). *MOSE: optical turbulence and atmospherical parameters operational forecast at ESO ground-based sites. I.* arXiv:1309.6775. https://arxiv.org/pdf/1309.6775
24. Masciadri, E., Lascaux, F., Turchi, A., Fini, L. (2016). *Operational optical turbulence forecast for the service mode of top-class ground-based telescopes* (SPIE). arXiv:1608.06506. https://ar5iv.labs.arxiv.org/html/1608.06506
25. Masciadri, E., Lascaux, F., Turchi, A., Fini, L. (2017). *Optical turbulence forecast: ready for an operational application.* MNRAS; arXiv:1612.00711. https://arxiv.org/pdf/1612.00711 (HTML: https://ar5iv.labs.arxiv.org/html/1612.00711)
26. Masciadri, E., Martelloni, G., Turchi, A. *Optical Turbulence forecast: new perspectives* (summarising the AR method of MNRAS 492, 140, 2020). arXiv:2104.01151. https://arxiv.org/pdf/2104.01151
27. Masciadri, E., Turchi, A., Fini, L. (2023). *Towards operational optical turbulence forecast systems at different time scales.* arXiv:2308.03373. https://ar5iv.labs.arxiv.org/html/2308.03373
28. Turchi, A., Masciadri, E., Fini, L. (2022). *Optical turbulence forecast over short timescales using machine learning techniques.* arXiv:2210.11236. https://web3.arxiv.org/pdf/2210.11236
29. Masciadri, E., Turchi, A., Fini, L. *Optical turbulence forecast for the European Solar Telescope: the challenge of the day-time regime.* arXiv:2409.05149. https://arxiv.org/html/2409.05149v1
30. Lascaux, F., Masciadri, E., Hagelin, S., Stoesz, J. *Numerical simulations of optical turbulence at low and high horizontal resolution in Antarctica.* arXiv:1002.0245. https://arxiv.org/pdf/1002.0245.pdf
31. IAC. *ForO (Forecasting the Observatories)*, system information page. https://dedo.ll.iac.es/info/ (seeing product page: https://dedo.ll.iac.es/seeing_ot)
32. Giordano, C., Vernin, J., Muñoz-Tuñón, C., Trinquet, H. (2014). *Seeing and ground meteorology forecast for site quality and observatory operations.* Proc. SPIE 9149, 91490F. https://iac.edu.es/en/science-and-technology/publications/seeing-and-ground-meteorology-forecast-site-quality-and-observatory-operations
33. Frehlich, R., Sharman, R., Vandenberghe, F., et al. (2010). *Estimates of Cn² from Numerical Weather Prediction Model Output and Comparison with Thermosonde Data.* JAMC 49, 1742–1755. https://downloads.psl.noaa.gov/BLO/Air-Sea/BL_radar/frehllich_cn2_2010GL042912.pdf
34. Basu, S. & Holtslag, A. A. M. (2021). *Revisiting and revising Tatarskii's formulation for the temperature structure parameter (C<sub>T</sub>²) in atmospheric flows.* arXiv:2110.03439. https://arxiv.org/pdf/2110.03439
35. Ata, Y., Gökçe, M. C., Baykal, Y. *A regime dependent parameterization of the refractive-index structure parameter C<sub>n</sub>²* (preprint). arXiv:2611.22641. https://arxiv.org/pdf/2611.22641
36. AGI Components documentation, *HufnagelValleyRefractiveIndexStructureParameterModel* (formula and HV-5/7 defaults). https://help.agi.com/AGIComponentsJava/Javadoc/agi-foundation-communications-signalpropagation-HufnagelValleyRefractiveIndexStructureParameterModel.html
37. pyBSM documentation, *hufnagel_valley_turbulence_profile* (HV-5/7 gives r0 ≈ 5 cm; cites Roggemann et al. 1996). https://pybsm.readthedocs.io/en/stable/_implementations/otf/pybsm.otf.functional.hufnagel_valley_turbulence_profile.html
38. Knoedler, A. & Moll, F. (2019). *Atmospheric Turbulence Statistics and Profile Modeling (Local to DLR Oberpfaffenhofen).* COAT-2019. https://elib.dlr.de/143016/1/Knoedler-Moll-COAT2019-S1-TurbStats.pdf
39. García-Lorenzo, B., Fuensalida, J. J., Muñoz-Tuñón, C., Mendizabal, E. (2004). *Astronomical Site Ranking Based on Tropospheric Wind Statistics.* arXiv:astro-ph/0410599. https://ar5iv.labs.arxiv.org/html/astro-ph/0410599
40. García-Lorenzo, B., Eff-Darwich, A., Fuensalida, J. J., Castro-Almazán, J. *Adaptive Optics Parameters connection to wind speed at the Teide Observatory.* arXiv:0904.0142. https://arxiv.org/pdf/0904.0142
41. Haslebacher, C., Demory, M.-E., Demory, B.-O., Sarazin, M., Vidale, P. L. (2022). *Impact of climate change on site characteristics of eight major astronomical observatories using high-resolution global climate projections until 2050.* arXiv:2208.04918. https://arxiv.org/pdf/2208.04918
42. Priyatikanto, R., et al. *Seeing at Timau National Observatory Based on ERA5 Dataset.* Experimental Astronomy; arXiv:2604.19023. https://arxiv.org/pdf/2604.19023
43. Ahmed, A. (2026). *GOWC: an open tool for observing-conditions prediction and observation planning, tested against site monitors and an exposure-time calculator* (single-author preprint). arXiv:2610.34940. https://arxiv.org/pdf/2610.34940

**Operational public products**

44. Environment and Climate Change Canada. *Seeing Forecast for astronomical observations.* https://www.canada.ca/en/environment-climate-change/services/weather-general-tools-resources/astronomy/seeing-forecast.html
45. Clear Sky Chart. *Seeing Forecast for astronomical observations* (FAQ, hosting the CMC/Rahill description). https://www.cleardarksky.com/csk/faq/seeing_catagories.html
46. meteoblue. *Astronomy Seeing* (help page). https://content.meteoblue.com/en/private-customers/website-help/outdoor-and-sports/astronomy-seeing
47. meteoblue (2018). *Astrophotography using meteoblue Astronomical seeing* (blog). https://www.meteoblue.com/en/blog/article/show/35991_Astrophotography+using+meteoblue+Astronomical+seeing
48. 7Timer! issues wiki (ASTRO product description). https://github-wiki-see.page/m/Yeqzids/7timer-issues/wiki/Wiki
    - Astrospheric: its seeing help page (https://www.astrospheric.com/DynamicContent/education/ed_seeing_en.html) could not be retrieved, so its method is unverified.

**Statistical, ML and baselines**

49. Milli, J., Rojas, T., Courtney-Barrer, B., et al. *Turbulence nowcast for the Cerro Paranal and Cerro Armazones observatory sites.* arXiv:2012.05674. https://arxiv.org/pdf/2012.05674
50. Medlej, M. J., Srinivasan, R., Prunet, S., Ziad, A., Giordano, C. *Short-Term Turbulence Prediction for Seeing Using Machine Learning* (preprint). arXiv:2603.24466. https://arxiv.org/html/2603.24466v1
51. de Sepibus, M., Masciadri, E., Weinberger, C., Veillet, C., Ragland, S. *Establishing baseline model performances for optical turbulence forecasting* (preprint). arXiv:2607.12900. https://arxiv.org/pdf/2607.12900
52. Osborn, J., Butterley, T., Townson, M. J., et al. (2017). *Turbulence velocity profiling for high sensitivity and vertical-resolution atmospheric characterization with Stereo-SCIDAR.* MNRAS 464, 3998–4007 (GFS winds vs optical turbulence velocities). https://durham-repository.worktribe.com/OutputFile/1369091
53. ECMWF. *Clear air turbulence (CAT)* chart product (EDR). https://www.ecmwf.int/node/37340
54. Windy Community. *Clear air turbulence update* (CAT layer levels; staff comments). https://community.windy.com/topic/45067/clear-air-turbulence-update

**Ground and boundary layer, local seeing**

55. Pierzyna, M., Basu, S., Saathof, R. *OTCliM: generating a near-surface climatology of optical turbulence strength (C<sub>n</sub>²) using gradient boosting.* arXiv:2408.00520 (includes the W71 formulation). https://arxiv.org/pdf/2408.00520
56. Wang, Y., Basu, S., Manuel, L. (2013). *Coupled Mesoscale–Large-Eddy Modeling of Realistic Stable Boundary Layer Turbulence.* arXiv:1307.2484. https://arxiv.org/pdf/1307.2484
57. Hickson, P., Gagné, R., Pfrommer, T., Steinbring, E. (2013). *Astronomical seeing and ground-layer turbulence in the Canadian High Arctic.* MNRAS; arXiv:1305.0615. https://arxiv.org/pdf/1305.0615
58. Aristidi, E., Fossat, E., Agabi, A., et al. (2009). *Dome C site testing: surface layer, free atmosphere seeing and isoplanatic angle statistics.* arXiv:0904.2982. https://ar5iv.arxiv.org/html/0904.2982
59. Gu, W., Esamdin, A., Bai, C., et al. (2024). *Optical turbulence in the atmospheric surface layer at the Pamir Plateau Muztagh-ata site.* MNRAS; arXiv:2410.21347. https://export.arxiv.org/pdf/2410.21347
60. Racine, R., Salmon, D., Cowley, D., Sovka, J. (1991). *Mirror, dome, and natural seeing at CFHT.* PASP 103, 1020–1032. https://doi.org/10.1086%2F132920
61. Tallis, M., Bailey, V. P., Macintosh, B., et al. *Effects of Mirror Seeing on High-Contrast Adaptive Optics Instruments.* arXiv:2002.04649. https://arxiv.org/pdf/2002.04649
62. Adler, A. (2002). *Thermal Management in Newtonian Reflectors.* Sky & Telescope, January 2002 (schlieren work by B. Greer). https://www.skyandtelescope.com/wp-content/uploads/Adler-NewtThermal.pdf

**Visual observing**

63. Peach, D. *Pickering Seeing Scale.* https://damianpeach.com/pickering.htm
64. Wikipedia, *Pickering scale* (secondary). https://en.wikipedia.org/wiki/Pickering_scale
65. Sky & Telescope. *Choosing your telescope's magnification.* https://skyandtelescope.org/astronomy-equipment/choosing-your-telescopes-magnification/
66. York University. *Bloch's law* (visual temporal integration, ~100 ms). https://www.yorku.ca/eye/blochlaw.htm

**Transparency**

67. Krisciunas, K. & Schaefer, B. E. (1991). *A model of the brightness of moonlight.* PASP 103, 1033–1039, doi:10.1086/132921. PDF: https://cta-redmine.irap.omp.eu/attachments/download/3619/1991PASP__103_1033K.pdf ; implementation notes: https://specsim.readthedocs.io/en/latest/api/specsim.atmosphere.krisciunas_schaefer.html
68. Schaefer, B. E. (1990). *Telescopic Limiting Magnitudes.* PASP 102, 212. https://ui.adsabs.harvard.edu/abs/1990PASP..102..212S/abstract
69. Crumey, A. (2014). *Human Contrast Threshold and Astronomical Visibility.* MNRAS; arXiv:1405.4209. https://arxiv.org/pdf/1405.4209
70. Falchi, F., Cinzano, P., Duriscoe, D., et al. (2016). *The new world atlas of artificial night sky brightness.* Science Advances 2(6), e1600377; arXiv:1609.01041. https://www.arxiv.org/pdf/1609.01041
71. Negi, S., Ebr, J., Karpov, S., Eliášek, J. *Aerosol Measurement in B, V, and R Filters using Wide-field Photometry.* arXiv:2505.02122. https://arxiv.org/pdf/2505.02122
72. Varela, A. M., Bertolin, C., Muñoz-Tuñón, C., Ortolani, S., Fuensalida, J. J. (2008). *Astronomical site selection: On the use of satellite data for aerosol content monitoring.* arXiv:0810.0927. https://arxiv.org/pdf/0810.0927

**Could not verify (mentioned in the brief or the literature, but primary source not retrieved)**

- Trinquet & Vernin (2006/2007) original AXP coefficient tables. The method is described here via [14] and [32].
- Coulman et al. (1988) outer-scale formula. Cited only via [8].
- Wyngaard et al. (1971) original paper, JOSA 61, 1646. The formula is taken from [55].
- Masciadri et al. (2020) MNRAS 492, 140. Cited via [26].
- Giordano et al. (2013) ORM WRF seeing RMSE of 0.58″. Taken from the comparison table in [13].
