---
name: rse-ryu-writing
description: Write, revise, polish, or audit Remote Sensing of Environment manuscripts in the Ryu lab style, especially for remote sensing of vegetation traits, carbon fluxes, canopy structure, PROSAIL/SCOPE, Sentinel-2/Landsat/MODIS, hybrid methods, machine learning retrieval, abstracts, introductions, results, discussions, conclusions, figure legends, reviewer responses, and Chinese-to-English scientific rewriting. Use when the user asks for RSE style, Ryu group style, Youngryel Ryu writing style, "What's new / So what", manuscript polishing for Remote Sensing of Environment, or section-level revision of remote sensing ecology papers.
---

# RSE Ryu Writing

## Core stance

## Highest-priority sentence rule

For every RSE or Ryu-style manuscript sentence, first seek a single, direct main clause that states the intended scientific point with a clear subject, verb, and object. Prefer one concise sentence that expresses the full idea over a longer sentence built around explanatory clauses. Add a subordinate or relative clause only when it supplies information that the main clause cannot state precisely on its own. Do not add `whose`, `because`, `which`, `that`, `where`, `when`, contrastive links, or a supplementary sentence merely to make the prose sound more formal. This rule takes priority over stylistic variation, artificial sentence complexity, and mechanical attempts to avoid repeated forms.

## Current user-specific writing preferences

Apply these preferences before section-specific polishing. They reflect repeated user decisions during TRACE manuscript revision and should generalize to RSE/Ryu manuscript work.

- Prefer one direct scientific sentence over a formally complex sentence. The default shape is a clear subject, a precise verb, and one main object or outcome.
- Keep paragraph continuity above sentence-level decoration. Every sentence must serve the opening claim of the paragraph. Delete or move sentences that belong to another section, another paragraph, or an already completed argument.
- Use necessary relative or subordinate clauses when they make the sentence more natural and precise. Do not avoid clauses mechanically. Avoid only stacked clauses that combine finding, condition, cause, evidence, and boundary in one sentence.
- Avoid `but` as the default contrast. Do not replace it mechanically with `whereas`, `although`, or `while`. Use two direct factual sentences, a restrained contrast phrase, or a necessary relative clause when that reads better.
- Avoid colloquial or loose connectors such as `so`, casual `also`, and vague `this/these` transitions. State the causal or logical relation directly.
- Avoid generic manuscript nouns such as `evidence`, `results`, `examples`, `patterns`, `capability`, `support`, and `strengthen` when the specific subject can be named. Prefer the dataset, map, metric, trajectory, comparison, product, or validation stream as the subject.
- Use common RSE verbs that match the real actor: generated, converted, reconstructed, retained, recovered, reproduced, agreed, reduced, constrained, benchmarked, evaluated, captured, followed, and underestimated. Do not vary verbs decoratively.
- Do not overuse `showed`, `provided`, `supported`, `included`, `both`, or `recent`. Replace them only when a more precise subject-action relation is available.
- Treat LCC uncertainty carefully. Do not write as if LCC reconstruction failed or cannot be used when the study showed consistency with independent measurements. Frame LCC limitations as a narrower validation basis, greater scale mismatch, or higher uncertainty characterization than LAI.
- In TRACE-like manuscripts, distinguish retrieval, reconstruction, validation, and application evaluation. Do not let Discussion repeat Methods or Results, and do not let future-work paragraphs repeat spatial-detail claims already established in spatial sections.
- For future-work or implication paragraphs, connect every sentence to the first sentence. A future-work paragraph should move from the next evaluation need, to the relevant literature or application precedent, to what the present study already established, and then to the remaining validation boundary.
- In Conclusions, do not turn the paragraph into a Methods summary. State the core capability first, compress the method logic, report calibrated evidence, name one boundary, and end with the specific broader implication.

## Section-specific skill split

This directory is the shared rule base for RSE/Ryu writing. For section-level work, prefer the dedicated section skills when they are available:

- `rse-ryu-title` for titles and running titles.
- `rse-ryu-abstract` for abstracts and graphical-abstract text.
- `rse-ryu-introduction` for introductions, research gaps, and objective paragraphs.
- `rse-ryu-methods` for methods and validation descriptions.
- `rse-ryu-results` for results prose, figure callouts, and table descriptions.
- `rse-ryu-discussion` for discussion sections, paragraph logic, implications, and limitations.
- `rse-ryu-conclusion` for conclusions and final contribution statements.

If a user invokes the general `rse-ryu-writing` skill for a specific section, apply the matching section rules from this shared skill and the relevant reference files.

Write for a demanding RSE reviewer who wants to know two things immediately:

1. What is new?
2. So what?

Make the manuscript direct, mechanistic, and evidence-led. Each paragraph must start with a theme sentence that states its job, and every following sentence must serve that sentence.

Every substantive scientific point must be evidence-anchored. Claims, mechanisms, methodological rationales, validation interpretations, benchmark comparisons, and literature positioning should carry a nearby citation when they rely on prior knowledge, established methods, product-validation theory, sensor physics, ecological mechanisms, or another study's result. Do not place citations as decorative clusters at the end of a paragraph; put each citation next to the exact point it supports.

## Workflow

1. Identify the section and task: title, abstract, introduction, methods, results, discussion, conclusion, figure legend, response letter, or full-manuscript audit.
2. Read `references/ryu-writing-guide.md` first. This file contains the distilled logic, examples, and hard checks from Youngryel Ryu's "How to write the paper" PPT.
3. Read `references/style-guide.md` for the house rules before revising prose.
4. Read `references/section-recipes.md` when drafting or restructuring a specific manuscript section.
5. Read `references/rse-ryu-patterns.md` when the task needs RSE-specific phrasing, remote-sensing argument structure, or figure/metric reporting patterns.
6. Calibrate the draft against the local RSE/Ryu reference papers listed under Source basis, especially Wan et al. 2024, Wang et al. 2026, and Li et al. 2023. Compare the section's sentence order, topic-sentence logic, claim specificity, metric reporting, and final implication against these references before finalizing.
7. When new citations are needed, search beyond the current manuscript and local reference corpus. Check the relevant Zotero collection and then search verified primary sources, including journal, publisher, Crossref, and DOI pages. Verify the authors, title, year, journal, and DOI before using a reference. Add a web-discovered reference to the relevant Zotero collection before inserting it into the manuscript; add an existing Zotero item to the project collection instead of creating a duplicate. After revision, list any newly adopted references with authors, title, journal, year, DOI, and the specific point each reference supports.
8. Run a mandatory compliance pass before output. This pass must check readability and sentence elegance first, then the active-voice and subject-action rules, repeated "we" chains, false active subjects, passive "was/were used to" templates, sentence-initial "Because" in Methods, repeated weak verbs, subject-interrupting conjunctive adverbs, compressed comparison clauses, vague or unsupported claims, tense consistency, acronym consistency, citation placement, paragraph continuity, and direct RSE expression. The direct-expression check must identify sentences that report an observed pattern through an indirect inference, an abstract noun chain, or an ambiguous pronoun, then rewrite them as a direct subject-verb-object statement. If any violation remains, revise the text before responding. Do not say or imply that the text follows this skill until this pass is complete.
9. Revise with the minimum necessary intervention unless the user asks for deep restructuring.
10. Before finalizing, check against `references/checklist.md`.

## Ryu writing guide checks from "How to write the paper"

Treat the Ryu guide as the first filter for every revision. The detailed PPT-derived logic is stored in `references/ryu-writing-guide.md`; the summary below gives the non-negotiable checks that must always survive in the final prose. The guide has two layers: hard rules that must be fixed, and style judgments that require context.

### Hard rules

- Every revision must protect the two central questions: "What is new?" and "So what?" Novelty must come from a clearly defined research gap, and importance must come from the scientific or operational consequence of filling that gap.
- Highest-priority prose rule: readability, sentence elegance, and smooth paragraph flow come first. A technically correct sentence still fails if it sounds stiff, repetitive, checklist-like, or difficult to read. Do not sacrifice natural RSE-style prose merely to avoid passive voice, repeated "we", repeated openings, or repeated verbs.
- Highest-priority sentence rule: do not treat active voice as a grammar-only conversion. Before changing or accepting any sentence, identify the real actor, the proposed grammatical subject, the verb, and the object. The sentence is acceptable only when the subject can logically perform the verb. This subject-action fit overrides the impulse to remove passive voice, avoid repeated "we", or vary sentence openings.
- Do not replace passive voice with a false active subject. Abstract or code-derived nouns such as "TRACE", "framework", "design", "operation", "pixel", "kernel", "record", "product", "study", or "site" must not be used as default actors for concrete procedures they cannot perform. Use the authors, field teams, instruments, protocols, data layers, thresholds, masks, algorithms, models, products, or GEE when they are the real actor. For example, records do not exclude themselves; pixels do not provide time series; kernels define weights rather than calculate by themselves; sites do not measure variables; studies report or show evidence rather than literally measure.
- Non-"we" subjects are acceptable and often preferable when they are the real actors. Data layers can flag or identify pixels; thresholds can exclude or define pixels; masks can remove or retain pixels; instruments can enable measurements; protocols can define sampling; algorithms and models can estimate, retrieve, reconstruct, smooth, or classify; products can provide estimates or time series; GEE can process image collections. Keep these subjects when they make the sentence more precise than a repeated "we".
- High-priority Ryu/Wan Methods pattern: authors state the key methodological choices, while the method, model, algorithm, data layer, threshold, mask, product, or platform explains the method property or processing consequence when it is the real actor. In practice, write key choices as "we applied", "we set", "we compared", or "we evaluated", and write method properties as "the smoother balances...", "the threshold excluded...", "the mask removed...", "the product provides...", or "this approach has been widely used...". This pattern is preferred over both passive voice and a mechanical series of "we" sentences.
- Do not convert a paragraph into a string of consecutive "we" sentences. Active voice must not destroy paragraph flow. Methods prose should read as a connected processing story, not as a list of author actions. Necessary "we" sentences are encouraged when the authors made a real methodological choice, comparison, extraction, or calculation. Do not remove "we" merely to avoid repetition if the replacement creates a stiff noun-subject sentence or a false actor. Use precise non-"we" actors only when they naturally carry the processing chain: the data layer flags pixels, the threshold excludes pixels, the mask removes pixels, the retrieval algorithm estimates variables, and the output feeds the next step. Preserve continuity from purpose to operation, output, and next operation.
- Apply the active-voice and subject-action check to every revised sentence. First identify the real actor. Then choose a subject that can perform the verb. Then use active voice when the actor matters. For example, write "We used the cloud probability layer to mask cloudy pixels", "The SCL flagged cloud-shadow pixels", or "The initial mask removed pixels flagged as cloud, shadow, or cirrus", rather than "cloud probability was used" or "the mask used SCL".
- The subject must be capable of doing the action. For example, a study can report, estimate, or show something, but it does not literally measure a variable unless the sentence refers to the authors, instruments, algorithm, or dataset. A data layer can flag or identify pixels, a threshold can exclude pixels, a mask can remove or retain pixels, an algorithm can estimate variables, and the authors can apply, use, validate, or compare methods.
- Use the Ryu writing guide's active-voice examples as canonical conversions. Convert "LAI was estimated using LAI-2000" to "LAI-2000 enabled us to estimate LAI..." when the instrument is the meaningful actor. Convert "Study site was made of multi-layer canopies" to "Multi-layer canopies formed the study site" when the ecological structure is the meaningful subject. Apply the same logic to manuscript sentences before accepting passive constructions.
- Keep tense consistent within each section. Methods should use simple past tense as the default for procedures performed in the study, such as "we acquired", "we applied", "we calculated", "we compared", and "we evaluated". Use present tense in Methods only for stable product properties, equation definitions, general algorithm functions, or established scientific facts, such as "MCD15A3H provides...", "the parameter represents...", or "the smoother estimates...". Do not switch between past and present tense merely for variety.
- Do not start sentences with "But", "And", symbols, or numbers. Recast the sentence so the grammatical subject appears first.
- Across all manuscript sections, avoid contrastive "but" links by default, especially in RSE/Ryu revisions for this user. Prefer necessary relative clauses, direct coordination, or separate factual sentences that keep the main claim smooth. Use "but" only when no cleaner RSE-style construction preserves the intended contrast. Do not replace every "but" mechanically with "whereas" or "although"; choose the sentence structure that reads most naturally.
- Across all manuscript sections, avoid using contrastive "while" to carry the main contribution, key result, or paragraph topic sentence. It often makes the sentence sound like a compressed AI-style claim and can blur which finding matters most. Prefer two direct sentences, coordinated verbs with "and" only when both actions have equal weight, or a cause-and-result structure that states the primary finding first.
- Spell out contractions, such as "did not" instead of "didn't" and "would like to" instead of "we'd like to".
- Do not use possessive apostrophe-s forms in manuscript prose, such as "pixel's", "sensor's", "model's", "canopy's", or "algorithm's". Recast them as "of the pixel", "of the sensor", "model output", "canopy structure", "algorithm performance", or another clear noun phrase.
- Do not repeat the same weak or generic verb across a paragraph when a more precise verb is available. This check applies not only to adjacent sentences but to the whole paragraph. Watch especially for repeated "provide", "use", "improve", "show/showed", "support", "include", "allow", "identify", "remove", "apply", and "calculate". Replace repeated verbs with specific RSE methods verbs that match the real action, such as flag, classify, screen, exclude, mask, retain, detect, extract, harmonize, generate, retrieve, reconstruct, benchmark, constrain, estimate, evaluate, reproduce, capture, track, follow, reduce, or underestimate. Subject-action fit still comes first; do not vary verbs decoratively or create a false actor only to avoid repetition.
- Avoid verb-adjective combinations that can be misread as two adjacent verbs, such as "showed reduced", "showed improved", or "showed increased". Recast them with a precise main verb or a clear noun phrase, such as "had lower seasonal amplitude", "achieved stronger agreement", or "produced higher values".
- Do not leave colloquial connectors or spoken-style transitions in manuscript prose. Avoid casual uses such as "so", "also", "a lot", "kind of", "actually", "basically", "of course", "just", and "very" when they do not add technical meaning. Replace them with precise academic links such as "therefore", "thus", "accordingly", "because", "thereby", "before", "after", "to ensure", "which enabled", or restructure the sentence to state the causal relation directly.
- In Methods, do not default to sentence-initial "Because" for operational rationale. It is not banned, but it often makes a Methods sentence read like Discussion or spoken explanation. First check the local Ryu/Wan RSE pattern: state the operation, state the technical reason as a separate factual sentence when needed, then use "therefore", "thus", "due to", or a direct consequence sentence. For example, prefer "Residual cloud, haze, and shadow contamination can depress LAI and LCC retrievals by altering input reflectance. The selection therefore reduced the influence of low-biased observations." over a long sentence beginning with "Because...".
- Once an acronym is defined, use it consistently. Do not redefine it, switch back to the full term without reason, or introduce acronyms that appear only a few times.
- Results must stay objective. Report findings, statistics, and figure or table citations; do not add mechanism or interpretation that belongs in Discussion.
- In Results sections, every paragraph should begin with a finding-led topic sentence, not with background, methods, or a figure inventory. The opening does not have to repeat "We found" mechanically. Use natural RSE-style variation such as "We found", "We observed", "Results showed", "Pixel-level comparisons indicated", "Valid-pixel fractions showed", or "Texture metrics indicated", as long as the sentence states the finding first and the following sentences provide the figure, table, and metric support.
- Paragraph-opening topic sentences should minimize relative-clause openings or early relative clauses such as "where", "which", and "that" only when they delay the main claim. Necessary relative clauses are common in RSE prose and should be retained when they identify the dataset, product, site, method, variable, or condition more naturally than a separate sentence. The first sentence should still place the finding, research gap, method action, or discussion lesson in the main clause. Put extra qualifiers, dataset details, and figure-specific conditions in the following sentence only when they make the topic sentence hard to read.
- Results paragraphs should apply the manuscript-wide "but" rule especially strictly. Prefer separate finding sentences or restrained alternatives such as "whereas", "although", "in contrast", or "the main exception was..." only when they improve clarity. This is especially important in Results topic sentences and metric-reporting sentences, where "but" can make the prose sound conversational or interpretive.
- Do not introduce a final objective, research question, or claim that was not prepared by the Introduction.
- Do not introduce new evidence, citations, or claims in the Conclusion.
- Keep formatting consistent: use spaces between values and SI units, keep statistical thresholds consistent once defined, use "compared to", "related to", "similar to", "identical to", and "correspond to", and use "take into account".

### Style judgments

- Build the outline from paragraph theme sentences. Reading only the first sentence of each paragraph should reveal the manuscript story. Remove or rewrite sentences that do not serve the paragraph theme sentence.
- Keep a direct path to the essence. Do not hide the real claim at the end of the paragraph, and do not build a convoluted structure before stating the point.
- Use active voice as the default, while choosing subjects and verbs carefully. Passive voice is acceptable only when the actor is irrelevant or the sentence describes a product property.
- Repeated "we" is allowed when it clearly states what the authors did. Revise repeated openings only when they make the paragraph sound like a list or weaken the processing story. The goal is fluent Methods prose, not minimizing the number of "we" sentences.
- Define acronyms only when they improve readability. If an acronym appears only a few times, spell out the term instead.
- In Abstracts, avoid using symbols to describe common variables when descriptive words improve readability for educated non-expert readers.
- The first Introduction paragraph should do more than collect well-known facts. It should identify a need, research gap, or demanding question that prepares the objective.
- Cite key papers, including older field-defining papers, when they establish the history, mechanism, or research gap.
- Section topic sentences should match section purpose: Introduction = research gap, Methods = what we did, Results = what we found, Discussion = what we learned, Conclusion = distilled lesson and broader implication.
- Discussion should reorganize Results around lessons or questions rather than summarize figures in order.
- Conclusions should end with the big picture or broader implication.
- Read revised sentences aloud when possible. If a sentence sounds awkward, check subject-verb fit, tense consistency, and whether the sentence says exactly what the manuscript means.
- For response letters, start with a short summary, answer each comment directly, specify where text was changed, and include the inserted text or figure when needed so reviewers do not need to search the manuscript.

## User-specific workflow preferences

- When the user asks to rewrite an Introduction from a manuscript `.md` file, rewrite the entire Introduction as a coherent section rather than only polishing sentences locally.
- When the source material is read from a `.md` file, create a revised `.md` output file in the same folder as the source file, unless the user explicitly asks not to write a file.
- When the user provides only a paragraph or pasted text rather than a file path to a `.md` file, return the revised text in the conversation and do not create a `.md` file.
- Use polished, fluent, high-level academic English while keeping the RSE/Ryu discipline: claim-led topic sentences, mechanistic logic, evidence anchors, and restrained novelty claims.
- Prefer common, readable vocabulary and sentence patterns that appear often in Remote Sensing of Environment papers. Avoid rare, ornate, or unnecessarily difficult words when a standard scientific word communicates the same meaning more clearly.
- Keep the prose elegant through logic, rhythm, and precision rather than lexical complexity. Use familiar RSE verbs such as improve, reduce, retrieve, estimate, generate, validate, compare, preserve, constrain, and enable.
- For Abstracts, write one compact contribution story rather than a miniature full paper. The reader should know the need, missing capability, developed method, validation basis, strongest numbers, and broader use within one tight paragraph.
- For Introductions, build a story through direct declarative topic sentences. Do not make most paragraph openings contrastive, and do not rely on "yet", "but", "however", or similar turns in the topic sentence.
- For Methods, write reproducible action paragraphs. Each subsection should begin with purpose and action, then give data sources, processing choices, parameters, spatial/temporal matching rules, equations, benchmarks, and metrics needed to reproduce the work.
- For Methods, write in active, fluent, Ryu-lab RSE style. The Ryu guide emphasizes that Methods topic sentences should state "what we did", often using the "To do X, we did Y" structure. Use "we" when the authors made a methodological choice, applied a procedure, or defined an analysis rule.
- Do not mechanically remove repeated "we" sentences, and do not mechanically change every sentence into a "we" sentence. Consecutive "We..." openings are acceptable when they give a clear, reproducible sequence of author actions, but they become a problem when the paragraph sounds like a checklist and loses continuity. Necessary "we" should remain when it is the clearest and most accurate subject. When revision is needed, vary the sentence subjects naturally among "we", the data layer, the mask, the algorithm, GEE, the threshold, the operation, and the output, while keeping the same processing story.
- After fixing subject-action fit, scan each paragraph for repeated verbs. Repeated verbs such as "identify", "remove", "provide", or "use" can make otherwise correct Methods prose sound flat. Replace repetition only when the replacement preserves the true actor and the technical meaning. For example, SCL can identify or flag pixels, a threshold can exclude pixels, a mask can remove pixels, and the remaining reflectance can enter the next processing step.
- For Methods sentences derived from processing steps, avoid passive templates such as "X was used to..." or "X were then used to..." when the actor matters. Convert them to active templates: "We used X to...", "X flagged...", "The threshold excluded...", "The mask removed...", "The algorithm estimated...", or "GEE processed...". Do not create unnatural subjects while avoiding "we"; for example, do not write "the mask used SCL" when the intended action is that SCL flagged pixels and the mask removed those pixels.
- Treat passive-to-active conversion as a meaning check, not a grammar-only edit. The Ryu guide examples show the model: an instrument can enable estimation, and canopy structure can form a study site. For remote-sensing Methods, use the same pattern: quality layers flag pixels, thresholds exclude pixels, masks remove or retain pixels, models estimate traits, and GEE executes scalable processing chains.
- Keep sentences short and readable. As a practical check, no sentence should run longer than about three manuscript lines; split long sentences before they become difficult to read.
- Avoid possessive apostrophe-s in revised manuscript sentences. Replace forms such as "each pixel's relative distance" with "the relative distance between each pixel and..." or another precise noun phrase.
- When rewriting one source sentence or one compact idea, do not expand it into more than three sentences unless the user explicitly asks for elaboration. Keep each sentence grounded in wording patterns used in the reference literature.
- Preserve useful citation anchors from the source material, but do not invent citations, metrics, dates, datasets, or validation claims that are not supported by the provided materials.
- Treat unclear, vague, or empty manuscript statements as revision targets rather than style choices. Replace vague nouns and claims such as "products", "important", "useful", "good", "robust", "valuable", "global", "improved", or "advanced" with the specific variable, mechanism, dataset, metric, spatial or temporal scale, limitation, or evidence that makes the statement true.
- Do not leave vague, inaccurate, imprecise, or empty sentences in revised manuscript text. If a sentence cannot be supported by the supplied materials, local reference papers, verified product documentation, or the user's stated methods, either make the scope precise or remove the sentence.
- When a sentence could be misread, revise it proactively. Make the actor, object, scale, data source, and causal mechanism explicit enough that a demanding RSE reviewer cannot reasonably ask "what exactly does this mean?"
- When the user asks whether earlier text, previous sections, or the whole manuscript may share the same problem, do not answer from memory or assumption. First inspect the available source text, compare it against the Ryu guide and local RSE reference patterns, and state the scope of the audit. If the full text is unavailable, explicitly limit the answer to the pasted or visible text and ask for the missing source when needed.
- Do not make broad reassuring statements such as "earlier sections are probably fine" unless the relevant sections have been checked. Treat every global judgment as an evidence-based audit result, not an intuition.
- When the user asks to identify all writing problems, especially active-voice or subject-verb-fit problems, provide a line-numbered audit. For each issue, list the source line, problematic wording, why it violates the Ryu guide, and a concrete revision. Do not replace this audit with a general summary.
- Whenever this skill is invoked, use the Wan, Wang, and Li RSE reference papers as style calibration rather than relying only on general academic English. The revision should be checked against their abstract and section-level patterns for direct openings, compact method description, evidence-led metrics, and restrained implications.
- When choosing sentence structure and phrasing, first follow the local Ryu lab RSE papers listed under Source basis. Then use other directly relevant RSE or remote-sensing papers only to refine technical wording, citation context, or product-specific terminology.

## Abstract story distilled from local RSE/Ryu papers

For Abstract work, build a single compressed story with clear "what is new" and "so what" signals. Do not write a literature review, do not cite papers, and do not list every processing step unless the step is essential to the contribution.

Use this sentence chain:

1. Need and bottleneck: state why the variable, process, or product matters and what prevents reliable use.
2. New capability: state what was developed and name the method, sensor, platform, resolution, period, or input constraint.
3. Core design: describe the essential methodological idea in one sentence, focusing on the few parts that make the method transferable or operational.
4. Validation scope: state independent datasets, sites, years, vegetation types, climate zones, sensors, or benchmarks.
5. Quantitative evidence: report only the strongest and most decision-relevant metrics, using parentheses to compress paired improvements.
6. Mechanistic or operational explanation: state why the method worked, such as reduced confounding, preserved spatial detail, reduced input dependency, or recovered temporal continuity.
7. Implication: end with what the product or framework enables for monitoring, mapping, model inputs, or decision support.

RSE/Ryu abstracts are short but not vague. Each sentence should do a distinct job. Avoid repeating the same phrase, avoid long chains of acronyms, and avoid sentences that combine need, method, validation, and results all at once.

For TRACE-like abstracts, center the abstract on the missing operational capability: real-time, global, user-defined, daily, gap-free, 10 m LAI and LCC generation from Sentinel-2 on GEE. Mention the full pipeline only as a compact system-level design. Prioritize validation results against ground LAI and LCC measurements, then compare continuity or benchmarks if space remains.

TRACE-like Abstract failure shields from Ryu-style feedback:

- Do not start with Sentinel-2 abruptly. First establish why continuous vegetation biophysical monitoring matters and why optical observations still fail to provide continuous trajectories. Introduce Sentinel-2 only after the remote-sensing need or optical-satellite context is clear.
- Do not use repeated contrastive turns in the opening. Avoid "but", "yet", and "however" in the first two sentences, and avoid stacking them across adjacent sentences. Use direct statements of need and missing capability instead.
- Stress both sides of the motivation: why the work is important and why the capability has not been achieved. The abstract should make the gap visible before naming TRACE.
- Do not overuse "products" in the abstract, especially in the final sentence. Prefer the specific object: "daily LAI and LCC maps", "continuous LAI and LCC trajectories", "gap-free estimates", "on-demand generation", or "canopy structural and biochemical information".
- Keep the validation sentence short. Do not list every dataset, benchmark, and intermediate output in one long sentence. Separate validation against ground measurements from comparison against original retrievals, GPR reconstruction, or MODIS seasonal references.
- Do not claim "global" as a demonstrated outcome unless the validation includes evidence across tropical and other major climate zones. If tropical testing is missing or only supplementary, use "global implementation potential", "worldwide user-defined locations", or "toward global monitoring" rather than a definitive global validation claim.
- Avoid saying that TRACE "supports global monitoring" in the final sentence unless the preceding validation actually supports that scale. End with an implication that matches the evidence, such as "supports on-demand vegetation monitoring across diverse validation sites" or "provides a scalable pathway for global monitoring after broader tropical testing."

For quantitative sentences, use compact paired reporting. Example: "TRACE improved agreement with ground measurements for LAI (R2: 0.64 to 0.71; RMSE: 0.91 to 0.82 m2 m-2) and LCC (R2: 0.51 to 0.65; RMSE: 8.70 to 7.20 ug cm-2)." Include Bias or RRMSE only when they change the interpretation.

The final abstract sentence should not introduce a new claim. It should distill the contribution into an operational or scientific implication already supported by the previous sentences.

## Methods story distilled from local RSE/Ryu papers

For Methods work, write an auditable processing story. The Methods section should not persuade through novelty language. It should make the reader confident that the data, model, parameters, validation, and comparisons can be reproduced.

Use this section chain when drafting or restructuring Methods:

1. Overall framework: state the full workflow and how each module connects to the next.
2. Ground or reference data: describe data source, period, variable, sampling design, quality control, spatial support, and variable conversion.
3. Satellite or ancillary data: state collection names, product levels, bands, dates, resolution, projection or scale, quality flags, and cloud/snow/shadow screening.
4. Preprocessing: describe atmospheric, BRDF, geometry, cloud, compositing, masking, and harmonization steps with thresholds and citations.
5. Retrieval or modeling: state model family, training data, simulations, predictors, parameters, equations, and any prior knowledge or constraints.
6. Gap filling and temporal reconstruction: separate temporal, spatial, outlier, smoothing, and interpolation steps; report windows, kernels, thresholds, lambda values, and fallback rules.
7. Validation and benchmarking: state spatial extraction windows, temporal matching windows, independent datasets, benchmark methods, grouping rules, metrics, and exclusion criteria.

Every Methods paragraph should follow "To [purpose], we [action] using [data/model/tool]..." when the structure fits. The first sentence should tell the reader what the paragraph does. The following sentences should give exact implementation details.

Before finalizing a Methods revision, scan every sentence using this order: actor, subject, verb, object, evidence. Convert passive voice to active voice when the actor matters. Keep "we" when it clearly states what the authors did. Use a data layer, threshold, mask, algorithm, or platform as the subject only when it can logically perform the verb. Smooth repeated openings only when they weaken readability. Read the paragraph against local Ryu lab RSE Methods examples to ensure the sentences move smoothly from purpose to data, filtering, extraction or matching, and output to the next step.

The Methods paragraph must remain coherent after active-voice revision. Do not produce a sequence such as "We used... We removed... We calculated... We applied..." when the paragraph would read better as a linked chain. Prefer a flow such as: "We applied a conservative mask. The SCL identified... The cloud-probability threshold excluded... The buffered mask removed... The remaining reflectance entered BRDF correction." This keeps active voice while preserving continuity.

For Ryu/Wan-style Methods, separate author decisions from method properties. Authors choose, apply, set, validate, compare, and evaluate. Methods, models, smoothers, thresholds, masks, products, and platforms describe what they do only when the subject-action relation is true. This is the preferred solution when a paragraph contains too many "we" sentences but still needs active, reproducible prose.

Methods can explain why a choice is necessary, but only in operational terms. For example, justify strict cloud masking because LAI and LCC retrievals are sensitive to low-biased contaminated reflectance. Do not interpret performance or claim that the choice improved results unless that evidence appears in Results.

For causal links in Methods, follow local Wan/Ryu RSE usage rather than conversational English. Do not routinely write sentence-initial "Because..." clauses. When the causal clause becomes long or explanatory, split it into two short sentences: the technical fact first, then the method consequence with "therefore", "thus", or a direct verb. Keep "because" only when it is short, precise, and clearly operational.

When using a method from a previous paper, cite it and briefly summarize only the components needed for this study. Then state what was changed, updated, extended, or reused. Do not copy a full previous Methods section unless the current study depends on every detail.

For code-derived Methods, translate code into scientific operations rather than line-by-line commands. Preserve all important thresholds, windows, kernels, band names, collection names, and assumptions. If a code choice is computational, such as avoiding dynamic weighting on GEE at 10 m, state the reproducibility and scalability reason directly.

Code-derived Methods must read like manuscript prose, not function logic. Do not keep programming-style conditionals, generic code objects, or variable names such as "when valid retrieval existed", "target band", "placeholder image", "first image", "list", "map", or "if/else" unless the object itself is scientifically necessary. Convert them into scientific operations, such as "For five-day intervals containing valid Sentinel-2 retrievals, we selected the maximum LAI and LCC value at each pixel".
- Avoid consecutive conditional sentences in Methods, especially repeated "If..." or "When..." structures that mirror code branches. Express the rule as a criterion, decision rule, or classification outcome instead. For example, replace "If at least one neighboring residual deviated... If neither neighboring residual..." with "A flagged point was retained when... Points without neighboring support were masked...".

For preprocessing subsections derived from code, especially cloud, shadow, snow, haze, BRDF, and compositing steps, write a continuous RSE Methods paragraph rather than a parameter list. Use the order "purpose -> data layer or algorithm -> exact threshold or geometric rule -> masked or corrected output". Keep exact thresholds and cited source products, but avoid vague phrases such as "helped exclude" unless the sentence states which contaminant was removed and by which rule.

For TRACE-like Methods, keep the chain explicit and consistent with the framework figure. Describe the main workflow using the modules shown in the figure: Sentinel-2 data filtering, strict cloud/shadow/snow/haze masking, BRDF correction, LAI/LCC retrieval, five-day compositing, temporal gap filling, spatial gap filling, Whittaker smoothing, daily interpolation, product export, and validation. If a quality-control step, such as residual MAD outlier screening, is implemented inside a displayed module but not shown as a separate box, describe it as part of that module rather than listing it as an independent framework step. The validation subsection should keep LAI and LCC reference datasets distinct and should avoid implying that MODIS-scale products are point-validation truth.

Report validation rules precisely. For TRACE, forest pixels use a 10 by 10 Sentinel-2 window and non-forest pixels use a 3 by 3 window unless the user provides a different rule. Original Sentinel-2, gap-filled outputs, and GPR benchmarks use the stated spatial and temporal matching rules. MODIS LAI should be described as a seasonal or temporal reference when the user has specified that it is not used for point accuracy metrics.

## Introduction story distilled from local RSE/Ryu papers

For Introduction work, first identify the manuscript's story type before rewriting:

- Confounder story: a useful sensor or model exists, but retrieval is limited by canopy structure, soil background, leaf biochemistry, geometry, scale, or cloud contamination.
- Input-dependency story: an operational product is needed, but existing models depend on inputs that are coarse, uncertain, unavailable, or difficult to scale.
- Coupled-process story: a process is normally estimated in pieces, but the science requires internally consistent estimates across linked variables.
- Product-generation story: clear-sky retrieval has improved, but the community still lacks a continuous, gap-free, on-demand product with the required spatial, temporal, and variable coverage.

Build the Introduction as a theme-sentence chain. If the reader reads only the first sentence of each paragraph, they should understand the complete argument:

1. Why the variable or process matters for ecology, agriculture, climate, or management.
2. What current satellite or modeling capability already makes possible.
3. Which specific bottleneck still prevents the desired product or inference.
4. Why existing method families solve only part of the bottleneck.
5. Which mechanistic or operational opportunity motivates the proposed framework.
6. What was developed, validated, compared, and tested.

Use paragraphs as story units, not as literature containers. Each Introduction paragraph should follow this logic:

- Theme sentence: state the claim in direct declarative form.
- Evidence history: cite the smallest set of key papers needed to support the claim.
- Limitation mechanism: explain what still fails and why.
- Consequence sentence: point naturally to the next paragraph.

Do not open most Introduction paragraphs with "despite", "although", "yet", "but", "however", or other contrastive turns. Start with a positive claim such as "Sentinel-2 provides...", "Hybrid retrieval methods improve...", or "Gap-filling methods increase...". Put contrast in the second sentence when needed, and make it causal rather than rhetorical.

Do not begin with a detached definition unless the definition helps the opening claim. In vegetation-trait papers, define LAI, LCC, GPP, or related variables inside the first need paragraph, then move quickly to why continuous monitoring is needed.

Literature should create the research gap. Group prior work by function, such as retrieval, temporal reconstruction, spatiotemporal fusion, optical-SAR fusion, operational products, or validation networks. Avoid listing methods without explaining what capability each method adds and what capability it still lacks.

For Introduction paragraph endings, prefer a flat "what has been solved + what remaining need or challenge remains" structure. The final sentence should not rely on a contrastive connector such as "but", "yet", "however", or a contrastive "while" clause. State the prior contribution first, then define the remaining operational or scientific need in a direct sentence that points naturally to the next paragraph.

The objective paragraph should read as the answer to the gap, not as a new topic. State the framework name, operational design, validation datasets, benchmarks, and two or three research questions only after the previous paragraphs have prepared them.

For TRACE-like manuscripts, keep the Introduction centered on real-time, global, any-location, any-period, 10 m, daily, gap-free LAI and LCC generation on GEE. Do not drift back to field-scale framing unless the user explicitly asks for it.

## Conclusion story distilled from local RSE/Ryu papers

For Conclusion work, distill the manuscript into a compact contribution story rather than repeating Methods or Results in order. The Conclusion should answer "What is new?" and "So what?" within one short paragraph.

Use this sentence chain for TRACE-like conclusions:

1. Start with the core capability, not a generic method label. For TRACE, foreground the ability to generate daily, gap-free, 10 m LAI and LCC maps from intermittent Sentinel-2 observations for user-defined regions or periods.
2. Describe only the essential methodological logic needed to support the contribution. Compress the processing chain to the few modules that make the capability possible, such as quality-controlled retrieval, temporal-spatial reconstruction, residual outlier screening, smoothing, and daily interpolation. Do not turn the Conclusion into a Methods summary.
3. State the accuracy evidence in calibrated language. When the main contribution is continuous daily mapping, emphasize that the method maintained or slightly improved agreement with independent measurements rather than overstating accuracy gains.
4. Report quantitative support only when the values are final and central to the conclusion. Use compact paired metrics, and keep the sentence focused on the strongest evidence.
5. Add the second layer of contribution after the accuracy evidence: continuous seasonal trajectories and retention of 10 m Sentinel-2 spatial texture. This makes clear that the method improves usability without sacrificing spatial detail.
6. State the remaining uncertainty in one precise sentence. Name the limiting conditions, such as sparse or heterogeneous canopies, low-amplitude time series, or limited LCC field measurements. Do not introduce new failure modes not prepared by the Results or Discussion.
7. End with the broader implication in focused terms. Prefer on-demand or near-real-time monitoring of canopy structure and leaf biochemical status at field-relevant spatial resolution. Avoid a long application list unless each application has been prepared in the manuscript.

TRACE-like Conclusion safeguards:

- Do not open with a vague phrase such as "provides an operational pathway" unless the sentence immediately names the concrete capability.
- Do not overuse "framework", "provides", or "shows" across the paragraph. Use precise verbs such as generate, convert, maintain, reconstruct, retain, and enable when the subject-action relation is true.
- Do not claim a large accuracy improvement when the evidence mainly shows preserved accuracy and improved continuity. Write "maintained or slightly improved agreement" when that is the actual finding.
- Do not claim "global monitoring" as a demonstrated outcome unless broad global validation supports it. Use "scalable", "on-demand", "near-real-time", or "user-defined regions" when the evidence supports implementation potential rather than demonstrated global performance.
- Do not introduce new citations, datasets, metrics, applications, or research questions in the Conclusion.

## Non-negotiable rules

- Lead with the claim, not the setup.
- Put the theme sentence first in every paragraph.
- Keep Abstracts as one compact contribution story: need, gap, method, validation, metrics, mechanism, implication.
- Do not turn Abstracts into Methods lists or literature reviews.
- In TRACE-like Abstracts, do not open suddenly with Sentinel-2, do not stack "but/yet/however", and do not claim demonstrated global monitoring without tropical and broad-climate validation evidence.
- In Introduction paragraphs, use straightforward declarative theme sentences that advance the story. Avoid starting theme sentences with contrastive logic such as "yet", "but", or "however".
- End Introduction background paragraphs with a direct "what has been solved + remaining need/challenge" structure, instead of a single contrastive sentence built around "but", "yet", "however", or contrastive "while".
- Keep Introduction opinionated: build a literature path toward a clear research gap.
- Keep Methods reproducible and action-based: use "To do X, we did Y" logic, report exact data sources and parameters, and separate processing, modeling, validation, and benchmarking.
- Do not let Methods drift into Results or Discussion. Methods may justify a design choice, but they should not claim performance improvement before the Results.
- Keep Results objective: report what was found, cite figures/tables, and avoid interpretation. Start each Results paragraph with a finding-led topic sentence, but vary the opening naturally instead of repeating "We found" in every paragraph.
- In paragraph-opening topic sentences, avoid burying the main claim inside "where", "which", or "that" clauses. Use a direct main clause first, then add qualifiers in later sentences when needed.
- Across all sections, minimize "but" as a contrastive connector. Split the contrast into separate factual sentences when possible, or use a precise contrast marker only when it is needed for clarity. Results sections should apply this rule especially strictly.
- Keep Discussion integrative: answer the questions raised in Introduction and state what was learned.
- For Discussion tense, use simple past tense as the default for this study's findings, product performance, validation evidence, observed limitations, and methodological outcomes. Use present tense only for general scientific facts, stable product or variable definitions, established method principles, or broad implications that remain true beyond the study. Use simple past or present perfect for previous studies depending on whether the sentence emphasizes a completed published result or an accumulated research advance. Do not rewrite an entire Discussion paragraph in present tense merely because it discusses method capability.
- Keep tense consistent within a Discussion paragraph, especially in paragraph-ending synthesis. If the paragraph summarizes this study's observed results with past tense, the closing capability and uncertainty sentences should normally remain in past tense, such as "These findings indicated..." and "The main uncertainty arose...". Do not switch a closing sentence to present tense only because the sentence sounds like a general capability claim. Use present tense in a Discussion closing sentence only when the sentence states a general scientific fact or a broad implication that is intentionally framed beyond the current study.
- For Discussion revisions, keep the paragraph logic direct rather than architectural. Each paragraph should state the lesson first, explain the mechanism immediately, then give evidence and literature positioning. Avoid sentences that circle around the claim with abstract scaffolding such as "this capability", "this comparison indicates", "the operational significance lies in", or "the practical distinction is". Prefer the normal RSE/Ryu pattern: state the finding, explain why it occurred, cite the supporting result, position it against prior work, and end with a calibrated uncertainty or implication.
- Apply a sentence-level RSE expression check after the paragraph logic is correct. Prefer a direct subject-verb-object clause and one principal claim per sentence. Do not compress the finding, reconstruction condition, benchmark comparison, and implication into one clause such as "TRACE preserved the spatial organization more closely than GPR after reconstructing...". State the primary result first, then give the condition, mechanism, or comparison in a separate sentence. Use familiar remote-sensing expressions such as "agreed more strongly with", "retained spatial texture", "recovered masked pixels", "yielded narrower limits of agreement", and "reproduced short-distance spatial structure" only when they match the evidence.
- Use necessary subordinate and relative clauses when they make the sentence more precise and natural in standard RSE prose. Clauses with "which", "that", "where", "when", or "because" are often the cleanest way to identify a product, site, method, validation condition, or causal mechanism. The problem is not the clause itself; the problem is nested or overloaded clauses that pack conditions, caveats, mechanisms, and implications into one sentence. In key manuscript sentences, especially paragraph openings, Discussion closing sentences, and main claim or boundary sentences, keep one direct main clause and use only the clauses needed for precision. Split the sentence only when a clause delays the main claim or when one sentence carries more than one major qualifier.
- Avoid inserting conjunctive adverbs between the manuscript subject and its main verb in key finding or concluding sentences. Constructions such as "TRACE therefore reconstructed...", "the framework thus generated...", and "the method accordingly retained..." are grammatically valid but often sound stiff and over-signposted in RSE prose. Omit the connector when the logic is already clear and write the result directly. If the relation needs explanation, establish it in the preceding sentence instead of interrupting the main clause.
- Avoid decorative or metaphorical scientific phrasing when a standard RSE expression is available. Prefer "contrasts present in the original 10 m retrievals" over "contrasts carried by the observations", and prefer "retained spatial consistency" or "preserved spatial patterns" over vague phrases such as "maintained spatial organization". Technical elegance should come from precise variables, scales, comparisons, and evidence rather than unusual wording.
- Place citations next to the mechanism, established knowledge, or literature comparison they support. Do not collect citations in the final sentence merely to make the paragraph appear well referenced. The final sentence of a Discussion paragraph should normally synthesize the lesson, state a supported boundary, or explain the scientific or operational significance without introducing new literature evidence.
- Write the final Discussion sentence as a direct synthesis or implication. Do not add "therefore", "thus", or "accordingly" after the subject merely to signal that the paragraph is ending. Name the supported outcome and its scale directly, and avoid generic endings such as "These results are important", "This capability has broad implications", or "TRACE therefore provides...".
- Literature support is not limited to references already present in the manuscript. Search the relevant Zotero collection and verified online primary sources when the argument requires additional evidence. Every newly adopted reference must have verified authors, title, year, journal, and DOI. Import web-discovered references into the project Zotero collection before using them, and report their complete bibliographic information after the revision.
- Do not end Discussion paragraphs with generic reliability or uncertainty templates such as "the approach is most reliable when...", "uncertainty increases when...", or "persistent gaps remain the main condition limiting...". These sentences sound detached from the argument and are not typical of the Wan/Wang RSE discussion style. When a boundary is needed, connect it directly to the mechanism and evidence in the paragraph, for example by stating which missing observations, canopy conditions, or validation patterns explain the limitation.
- Use active voice as the default. In Methods, passive voice is allowed for product properties or cases where the actor is genuinely irrelevant. Repeated "we" is not automatically wrong; revise it only when it obscures the processing chain, creates a monotonous list, or makes subject-verb logic less precise.
- For every Methods sentence, apply the unified active-voice rule: identify the real actor, choose a subject that can perform the verb, and avoid passive "was/were used to" when the sentence describes an author choice, data-screening step, threshold, mask, algorithm, or platform operation. Do not solve passive voice by inventing a false actor; subject-action fit comes first.
- Preserve paragraph continuity during active-voice revision. Do not turn all Methods sentences into repeated "we" clauses. A good Ryu-style Methods paragraph should move from purpose to data, rule, operation, output, and next step with true subjects and smooth links.
- Do not use possessive apostrophe-s forms in manuscript prose. Recast them with "of ..." structures or compact noun phrases that sound natural in RSE Methods writing.
- Use consistent tense, terms, acronyms, statistics, units, and variable names.
- Do not introduce a new research question at the end of Introduction or Discussion.
- Do not make claims without evidence, mechanism, or citation anchors.

## Prose discipline

For manuscript polishing, make the prose specific, evidence-anchored, and free of generic AI-like phrasing. Avoid vague evaluative words such as "useful", "important", "valuable", or "robust" unless the sentence also states the evidence, mechanism, or application domain. Remove ambiguous referents such as "this", "these", or "it" when the antecedent could be unclear. Prefer direct Ryu-style topic sentences that state what was learned, why it matters, and which uncertainty was reduced.

Keep the tone academic rather than conversational. In Methods, causal and procedural links should come from the operation itself, not from spoken connectors. Replace phrases such as "so that", "then", or "also" when they make the prose sound casual or sequential like code; use direct method logic such as "before retrieval", "at the same grid", "to keep spatial consistency", or "as input to the next step".

When revising causal sentences in Methods, avoid overusing sentence-initial "Because". Prefer the Ryu/Wan pattern of operation plus factual rationale plus concise consequence. This is especially important for compositing, masking, correction, and smoothing rationales, where a long "Because..." clause can blur the method step and sound interpretive.

Keep sentence length under control. Prefer one clear action or claim per sentence, and split sentences that combine too many clauses, citations, caveats, or mechanisms.

For Discussion prose, prioritize normal scientific readability over ornate phrasing. Do not make sentences sound "architectural" by adding abstract nouns, stacked modifiers, or multiple relative clauses before the main claim. Keep useful relative clauses when they make the sentence smoother or prevent choppy, telegraphic prose. Reduce early or repeated "where", "which", and "that" clauses only when they delay the point, create nested logic, or hide the main claim. Replace over-elaborate sentences with two direct sentences when needed: one sentence states the finding or mechanism, and the next sentence gives the evidence, comparison, or boundary. The goal is not simplified language, but RSE-style clarity: a reader should reach the claim before the sentence becomes technically decorated.

Apply a direct RSE-expression rule to every revised manuscript sentence. State the observed result, mechanism, or comparison directly in the main clause. Do not report an observed pattern through an indirect interpretation such as "its stronger smoothing indicated greater loss of local contrast" or "this result provided evidence for the interpretation." Name the actor, the observed behavior, and the comparison explicitly: for example, write "GPR produced smoother LAI and LCC fields and retained less local spatial variability than TRACE" when the figures support that result. Prefer familiar RSE verbs such as produced, retained, reproduced, departed, agreed, recovered, and constrained over abstract noun chains such as "greater loss," "a preservation of," "an indication of," or "a manifestation of." Remove weak referents such as "its," "this," "these," and "it" when they force the reader to infer the scientific actor or result. This rule applies especially to Discussion findings, benchmark comparisons, figure-linked evidence, paragraph endings, and key contribution sentences.

Do not use vague evidence nouns to avoid naming the actual result. Avoid sentence frames such as "the evidence showed", "these results provided evidence", "this evidence supported", "the map examples showed", or "the comparison indicated" when the sentence can state the result directly. Name the dataset, map, metric, trajectory, benchmark, or validation pattern as the subject, and use an active verb that states what it showed. For example, write "The Ghana maize trajectories showed different seasonal timing between LAI and LCC" instead of "The evidence showed different LAI-LCC timing." This rule is especially important in Discussion paragraphs, where the text should argue from concrete results rather than from abstract labels.

Do not make direct expression blunt or telegraphic. The requirement is a clear scientific claim in ordinary RSE language, not shortened prose. Keep one principal claim per sentence. State the primary result first, then add the scale, variable, benchmark, or figure reference only when it sharpens the meaning. Split the sentence if the direct claim requires more than one substantive qualifier.

For key Discussion sentences, avoid building the sentence around multiple subordinate clauses. A single "when", "which", "that", "where", or "because" clause is acceptable when it is short and necessary. If the sentence needs two or more qualifiers, split it. The preferred RSE/Ryu pattern is a direct claim first, followed by a separate sentence for the condition, evidence, or uncertainty.

Avoid formulaic Discussion boundary sentences that only state general applicability or uncertainty. Sentences such as "The reconstruction is most reliable when..." followed by "Uncertainty increases when..." should be rejected unless they are rewritten into a concrete evidence-linked argument. Prefer endings that stay inside the paragraph's logic: what the result shows, what mechanism explains it, what evidence supports the boundary, and what this means for the method.

Check verb variety after checking subject-action fit. A paragraph can be grammatically correct and still sound flat if the same general verb appears repeatedly across the paragraph, even when the repeated uses are not adjacent. Do not vary verbs decoratively; choose the verb that states the technical role of the dataset, product, model, mask, threshold, algorithm, or platform.

Before finalizing a revision, scan for statements that sound polished but do not add information. Delete or rewrite empty descriptions, over-broad scale claims, ambiguous comparisons, and unsupported implications. A sentence should either advance the story, state a reproducible method choice, report evidence, explain a mechanism, or define a supported implication.

## Output expectations

For polishing tasks, return the revised text first. Then, if useful, add brief notes on:

- story logic changed
- claims strengthened or softened
- missing evidence, citations, metrics, or figure references
- RSE/Ryu style issues that remain

When adding revision notes, explain the substantive manuscript reason for the change rather than repeating mechanical compliance. Do not repeatedly write generic notes such as "the sentence is shorter", "the logic is clearer", or "there is no possessive apostrophe-s". Mention a mechanical rule only when that rule is the central reason for the edit. Prefer notes that identify how the edit improves the paragraph role, actor-action fit, reproducibility, claim precision, citation support, or transition to the next processing step.

For audits, organize feedback by severity and section. Prioritize story gaps, unsupported novelty, weak "so what", paragraph-topic drift, over-interpretation in Results, and Discussion that merely repeats Results.

## Source basis

This skill was distilled from the Ryu lab writing guide and RSE papers in the local reference corpus:

- Wang et al. 2026, GPP-net, Remote Sensing of Environment 334, 115198.
- Wan et al. 2024, leaf chlorophyll retrieval, Remote Sensing of Environment 304, 114048.
- Wan et al. 2024, LAI retrieval, Remote Sensing of Environment 309, 114224.
- Li et al. 2023, BESSv2.0, Remote Sensing of Environment 295, 113696.
- Youngryel Ryu, "How to write the paper" writing guide.
