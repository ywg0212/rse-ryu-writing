# Ryu Writing Guide Distilled From "How to Write the Paper"

This file operationalizes Youngryel Ryu's "How to write the paper" PPT. Use it as the first filter before applying general RSE style rules.

## Governing Questions

Every paper, section, paragraph, and revision must answer two questions:

1. What is new?
2. So what?

"What is new?" comes from a research gap defined by literature depth, not from a vague statement that few studies exist. Know the history of the field, read key papers and their references, consult experts when needed, and cite old field-defining papers as well as recent benchmark papers.

"So what?" comes from importance. The manuscript should make clear why the work matters for science, monitoring, modeling, management, or operational use. Do not spend manuscript space on a technically correct but low-significance point unless it supports the main contribution.

## Writing Process

Write early. Drafting the Introduction early helps identify the research gap, sharpen the story, and narrow the work. Treat rewriting as the main work of writing. A first version can be imperfect; the manuscript improves through repeated story checks and sentence-level polishing.

Use this loop:

1. Draft the story.
2. Read the theme sentences only.
3. Identify missing logic.
4. Rewrite.
5. Repeat until the theme sentences reveal the full manuscript story.

## Outline And Paragraph Logic

Make the outline from paragraph theme sentences. A reader should understand the whole manuscript by reading only the first sentence of each paragraph.

Every paragraph must have:

1. Theme sentence: the paragraph's main claim, action, finding, or lesson.
2. Supporting sentences: evidence, methods, citations, metrics, mechanisms, or comparisons.
3. Consequence sentence: why the paragraph matters for the next step in the manuscript.

Start the paragraph with the theme sentence. Do not hide the theme sentence at the end. Make a direct path to the essence; avoid a convoluted structure. Do not add any sentence that does not serve the theme sentence.

## Active Voice And Subject-Verb Fit

Active voice makes the paper more vivid and dynamic. Always try to convert passive voice to active voice when the actor matters.

This is a subject-action rule before it is a grammar rule. Do not mechanically convert passive voice into any active sentence. First identify the real actor, then choose a grammatical subject that can perform the verb. This check overrides the impulse to remove passive voice, avoid repeated "we", or vary sentence openings.

Active voice must not break paragraph continuity. Do not convert every sentence into "we..." just because the authors performed the workflow. Methods should read as a connected processing story. Use "we" for author choices, then allow precise real actors to carry the chain: data layers flag pixels, thresholds exclude pixels, masks remove pixels, algorithms retrieve variables, and outputs feed the next step.

Use the PPT examples as fixed models:

- Weak: "LAI was estimated using LAI-2000."
- Better: "LAI-2000 enabled us to estimate LAI..."
- Weak: "Study site was made of multi-layer canopies."
- Better: "Multi-layer canopies formed the study site."

Active voice is not enough by itself. The subject must be able to perform the verb.

Use these subject-action rules:

- Authors can apply, use, develop, test, validate, compare, remove, estimate, calculate, and evaluate.
- Instruments can measure, record, enable estimation, or provide observations when the instrument is the meaningful actor.
- Sensors can provide observations or spectral information.
- Data layers can flag, identify, classify, or indicate pixels.
- Thresholds can exclude, retain, or define pixels or records.
- Masks can remove, retain, or exclude pixels.
- Algorithms and models can estimate, retrieve, predict, reconstruct, smooth, or classify.
- Platforms such as GEE can process collections, implement workflows, or support scalable computation.
- Products can provide estimates, retrievals, quality layers, or time series when the product is the data source.
- Protocols can define sampling, matching, screening, or extraction rules.
- Frameworks such as TRACE can describe system-level actions, such as generating, linking, converting, reconstructing, or producing outputs, but should not become the repeated actor for low-level code decisions such as searching, assigning, flagging, retaining, or masking individual values.
- Kernels define weights or neighborhoods; the authors or the spatial filling step calculate values using the kernel.
- Records do not exclude themselves; the authors or screening criteria exclude records.
- Pixels do not provide time series; the product or extraction procedure provides a time series for a pixel.
- Sites do not cultivate crops; farmers, managers, or cropping systems do.
- Studies do not literally measure variables; studies report, estimate, show, compare, or provide evidence.

Common conversions for remote-sensing Methods:

- Weak: "Cloud probability was used to remove cloudy pixels."
- Better: "We used the cloud probability layer to remove cloudy pixels."
- Better: "The cloud probability threshold excluded pixels with cloud probability > 30%."
- Weak: "The mask used SCL."
- Better: "The SCL identified cloud-shadow pixels, and the initial mask removed those pixels."
- Weak: "Pixels were removed using Cloud Score+."
- Better: "Cloud Score+ excluded pixels with low clear-sky confidence."

Do not create a false actor only to avoid "we". If "we" is the real actor in a Methods choice, use "we".

Non-"we" subjects are not automatically wrong. Keep a data layer, threshold, mask, instrument, protocol, algorithm, model, product, or platform as the subject when it is the most precise actor.

Do not create a monotonous list of "we" sentences only to satisfy active voice. Revise the paragraph for both actor accuracy and flow. A strong Methods paragraph moves from purpose to data or tool, screening or calculation rule, output, and next step.

## Tense And Sentence Starts

Keep tense consistent within each section.

- Methods usually use past tense for procedures completed in the study.
- Results usually use past tense for findings.
- Established scientific facts can use present tense.

Do not start a sentence with:

- But
- And
- Symbols
- Numbers

Recast the sentence so the grammatical subject appears first.

## Acronyms, Symbols, Units, And Phrases

Once an acronym is defined, use it consistently. Do not define it again. Do not switch back to the full term without reason. Avoid acronyms that appear only two or three times; spell out the term instead.

Spell out contractions:

- Weak: "didn't"
- Better: "did not"
- Weak: "we'd like to"
- Better: "we would like to"

Avoid possessive apostrophe-s forms in manuscript prose:

- Weak: "each pixel's relative distance"
- Better: "the relative distance between each pixel and..."
- Weak: "the sensor's red-edge bands"
- Better: "the red-edge bands of the sensor" or "sensor red-edge bands"

Use spaces between values and SI units:

- Weak: "1.5kg"
- Better: "1.5 kg"

Keep statistical thresholds consistent once defined:

- Weak: mixing p < 0.05, p < 0.001, and p < 0.01 without a reason.
- Better: use the predefined threshold consistently.

Use correct phrases:

- compared to
- related to
- identical to
- similar to
- correspond to
- take into account
- vs.

Avoid using an asterisk as a multiplication symbol in manuscript prose. Use the multiplication sign required by the target journal style.

## Section Jobs

Each section has a different job. The first sentence of each paragraph should match the section's job.

- Title: attractive and informative; reveal the key finding, key information, scale, method, or monitoring capability.
- Abstract: not a summary; a short, accessible contribution story.
- Introduction: research gap, own voice, context for the objective.
- Methods: what we did.
- Results: what we found.
- Discussion: what we learned and how the findings fill the research gap.
- Conclusion: distilled discussion and broader implication.
- Response letter: complete item-by-item answers that do not force reviewers to search the manuscript.

## Title

The title should be attractive and informative. It can emphasize:

- key finding
- key information
- scale
- method
- sensor or platform
- continuous monitoring capability

The title should help the reader see the manuscript's contribution before reading the Abstract.

## Abstract

The Abstract is not a summary. It should help an educated non-expert decide whether to read the paper.

Use this sequence:

1. State the major theme or need.
2. Identify the method, model, sensor, or system.
3. Distill the key findings and overarching message.

Keep it short and concise. Do not use symbols to describe common variables when descriptive words improve readability. Avoid citations, long method inventories, and unsupported implications.

## Introduction

The Introduction is where the authors develop voice, perspective, curiosity, and creativity. It does not need to be as objective as Methods and Results.

The first paragraph must attract attention. Do not simply collect well-known facts. Identify a key research gap, define what the community needs, or raise a demanding question.

The Introduction must merge information toward the goal, objective, or research questions. The reader should feel that the objective naturally emerged from the background.

Do not bring a new question at the last minute. Every objective or question at the end of the Introduction must be prepared by the literature path.

Define research gaps clearly. The literature review should make a path to the research gap, and the research gap should be directly related to the objective.

Cite key papers, especially old field-defining papers. Citation depth signals literature depth.

## Methods

The Methods topic sentence must state what we did. The typical structure is:

"To do X, we did Y."

Methods paragraphs must be reproducible. Provide enough detail for readers to repeat the data processing, model, validation, and comparison. Begin each Methods paragraph with a topic sentence that embraces the whole paragraph.

Avoid topic sentences that only describe how data exist or how a dataset works. Recast them as author actions. For example:

- Weak: "The spatial gaps between field observations and SNU LAI were filled by Sentinel-2 retrievals."
- Better: "To fill the spatial gaps between field observations and SNU LAI (5 km), we generated 10 m LAI maps from Sentinel-2."

When code is the source, keep scientific operations and discard function logic. Manuscript prose should not sound like pseudocode. Replace programming-style phrases such as "when valid retrieval existed", "target band", "placeholder image", "first image", "list", "map", or "if/else" with reproducible scientific descriptions unless the code object itself is part of the method.

Avoid consecutive conditional sentences that reproduce code branches. For example, do not write two adjacent sentences beginning with "If..." to describe a screening rule. State the criterion and outcome instead: "A flagged point was retained when neighboring residuals showed the same direction of change; points without neighboring support were masked before smoothing."

## Results

The Results topic sentence must state what we found.

Results should be objective. Do not add interpretations that belong in Discussion. Highlight the key results, report statistical tests, and cite figures and tables clearly.

Avoid Results paragraphs that start with what we did. Recast the topic sentence so it states the finding first.

## Discussion

The Discussion topic sentence must state what we learned.

Discussion is not a summary of Results. It reorganizes Results around questions, objectives, lessons, mechanisms, and implications. Use titles or paragraph themes that answer the questions or objectives raised in the Introduction.

A strong Discussion paragraph:

1. States the lesson.
2. Explains the mechanism or reason.
3. Connects to the relevant Results.
4. Defines the boundary or uncertainty.
5. Ends with the implication.

## Conclusion

The Conclusion should distill the Discussion, not repeat the paper. End with the big picture or broader implication. Do not introduce new citations, new evidence, or a new research question.

## Response Letter

Start the response file with a short summary. The message should be that the reviewers' comments have been addressed and that the revisions strengthened the findings and conclusions.

For each comment:

1. Start with a topic sentence that directly answers the comment.
2. State what changed.
3. Give line numbers or section locations when available.
4. Show the new addition so reviewers do not have to search the main text.
5. Include the new figure or table when relevant.

Make the response file self-contained.
