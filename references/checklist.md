# RSE/Ryu Manuscript Checklist

## Story

- Does the reader know "what is new" by the end of Introduction?
- Does the reader know "so what" by the end of Abstract and Conclusion?
- Is "what is new" proven through literature history and key papers rather than asserted?
- Is "so what" clear enough to show why the study is worth doing?
- Is the research gap defined from the literature path rather than asserted as a vague lack of studies?
- Does the first Introduction paragraph go beyond well-known facts and establish a need, gap, or demanding question?
- Does the Abstract reveal the new capability by the second or third sentence?
- Does the Abstract end with an implication that follows from the reported evidence?
- Does the Abstract explain why the work matters and why the capability has not been achieved before naming the framework?
- For TRACE-like Abstracts, is Sentinel-2 introduced only after the monitoring need or optical-observation bottleneck is clear?
- Is any "global" claim supported by tropical and broad-climate validation evidence, or softened to implementation potential if evidence is incomplete?
- Does every objective arise from the literature path?
- Are all final objectives or questions prepared before the final Introduction paragraph, with no last-minute new question?
- Are old key papers and recent benchmark papers both represented?
- Is novelty defined as a research gap, mechanism, or capability, not as a vague lack of studies?
- Does the Introduction have a clear story type, such as confounder, input-dependency, coupled-process, or product-generation?
- Do the paragraph openings form a readable mini-outline of the whole Introduction?
- Do most Introduction topic sentences use direct declarative claims rather than contrastive openings such as "yet", "but", "however", "despite", or "although"?
- Does each paragraph end with a consequence that prepares the next paragraph?

## Paragraphs

- Does every paragraph start with a theme sentence?
- Does every sentence support that theme sentence?
- Can the manuscript story be understood by reading only paragraph openings?
- Does any paragraph contain a sentence that falls outside the theme sentence?
- Are paragraph endings used for consequence or transition rather than hidden main claims?

## Section Discipline

- Title: attractive and informative; shows the key finding, key information, scale, method, sensor, or monitoring capability.
- Abstract: one compact contribution story; no citations, no research questions, no method inventory, no unsupported global claim.
- Abstract: not a summary; states the major theme, identifies the method or model, and distills the key findings for educated non-expert readers.
- Introduction: gap and objective are clear; no literature dumping; first paragraph attracts attention by stating a need, gap, or demanding question.
- Methods: starts from what was done; follows "To do X, we did Y" when useful; enough detail to reproduce; no Results-style performance claims.
- Results: starts from what was found; includes metrics and figure/table citations; no interpretation drift; does not begin paragraphs with what the authors did.
- Discussion: states what was learned; reorganizes Results around lessons, questions, mechanisms, and implications rather than summarizing figures in order.
- Conclusion: distills findings and broader implication; no new evidence, citations, or questions.
- Response letter: starts with a summary, answers each comment directly, gives line numbers or locations when available, includes inserted text or figures when useful, and remains self-contained.

## RSE Evidence

- Are sensors, products, resolutions, dates, sites, and vegetation types explicit?
- Are benchmark methods fair and clearly named?
- Are validation data independent enough for the claim?
- Are uncertainty, bias, and failure cases reported?
- Are units and metrics consistent?
- Are maps/time series/scatter plots interpreted with appropriate spatial-scale caution?
- Are Abstract metrics limited to the strongest evidence and compressed cleanly with paired comparisons?
- Does the Abstract separate ground validation evidence from benchmark or visual-continuity comparisons?
- Does the Abstract avoid overloaded validation sentences that list all datasets and all benchmarks at once?
- Does the Abstract avoid treating MODIS seasonal references or GPR benchmarks as ground-truth validation?
- Are Methods data products, collection names, bands, dates, resolutions, and quality flags explicit?
- Are preprocessing thresholds, windows, kernels, lambda values, equations, and fallback rules reported?
- Are spatial extraction windows and temporal matching windows stated for each validation or benchmark comparison?
- Are reference-data conversions, grouping rules, and exclusion criteria stated before metrics are calculated?
- Are reused methods clearly cited with only the necessary summary and current-study adaptations?
- Does code-derived Methods prose read like manuscript writing rather than function logic, with programming-style terms such as "target band", "placeholder", "list", "map", or "if/else" removed unless scientifically necessary?

## Language

- Active voice used when the actor matters, especially in Methods.
- Subject-action fit checked before passive-to-active conversion. The revision does not create false active subjects merely to avoid passive voice or repeated "we".
- Active-voice revision preserves paragraph continuity. The paragraph does not become a monotonous chain of "we" sentences when data layers, thresholds, masks, algorithms, products, outputs, or GEE can serve as accurate subjects.
- Each revised sentence passes the actor-subject-verb check: identify the real actor, choose a subject that can perform the action, and use a verb that matches that subject.
- Any broad statement about earlier sections or the whole manuscript is based on inspected text, not memory or assumption. If only pasted text was available, the response states that limitation.
- Subject and verb match logically; instruments, authors, algorithms, datasets, thresholds, masks, sites, and studies should only perform actions they can actually perform.
- The same weak or generic verb is not repeated across one paragraph when a precise actor-appropriate verb is available. Check especially "provide", "use", "identify", "remove", "apply", and "calculate".
- Verb variety does not create false actors or decorative wording; every replacement still passes the subject-action fit check.
- The Ryu guide examples are followed: instrument-as-actor sentences should read like "LAI-2000 enabled us to estimate LAI", and structure-as-subject sentences should read like "Multi-layer canopies formed the study site" when those subjects are the real actors.
- Passive templates such as "was used to" or "were used to" are converted when they describe an author choice or processing step. Prefer "we used X to...", "X flagged...", "the threshold excluded...", "the mask removed...", "the algorithm estimated...", or "GEE processed...".
- Avoid unnatural active subjects created only to remove "we"; for example, do not write "the mask used SCL" when the accurate meaning is that SCL flagged pixels and the mask removed those pixels.
- Abstract or code-derived nouns are not used as fake actors for concrete operations. TRACE, framework, design, operation, pixel, kernel, record, product, study, and site are used only with verbs they can logically perform.
- Precise non-"we" actors are retained when appropriate: data layers flag pixels, thresholds exclude pixels, masks remove pixels, instruments enable measurement, protocols define sampling, algorithms estimate or reconstruct variables, products provide estimates or time series, and GEE processes image collections.
- Methods paragraphs keep a connected processing story from purpose to operation, output, and next step rather than a list of disconnected author actions.
- Tense is consistent within each section.
- Acronyms are defined once and then used consistently.
- Acronyms are used only when they improve readability and recur enough to justify definition.
- No sentence starts with "But", "And", a number, or a symbol.
- No contractions.
- No possessive apostrophe-s forms in manuscript prose, such as "pixel's", "sensor's", "model's", or "canopy's"; recast them as "of ..." structures or compact noun phrases.
- No asterisk used as a multiplication symbol in prose when journal style requires a multiplication sign.
- Abstracts avoid symbols for common variables when descriptive words are clearer for educated non-expert readers.
- Abstract sentences are short, distinct, and non-redundant.
- Abstract opening sentences avoid stacked contrastive turns such as "but", "yet", and "however".
- TRACE-like Abstracts avoid generic "products" when "maps", "trajectories", "estimates", "generation", or the variable names are clearer.
- Introduction sentences are short enough to read easily; split any sentence that carries more than one main claim, mechanism, and citation cluster.
- Methods sentences are procedural and specific; avoid promotional verbs and vague phrases such as "advanced", "robust", or "comprehensive" unless tied to an implemented step.
- Methods sentences derived from code avoid function-style conditionals and generic code objects. They describe scientific operations, variables, temporal windows, thresholds, and outputs.
- Methods causal links follow the Ryu/Wan pattern. Long sentence-initial "Because..." clauses are split into a technical fact plus a concise consequence, often using "therefore", "thus", "due to", or a direct method consequence.
- Correct phrases: compared to, related to, similar to, identical to, correspond to, take into account, vs.
- SI units have spaces.
- Statistical thresholds are consistent.

## Final Risk Scan

- Any hard-rule violation from the Ryu guide: impossible subject-verb action, inconsistent tense, sentence starting with "But"/"And"/symbol/number, undefined or inconsistently used acronym, contraction, possessive apostrophe-s form, missing SI-unit space, inconsistent statistical threshold, unsupported final question, Results interpretation, or new evidence in Conclusion?
- Any unsupported "robust", "universal", "global", or "significant" claim?
- Any sudden sensor jump in the Abstract, especially introducing Sentinel-2 before optical-monitoring context?
- Any final Abstract sentence claiming global monitoring without tropical validation or a clearly softened scope?
- Any new question introduced late?
- Any Methods paragraph missing a data source, parameter, threshold, matching rule, or citation needed for reproduction?
- Any Methods sentence that interprets accuracy or mechanism before Results or Discussion?
- Any result over-explained before Discussion?
- Any Discussion paragraph that only repeats a figure?
- Any abstract sentence that uses jargon before explaining the need?
