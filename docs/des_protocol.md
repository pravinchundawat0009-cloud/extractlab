# DES Preparation Protocol — β-Alanine : Citric Acid : Water

*Solvent (DES) preparation for extraction. Written 1 December 2026 after the lab ran low on both the HBA
(β-alanine) and the HBD (citric acid monohydrate) and the working DES was too viscous to handle.*

Companion docs: [`PRD.md`](PRD.md) (project requirements) · [`BACKLOG.md`](BACKLOG.md) · [`../CHANGELOG.md`](../CHANGELOG.md)

> **Scope note.** The code in this repo is the vision/pump side of the rig and knows nothing about the solvent
> chemistry. This document is a lab protocol only — nothing in `boundary_detection.py`, `turbidity_dct.py`,
> `volume_model.py`, or the calibration tables was changed for it. See §8 for the effect the DES itself has on
> the optics, which is the one place this *does* touch the rig.

---

## 1. The original recipe, and what it actually is

| Component | Role | Mass / volume used | MW (g/mol) | Moles | wt % |
|---|---|---|---|---|---|
| β-alanine (C₃H₇NO₂) | HBA | 143.47 g | 89.093 | 1.6103 | 59.97 |
| Citric acid monohydrate (C₆H₈O₇·H₂O) | HBD | 60.83 g | 210.138 | 0.2895 | 25.43 |
| Water (added) | third component / viscosity control | 35.0 mL ≈ 34.94 g | 18.015 | 1.9393 | 14.60 |
| **Total (added)** | | **239.24 g** | | | **100** |

The citric acid monohydrate carries its own water: 60.83 g ÷ 210.138 g/mol × 18.015 g/mol = **5.215 g**, so
total water in the batch is 34.94 + 5.22 = **40.15 g (13.4 mol water per mol citric acid)**.

```text
n(β-Ala)  = 143.47 / 89.093    = 1.6103 mol
n(CA·H₂O) =  60.83 / 210.138   = 0.28948 mol
n(H₂O)    =  35.0 × 0.9982 / 18.015 = 1.9393 mol

Molar ratio  β-Ala : CA : H₂O = 1.6103 : 0.28948 : 1.9393
                             =  5.563 : 1 : 6.699
Normalised per 1 mol β-alanine:  1 : 0.1798 : 1.2043
```

So the recipe in use is **β-alanine : citric acid : water ≈ 5.6 : 1 : 6.7 (mol)**, or **60 : 25 : 15 by weight**
(the HBA is in ~5.6-fold molar excess over the acid).

> **Terminology, honestly:** with a tri-carboxylic acid as HBD and a fixed 1 : 0.18 HBA:HBD ratio, this sits well
> away from the 1 : 1 / 1 : 2 amino-acid eutectics reported in the literature, and the 1.2 mol water per mol
> β-alanine makes it a **water-containing (hydrated) DES**. That is normal and useful — the water is what keeps
> the viscosity workable — but call it that rather than a strict anhydrous eutectic, especially in the thesis.

---

## 2. The scaling problem

The original batch yields **239.24 g**, which is **179–208 mL** at ρ ≈ 1.15–1.30 g/mL, i.e. roughly **9–10×
more than the 20 mL you actually want**. That surplus is the direct cause of running short of HBA and HBD.

The fix is **proportional scaling**: every component is multiplied by the same factor, so the molar ratio — and
therefore the hydrogen-bond network that makes the mixture a DES at all — is unchanged.

```text
scale factor  k = (target volume × density) / (original batch mass)
              = (20 mL × ρ) / 239.24 g
```

Because the DES density was not measured, use ρ ≈ **1.20 g/mL** for a β-alanine/citric-acid/water system in this
composition range:

```text
m(20 mL) ≈ 20 × 1.20 = 24.0 g          k = 24.0 / 239.24 = 0.10032
```

Use **ρ = 1.20 g/mL (k = 0.1003)** as the working value. The realistic span is 1.15–1.30 g/mL, which moves the
total mass by only ±2 g (see §5); the ratio does not change. **If you have a pycnometer or an analytical balance,
weigh the 20 mL afterwards and adjust once — the balance, not this estimate, is then the reference.**

---

## 3. Target recipe — 20 mL of DES

| Component | Calculation | **Weigh out** |
|---|---|---|
| β-alanine | 143.47 g × 0.10032 | **14.39 g** |
| Citric acid monohydrate | 60.83 g × 0.10032 | **6.10 g** |
| Water (deionised) — *add last* | 34.94 g × 0.10032 | **3.50 g ≈ 3.51 mL** |
| **Expected total** | | **≈ 24.0 g ≈ 20 mL** |

Verify the ratio after weighing:

```text
n(β-Ala) = 14.39 / 89.093   = 0.16155 mol
n(CA)    =  6.10 / 210.138  = 0.02904 mol
n(H₂O)   =  3.50 / 18.015   = 0.19428 mol

β-Ala : CA : H₂O = 1 : 0.180 : 1.203   ✓ (original: 1 : 0.1798 : 1.2043)
wt %            = 59.97 : 25.42 : 14.61 ✓ (original: 59.97 : 25.43 : 14.60)
```

**Mass cut vs. the old batch: 143.47 → 14.39 g β-alanine (−90 %), 60.83 → 6.10 g citric acid (−90 %).**

---

## 4. Step-by-step procedure

**Apparatus:** analytical balance (±0.001 g), 50 mL beaker, glass rod or magnetic stirrer + stir bar,
thermometer, 10 mL measuring cylinder (for water), 20 mL volumetric flask or graduated cylinder for the final
volume check, hotplate/stirrer, parafilm.

1. **Clean and dry** the beaker, stir bar and cylinder. Moisture pickup changes the water balance, which is the
   one component the ratio is most sensitive to.
2. **Weigh the β-alanine first: 14.39 g.** It is the scarce, expensive component — if the balance drifts or you
   overshoot, you want to know before committing the acid. Record the actual mass to 0.001 g.
3. **Weigh the citric acid monohydrate: 6.10 g.** Add it to the β-alanine; mix dry with a glass rod until it is a
   uniform white powder (a dry pre-mix wets faster and avoids lumps).
4. **Add the water — 3.50 g (3.51 mL) — in 3 portions** (~1.2 mL each), stirring between additions. Do **not**
   dump it in: with this little liquid, a single addition can leave a crust that takes far longer to dissolve.
5. **Heat gently, 50–60 °C, with stirring.** β-Alanine (m.p. ~200 °C with decomposition) and citric acid dissolve
   slowly; the mixture goes through a thick, slushy phase before clearing. Keep the beaker covered with a watch
   glass to limit evaporation. Expect **20–40 min** for a clear, homogeneous, pale-amber to colourless liquid.
6. **Hold at temperature until fully clear** — no undissolved grains when a drop is viewed against a light, no
   swirl lines. A partially dissolved DES is more viscous and less reproducible than a fully formed one.
7. **Cool to room temperature** (25 °C) while stirring slowly. It will thicken as it cools; this is normal.
8. **Check the volume** in a 20 mL graduated cylinder or volumetric flask:
   - **< 20 mL** → it lost water to evaporation; top up to 20 mL with deionised water (**this slightly dilutes the
     ratio** — note it in the lab book).
   - **> 20 mL** → nothing to do at 20 mL scale; just record the actual volume and use it as the batch yield.
     Do *not* boil it down — heating drives off water and concentrates the mixture, which raises viscosity.
9. **Record:** actual masses of all three components, final volume, final temperature, appearance, and stirring
   time. Add to the lab book under a batch ID (e.g. `DES-20261201-A`).
10. **Store** in a tightly capped amber bottle at room temperature. Inspect before each use: discard if there is
    crystallisation (β-alanine or citric acid coming back out of solution), phase separation, or mould growth.
    Because there is no preservative, keep batches small — which is the whole point of the 20 mL scale.

**Target acceptance criteria for the batch:**

| Check | Pass condition |
|---|---|
| Appearance | Clear, homogeneous, no crystals or graininess |
| Colour | Colourless → pale yellow; a dark amber/brown colour means overheating or caramelisation |
| Flow | Flows under its own weight when the bottle is tipped; no gel lumps |
| Volume | 19.5–21 mL at 25 °C |
| Mass balance | Total within ±0.1 g of 24.0 g (before any top-up) |

---

## 5. Sensitivity to the density you assume

The recipe scales linearly with the assumed density. All rows keep the ratio **1 : 0.180 : 1.204** exactly.

| ρ assumed (g/mL) | 20 mL mass | k | β-alanine | Citric acid·H₂O | Water |
|---|---|---|---|---|---|
| 1.15 | 23.00 g | 0.09614 | 13.79 g | 5.85 g | 3.36 mL |
| **1.20 (working)** | **24.00 g** | **0.10032** | **14.39 g** | **6.10 g** | **3.51 mL** |
| 1.25 | 25.00 g | 0.10450 | 14.99 g | 6.36 g | 3.65 mL |
| 1.30 | 26.00 g | 0.10868 | 15.59 g | 6.61 g | 3.80 mL |

**Per mL of DES at ρ = 1.20** (scale to any volume you need):

| Volume | β-alanine | Citric acid·H₂O | Water |
|---|---|---|---|
| 5 mL | 3.60 g | 1.53 g | 0.88 mL |
| 10 mL | 7.20 g | 3.05 g | 1.75 mL |
| **20 mL** | **14.39 g** | **6.10 g** | **3.51 mL** |
| 25 mL | 17.99 g | 7.63 g | 4.38 mL |
| 50 mL | 35.98 g | 15.26 g | 8.76 mL |
| 100 mL | 71.96 g | 30.51 g | 17.52 mL |

**How much DES your remaining stock can make** (whichever of β-alanine / citric acid runs out first — the table
is limited by β-alanine):

| β-alanine in stock | Max DES volume | Citric acid·H₂O needed |
|---|---|---|
| 5 g | 6.9 mL | 2.12 g |
| 10 g | 13.9 mL | 4.24 g |
| 15 g | 20.8 mL | 6.36 g |
| 20 g | 27.8 mL | 8.48 g |
| 25 g | 34.7 mL | 10.60 g |

Sanity check the acid side too: 1 g of β-alanine needs 0.42 g of citric acid monohydrate, so a stock of *X* g
β-alanine needs only 0.42 *X* g of the acid. Since the acid is usually the more plentiful of the two, β-alanine
will almost always be the limiting reagent — plan around it.

---

## 6. Viscosity: what is causing it, and the levers

If 20 mL of the recipe above is still too thick to pipette or pump comfortably, use these in order of preference.
**Only the first option keeps the molar ratio intact.**

| # | Change | How much | Effect on ratio | Notes |
|---|---|---|---|---|
| 1 | **Add water** (still the same recipe, just wetter) | +5 wt % of total: **+1.20 g ≈ +1.20 mL** for a 24.0 g batch | Ratio shifts: water 1.204 → **1.62 mol per mol β-Ala**; wt % 57.1 / 24.2 / 18.7 | Cheapest, no re-formulation. Dilutes the DES character and changes polarity/extraction selectivity — re-check recovery. |
| 2 | **Warm to 35–40 °C before/while using it** | — | None | Viscosity of these mixtures drops steeply with temperature. Keep the line and vessel warm; check that the target analyte is not heat-sensitive. |
| 3 | **Lower the β-alanine fraction** (move off the ratio) | e.g. 1 : 0.30 : 1.2 β-Ala:CA:H₂O | **Changes the mixture** — no longer the same solvent | Uses less β-alanine, and less viscous, but you are no longer reproducing the earlier batches. Treat as a *new* formulation and re-validate. |
| 4 | **Change the HBD** (e.g. lactic acid, glycerol, ethylene glycol) | — | New system | Low-viscosity HBDs are the usual literature answer, but it is a different solvent with different selectivity — needs its own optimisation, not a drop-in swap. |

**Recommendation:** do option 1 *only after* you have measured how the current 20 mL batch behaves at room
temperature, and note the actual water content in the lab book. Keep the water addition at or below ~5 wt %
(the "hydrated DES" region) so the mixture does not quietly become a plain aqueous solution — above roughly
30–40 wt % water, the eutectic structure is largely gone and calling it a DES stops being defensible.

---

## 7. Practical notes

- **Weigh, don't scoop.** β-alanine is fluffy and static-prone; the 14.39 g is a target, and the *recorded*
  mass is what matters. Recompute the ratio from the actual masses if you are more than ±0.5 % off.
- **Water last, in portions.** With only 3.5 mL of liquid, the order of addition controls whether you get a
  homogeneous liquid or a crust.
- **Do not overheat.** Above ~80 °C the mixture darkens (citric acid caramelisation / β-alanine degradation) and
  the colour will confound the optical interface detection downstream (§8).
- **Cap it.** These mixtures are hygroscopic; an uncapped beaker drifts upward in water content over a session,
  which changes viscosity *and* selectivity between runs.
- **One batch, one lab-book entry.** Batch-to-batch variation in a hand-made DES is the largest uncontrolled
  variable in the experiment.

---

## 8. Impact on the extraction rig (this repo)

The solvent change is not purely chemical — the vision system sees a different scene:

1. **Interface polarity.** A β-alanine/citric-acid/water DES is denser and far more polar than the vegetable oil
   in the current water–oil target pair. If the DES replaces the aqueous phase, the *direction* of the refractive
   index and brightness step at the interface can invert, which is exactly what
   `boundary_detection.py` keys on (`np.gradient` of row-wise mean brightness, `argmax(abs(...))` — the sign is
   discarded, so a flip usually still detects, but the ROI and confidence threshold should be re-checked).
2. **Turbidity / clarity.** A darker DES (from overheating, §4 step 5) shifts the DCT sharpness metric in
   `turbidity_dct.py` and can mislabel a clear batch as "turbid". Record the batch colour with each run.
3. **Refractive index & meniscus.** A viscous, high-index lower phase produces a different meniscus shape, which
   changes the apparent boundary height — re-run `analyze_real_photo.py` on a still of the new system and compare
   the detected `boundary_y` against a measured value before trusting the calibration.
4. **Volume calibration.** The existing points in `records/calibration_points*.json` were taken with the old
   liquids. The funnel geometry does not change, but meniscus position vs. volume does; a re-calibration pass is
   the honest step before using `volume_model.py` with DES.

Until (3) and (4) are re-validated, treat the detected interface as qualitative for DES runs.
