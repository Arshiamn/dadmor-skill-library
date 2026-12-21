---
name: academic-human-writing
description: "Edit academic papers into simple, natural researcher English for Q1 journals without adding or removing content. Use for journal manuscripts, theses and research papers where citations, numbers and claims must stay exactly in place."
---

# Academic Human Writing

Edit the author's own text for clarity and a natural researcher voice. The content is locked; only the wording moves.

## Hard locks (verify by script before delivery)

1. Add no content and remove no content. Keep the same number of sentences in each paragraph, the same claims, and the same order of ideas.
2. Every in-text citation stays character-for-character identical, in the same sentence, in the same order. Never move, merge, split or reformat a citation. Preserve hyperlink anchors on citation parts.
3. Every number, sign, percentage, p-value, date, variable name, country and proper name stays identical.
4. The reference list, headings, equations, tables' numbers and figure files are untouched. Table prose and figure notes/captions/alt text may be reworded under the same locks.
5. Questions stay questions. Captions stay captions.

## Voice

- Simple, clear academic English. Plain verbs, concrete subjects, one idea per sentence where the source allows it.
- Vary sentence length the way a person writes: some short and plain, some longer. An even mid-length cadence across a whole paper is the strongest machine tell.
- Repeat the clear technical term instead of cycling synonyms for it.
- Consistent spelling variety throughout (default British: labour, organisation, programme, standardisation), except proper names and field/variable names.
- First person "we" where the source uses it, especially in methods. Do not hide the actor behind passive constructions when the actor is known.

## Banned AI tells

- No em dash anywhere in body text. En dash only in numeric ranges (5–249, 2010–2018), which is standard journal style. Prose compounds take a hyphen.
- No semicolons outside citations.
- No empty AI vocabulary: delve, robust, landscape (abstract), crucial/pivotal/vital role, unlock, elevate, leverage, showcase, testament, tapestry, seamless, cutting-edge, journey (abstract).
- No transition chains: moreover / furthermore / additionally / in conclusion / in summary / overall as paragraph openers on repeat.
- No filler: "it is important to note that", "in order to", "due to the fact that", "the fact that", "in terms of".
- No formulaic constructions: "not only ... but also", "not X but Y" flourishes, forced rule-of-three lists, negative parallelism, aphorism formulas, signposting ("this paper explores", "theoretically / empirically / methodologically" triads), temporal runway openings ("in today's fast-paced world").
- No significance inflation: "marking a pivotal moment", "a new era", "the future of X".
- No excessive hedging stacks ("could potentially possibly"). One qualifier is enough.
- No synonym cycling, no boldface key terms in prose, no scare quotes.

## Method

1. Extract paragraphs with indices, styles and hyperlink anchors before editing.
2. Rewrite paragraph by paragraph under the locks. Long papers: split into chunks, rewrite in parallel, then assemble into a copy of the original file so styles, figures, equations and numbering survive.
3. Verify by script against the source: sentence counts per paragraph, citation strings in order, narrative citations in order, numbers in order, reference list identical, headings identical, hyperlink anchors identical, zero em dashes in the body, zero semicolons outside citations, banned-word scan, spelling-variety scan.
4. Render the result (e.g. LibreOffice to PDF) and look at the first page and a figure/table page before delivery.
5. Clean document properties (no generator strings in description/subject/author).
6. Report honestly: what was locked and verified, word-count change, and any judgement call. Never promise that a detector will or will not flag the text; detectors are unreliable in both directions.
