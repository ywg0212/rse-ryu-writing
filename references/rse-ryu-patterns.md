# RSE/Ryu Patterns

## Novelty patterns

- "Existing [models/products/methods] rely on [input/assumption], which introduces uncertainty when [condition]."
- "However, [specific data/model/sensor constraint] still limits [target application]."
- "This raises an important question: can [target] be estimated by [reduced inputs/correction/generalized model]?"
- "To address these challenges, we [developed/enhanced/corrected/constrained]..."
- "Our approach reduces the dependence on [land cover, meteorological data, in-situ calibration, PFT-specific models] while preserving [mechanistic interpretability/generalization/high resolution]."

## Mechanistic explanation patterns

- "[Correction] mitigated the influence of [confounder] because [remote-sensing or canopy-physics mechanism]."
- "[Input ratio/normalization] became less sensitive to [canopy structure/soil background/view geometry] while retaining sensitivity to [target trait]."
- "[Hybrid method] alleviated ill-posedness by constraining [parameter space] with [prior knowledge/simulations/observations]."
- "[Deep learning/pretraining] improved generalization by exposing the model to a wider range of [vegetation types, years, stress conditions, spectra]."

## Results reporting patterns

Report quantitative comparisons with domain, metric, and benchmark:

- "Compared to [benchmark], [method] reduced RMSE by [range] across [sensors/PFTs/sites]."
- "[Method] achieved robust agreement with ground measurements ([metric values]) in [dataset]."
- "[Sensor A] outperformed [Sensor B], likely due to [red-edge bands, spatial resolution, temporal frequency]."
- "[Method] performed well in [domain], but [failure mode] remained in [specific condition]."

## Figure legend patterns

Legends should define:

- target variable and units
- panels and grouping
- datasets, sensors, sites, or vegetation types
- model variants and abbreviations
- benchmark/reference line
- metric units and statistical markings

Use concise explanatory clauses, not full Discussion.

## Remote-sensing specificity

Prefer explicit names for:

- spatial and temporal resolution
- surface reflectance vs. top-of-atmosphere reflectance
- bidirectional reflectance factor (BRF)
- red, NIR, red-edge, SWIR bands
- vegetation type or plant functional type
- validation source and period
- pixel extraction, aggregation radius, cloud threshold, and quality control

## Useful contrast frames

- high resolution vs. coarse meteorological products
- physical interpretability vs. empirical recalibration
- robust generalization vs. site-specific fitting
- canopy/soil/sensor confounding vs. target-variable sensitivity
- benchmark algorithm vs. proposed method
- normal years vs. droughts/heatwaves
- dense vegetation vs. sparse vegetation

## Claim calibration

Use strong verbs only when evidence is direct:

- "demonstrated" for validated results
- "suggests" for inferred mechanisms
- "may" for untested broader applications
- "is necessary" only when the manuscript has shown that the missing element causes failure or uncertainty

Soften claims when:

- validation sites are limited
- prior distributions use ground data from the same domain
- model transfer beyond the tested sensors is proposed
- improvements differ across PFTs, seasons, or LAI ranges
