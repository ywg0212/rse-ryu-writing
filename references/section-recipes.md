# Section Recipes

## Title

Make the title informative and claim-bearing. Prefer titles that reveal:

- target variable or process
- sensor/platform
- core method or correction
- main novelty or improved capability

Good title shapes:

- "Correcting [confounders] improves [trait/process] estimates across [domain] from [sensor]"
- "[Method name]: a robust [resolution] [target] estimation network for [sensor/input constraint]"
- "Improving retrieval of [trait] from [sensors] by correcting for [mechanism/confounder]"

## Abstract

Use one compact contribution story, not a miniature full paper. The abstract should usually be one paragraph.

RSE/Ryu abstract sentence chain:

1. Need: why the variable matters.
2. Bottleneck: what prevents reliable retrieval, mapping, monitoring, or operational product generation.
3. New capability: what was developed and what sensor, platform, input constraint, resolution, or time period defines the novelty.
4. Core design: the few method components that make the approach work.
5. Validation: datasets, sensors, vegetation types, sites, years, climate zones, or benchmarks.
6. Main quantitative findings: the strongest improvements and metrics.
7. Mechanistic or operational explanation: why the method worked.
8. Implication: what the method enables for RSE-scale monitoring, modeling, or decision support.

Avoid symbols for common variables unless the acronym is necessary for RSE readers.

Do not include citations, long literature history, research questions, or all processing details. The Abstract should tell the reader "what is new" by the method sentence and "so what" by the final sentence.

Use paired metric compression when reporting improvements. Prefer compact parenthetical reporting over separate long sentences, for example: "LAI agreement improved from R2 = A to B and RMSE = C to D." If reporting two variables, use one sentence with two paired clauses. Include Bias, RRMSE, uncertainty, or failure cases only when they change the scientific interpretation.

For TRACE-like Abstracts, prioritize the operational capability: real-time, global, user-defined, daily, gap-free, 10 m LAI and LCC generation from Sentinel-2 on GEE. Mention the pipeline as a system-level chain, not as a full Methods paragraph. Ground validation for LAI and LCC should appear before benchmark or visual-continuity comparisons.

TRACE-like Abstract safeguards:

- Do not introduce Sentinel-2 before the monitoring need or optical-observation bottleneck is clear. A stronger opening starts from continuous vegetation biophysical trajectories, not from a sensor.
- Avoid "but", "yet", and "however" in the first two sentences. The opening should be direct and declarative, with the gap stated as a missing capability.
- State why the work matters and why the desired capability has not been achieved before naming TRACE.
- Keep validation and benchmark reporting in separate short clauses or sentences. Do not combine GBOV, KoFlux, NEON, original retrievals, gap-filled products, GPR, and MODIS into one overloaded sentence.
- Avoid generic "products" when a specific object is clearer. Prefer "maps", "trajectories", "estimates", "generation", or "LAI and LCC".
- Treat "global" as an evidence-sensitive word. If tropical or broad-climate testing is incomplete, frame the contribution as scalable or worldwide in implementation, not as fully demonstrated global performance.

Avoid overclaiming. Use "enables", "supports", "provides", or "offers a pathway" when the product has been validated but global operational deployment still depends on future use, data availability, or user implementation.

## Introduction

Build a story toward the research gap, not a literature inventory.

Before drafting, choose the main story type:

- Confounder story: retrieval is limited by canopy structure, soil background, leaf biochemistry, geometry, scale, cloud, or snow.
- Input-dependency story: high-resolution estimation is limited by coarse, uncertain, or unavailable ancillary inputs.
- Coupled-process story: variables are usually estimated separately, but the science requires internally consistent products.
- Product-generation story: retrieval methods exist, but they do not yet deliver the required spatial, temporal, operational, and variable coverage.

Write the paragraph theme sentences first. Reading only the theme sentences should show the full Introduction:

1. The variable or process matters for a clearly stated ecological, agricultural, climatic, or management need.
2. Satellite observations or models already provide a real capability.
3. One bottleneck still prevents the desired inference or product.
4. Existing method families solve only parts of the bottleneck.
5. A mechanistic or operational opportunity motivates the proposed framework.
6. The study develops, validates, and compares the proposed solution.

Use direct declarative topic sentences. Do not start most Introduction paragraphs with "despite", "although", "yet", "but", or "however". Contrast can appear in the second sentence when it explains a causal limitation.

Paragraph 1: state the monitoring need and the variable's scientific role. Define key variables only where the definition supports the need. End with the product, inference, or continuity requirement that the paper must solve.

Middle paragraphs: classify existing approaches by function and contribution. For RSE vegetation papers, useful categories include physically based models, empirical indices, hybrid methods, machine learning, data-driven flux upscaling, sensor constraints, canopy structure, soil background, atmospheric/view-geometry effects, temporal reconstruction, spatiotemporal fusion, and operational product generation.

Gap paragraph: state exactly what capability is still missing. The gap should be specific enough to test: spatial resolution, temporal frequency, variable coverage, global transferability, real-time implementation, uncertainty, or validation breadth.

Objective paragraph: state what "we developed/tested/validated/compared" only after the context has prepared it. If listing research questions, keep them aligned with the gap chain and the Results section.

Do not introduce objectives that were not foreshadowed.

## Methods

Methods paragraphs should start with what was done and why the step is needed for reproduction.

Preferred pattern:

"To [purpose], we [action] using [data/model/tool], [parameter choices], and [validation/comparison]."

Ryu guide example:

- Weak: "The spatial gaps between field observations and SNU LAI were filled by Sentinel-2 retrievals."
- Better: "To fill the spatial gaps between field observations and SNU LAI (5 km), we generated 10 m LAI maps from Sentinel-2."

RSE/Ryu Methods section chain:

1. Overall framework: give the processing chain and show how modules connect.
2. Reference data: report networks, variables, sampling support, periods, quality control, conversions, and matching logic.
3. Satellite and ancillary data: report products, collection names, bands, resolutions, dates, projections, and quality flags.
4. Preprocessing: report cloud, shadow, snow, haze, BRDF, geometry, compositing, masking, and harmonization rules.
5. Retrieval or model construction: report RTM, machine-learning model, simulated dataset, predictors, parameter ranges, prior constraints, training and testing strategy, and equations.
6. Gap filling and reconstruction: separate temporal filling, spatial filling, outlier detection, smoothing, and interpolation; report windows, kernels, thresholds, lambda values, and fallback rules.
7. Validation and benchmarking: report independent data, extraction windows, time matching windows, benchmark methods, grouping strategy, metrics, and sample exclusion rules.

Include enough detail for reproduction:

- data source, period, spatial/temporal resolution
- filtering and quality control
- model version and parameter ranges
- training/validation split
- benchmark methods
- metrics and uncertainty/statistical tests
- software or platform when relevant

Keep interpretation out of Methods. Operational rationale is allowed, but performance claims belong in Results and mechanisms belong in Discussion.

When a method is adapted from a previous study, cite the source method, summarize the essential step, and state the adaptation. Avoid repeating an entire previous Methods section unless the present study changes or depends on those details.

For code-derived descriptions, translate code into scientific operations. Keep exact thresholds, collection names, band names, kernel sizes, time windows, quality codes, and equations. Do not describe functions line by line.

Code-derived Methods must read like a paper, not like function logic. Remove programming-style conditionals, variable names, and generic code objects unless they are scientifically necessary. For example, replace "When at least one valid retrieval existed, we calculated the pixel-wise maximum value for each target band" with "For five-day intervals containing valid Sentinel-2 retrievals, we selected the maximum LAI and LCC value at each pixel."

Avoid back-to-back "If..." or "When..." sentences when describing decision rules. Convert code branches into criteria and outcomes. For example, write "TRACE retained flagged points supported by a neighboring residual in the same direction and masked unsupported isolated points before final smoothing."

For TRACE-like Methods, use a stable subsection order:

- validation data and reference products
- Sentinel-2 and ancillary data
- cloud, shadow, snow, haze masking
- BRDF correction
- LAI and LCC retrieval
- five-day compositing
- temporal and spatial gap filling
- outlier screening and Whittaker smoothing
- daily interpolation and product generation
- validation, benchmark comparison, and metrics

For TRACE validation, keep LAI and LCC evidence streams distinct. State forest and non-forest spatial windows, temporal matching windows, GPR comparison rules, MODIS use as a temporal reference when applicable, grouping by IGBP when supported by sample size, and whether outlier removal was applied before metric calculation.

## Results

Start each paragraph with what was found.

Preferred pattern:

"[Method/correction/input] improved [target] retrieval across [domain], with [metric] changing from [A] to [B] (Fig. X)."

Then report:

- direction and magnitude
- vegetation types/sites/sensors where the result holds or fails
- benchmark comparison
- figure/table citation
- uncertainty, bias, or statistical support

Do not explain why in depth. Save mechanism and implications for Discussion.

## Discussion

Use Discussion headings that answer Introduction questions. Discussion is not a Results summary; it reorganizes Results around lessons.

Paragraph pattern:

1. Lesson/theme sentence: "NIRv minimized...", "Prior knowledge alleviated...", "Pretraining improved..."
2. Mechanism: explain why using process knowledge, model behavior, or sensor physics.
3. Evidence: point back to key figures or metrics.
4. Boundary: state where the method still fails or remains uncertain.
5. Implication: connect to mapping, generalization, future sensors, or ecosystem applications.

Common RSE/Ryu discussion moves:

- explain how a correction removes confounding effects
- compare physical, empirical, hybrid, and machine-learning methods
- separate sensor effects from modeling effects
- identify when prior knowledge helps and when it may limit transferability
- state practical implications for global or high-resolution mapping

## Conclusion

Distill the Discussion into the contribution and future direction.

Use a compact structure:

1. One sentence stating what was developed or found.
2. Three to four key findings with quantitative support if available.
3. One limitation/future-work sentence.
4. One broader implication sentence.

Avoid introducing new citations or new claims.

For TRACE-like conclusions, start with the concrete capability rather than a generic method label: daily, gap-free, 10 m LAI and LCC maps from intermittent Sentinel-2 observations for user-defined regions or periods. Compress the method description to the essential logic that made this capability possible, such as quality-controlled retrieval, temporal-spatial reconstruction, residual screening, smoothing, and daily interpolation. Do not repeat the full Methods chain.

The accuracy sentence should match the actual contribution. If the strongest finding is preserved accuracy with improved temporal and spatial continuity, write "maintained or slightly improved agreement" rather than presenting the work as a large accuracy-improvement study. Include compact R2 and RMSE values only when the final table values are confirmed.

After the accuracy evidence, state the second-layer contribution: continuous seasonal trajectories and retention of 10 m Sentinel-2 spatial texture. This sentence should make clear that gap filling improved usability without erasing field-scale spatial detail.

End with a focused broader implication, such as on-demand or near-real-time monitoring of canopy structure and leaf biochemical status at field-relevant spatial resolution. Avoid long application lists unless each application has been prepared in the manuscript.

## Response Letter

Start with a short summary that says the revisions strengthened the manuscript's key findings and conclusions.

For each reviewer comment:

- answer directly in the first sentence
- state what was changed
- give line numbers if available
- quote or summarize the inserted text
- include new figures/tables when needed
- keep the response file self-contained so reviewers do not need to hunt through the manuscript
