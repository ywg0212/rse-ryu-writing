# RSE/Ryu Style Guide

## Voice

- Write with a clear scientific opinion in Introduction and Discussion, and with strict objectivity in Methods and Results.
- Prefer precise causal verbs: reduce, improve, constrain, mitigate, quantify, retrieve, validate, demonstrate, account for, explain, reveal.
- Avoid repeating the same weak or generic verb across a paragraph when a precise alternative preserves the same technical meaning. This applies to the whole paragraph, not only adjacent sentences. Watch for repeated "provide", "use", "identify", "remove", "apply", and "calculate"; replace them with actor-appropriate verbs such as flag, classify, screen, exclude, mask, retain, detect, extract, retrieve, reconstruct, estimate, or evaluate.
- Use active voice when the actor matters: "We developed...", "Sentinel-2 provides...", "NIRv minimized...".
- Apply the actor-subject-verb check before accepting a sentence. The subject must be able to perform the verb. Authors can apply, use, validate, and compare; sensors can provide observations; data layers can flag or identify pixels; thresholds can exclude pixels; masks can remove or retain pixels; algorithms can estimate variables; platforms can process workflows.
- Use the Ryu writing guide examples as fixed models for active voice. Replace "LAI was estimated using LAI-2000" with "LAI-2000 enabled us to estimate LAI..." when the instrument enables the measurement. Replace "Study site was made of multi-layer canopies" with "Multi-layer canopies formed the study site" when the ecological structure is the real subject.
- Convert passive "was used to" or "were used to" constructions when they hide an important actor or processing step. Prefer direct Methods phrasing such as "we used X to mask...", "X flagged...", "the threshold excluded...", or "the mask removed pixels flagged by X".
- Do not force active voice by creating a false actor. For example, "the mask used SCL" is weaker than "the initial mask removed pixels flagged by SCL".
- Verb variety never overrides subject-action fit. Use a different verb only when the subject can truly perform that action.
- Avoid empty intensifiers. Let metrics, mechanisms, and comparisons create force.
- Keep novelty tied to a methodological or mechanistic gap, not merely to a new dataset.

## Paragraph architecture

Every paragraph needs:

1. Theme sentence: the main claim, action, finding, or lesson.
2. Evidence sentences: citations, metrics, datasets, mechanisms, or comparisons.
3. Consequence sentence: why the point matters for the paper's objective.

Do not end a paragraph with the true topic sentence. Do not include a sentence that is not under the theme sentence.

## Abstract logic

The Abstract is a compressed contribution story, not a shortened Introduction or Methods section. It should move quickly from need to missing capability, then to the developed method, validation basis, strongest quantitative evidence, mechanism, and implication.

In RSE/Ryu abstracts, the method sentence should make the novelty visible early. The results sentence should use only the most important metrics. The final sentence should state what the work enables without introducing new evidence or unsupported scale claims.

For TRACE-like abstracts, do not jump from a general monitoring need directly to Sentinel-2 without context. Open with the importance of continuous biophysical trajectories and the optical-observation bottleneck, then introduce Sentinel-2 and TRACE. Avoid stacked "but/yet/however" turns in the opening. Treat "global" as evidence-sensitive: demonstrated global performance requires tropical and broad-climate validation, whereas GEE implementation alone supports global potential or worldwide applicability.

## Methods logic

The Methods section is an auditable processing story. It should show how data become estimates, products, comparisons, and metrics. The writing should be procedural, specific, and reproducible.

Start Methods paragraphs with purpose and action. Then report the data, model, parameter, threshold, window, equation, citation, or platform detail that lets the reader reproduce the step. Avoid promotional language and avoid explaining why a result is good.

Use causal connectors in Methods with restraint. Sentence-initial "Because" is allowed only when the reason is short and operational. When the reason is long or sounds interpretive, use the Ryu/Wan pattern: state the technical fact, then state the method consequence with "therefore", "thus", "due to", or a direct consequence sentence. This keeps Methods prose procedural rather than conversational.

Use operational rationale sparingly. It is appropriate to state why a mask, correction, compositing rule, or smoothing step was applied. It is not appropriate to claim that it improved accuracy until the Results section.

When code is the source material, convert functions into scientific operations. Keep essential parameters and assumptions, but do not translate each line of code.

## Story logic

Use theme sentences as the manuscript backbone. Before polishing details, read only the first sentence of each paragraph. Those sentences should form a direct, readable story.

Ryu's guide reduces the manuscript to five section jobs:

- Introduction: research gap.
- Methods: what we did.
- Results: what we found.
- Discussion: what we learned and how the findings fill the research gap.
- Conclusion: distilled discussion and broader implication.

Do not let one section do another section's job. Methods should not report performance, Results should not explain mechanism, Discussion should not merely repeat Results, and Conclusion should not introduce new evidence.

Common RSE/Ryu Introduction story types:

- Confounder story: a remote-sensing capability exists, but a physical, biological, geometric, or background effect limits accuracy.
- Input-dependency story: a model can estimate the target process, but it depends on inputs that limit resolution, transferability, or operational use.
- Coupled-process story: variables are usually estimated separately, but the target science requires internally consistent estimates.
- Product-generation story: clear retrievals exist, but the community needs a continuous, scalable, validated product.

Use this chain:

1. Important ecological or agricultural need.
2. Existing remote-sensing capability.
3. Specific unresolved limitation or confounder.
4. Mechanistic opportunity or methodological insight.
5. Objective/question.
6. Validation across datasets, vegetation types, sensors, time, or stress conditions.
7. Broader implication for mapping, monitoring, or model generalization.

## Common Ryu rules

- Start writing early to clarify the story.
- Make the outline from paragraph theme sentences.
- Reading only the theme sentences should reveal the complete manuscript story.
- Do not add a sentence that does not serve the paragraph theme sentence.
- Define the research gap clearly before stating objectives.
- Do not raise a new objective or question at the end of Introduction unless the literature path has prepared it.
- Cite old key papers when they define the field or mechanism.
- Use acronyms only if they recur enough to help the reader.
- Once an acronym is defined, use the acronym consistently.
- Do not start a sentence with "But", "And", a symbol, or a number.
- Spell out contractions: use "do not", not "don't".
- Do not use possessive apostrophe-s forms such as "pixel's", "sensor's", or "model's" in manuscript prose. Use "of ..." structures or compact noun phrases instead.
- Use "compared to", "related to", "similar to", "identical to", and "correspond to".
- Use "vs." rather than "vs".
- Use "take into account", not "take account for".
- Put a space between values and SI units.
- Keep statistical thresholds consistent once defined.

## Tone to aim for

Direct, confident, mechanistic, and restrained. The writing should feel like the authors know exactly which uncertainty they are removing and why that matters for high-resolution remote sensing.

## Tone to avoid

- Literature-dump openings.
- Vague novelty claims such as "few studies have investigated...".
- Results paragraphs that start with what the authors did rather than what they found.
- Discussion paragraphs that repeat figures without explaining the lesson.
- Conclusions that simply summarize instead of distilling the contribution and implication.
