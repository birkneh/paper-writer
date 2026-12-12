# From draft to finished manuscript

How his drafts differ from his published papers, the gaps that recur, and the QA pass to run on every drafted or revised section.

## What changed between the Aug 2023 tracked draft and the published JMIR paper
Mostly copyediting toward journal style rather than argument:
- n added next to percentages for subpopulations ("98,087 (60%) of households" instead of "60% of households").
- "subjects" → "participants"; "male/males" → "men".
- Number words → numerals ("three" → "3", "two-year" → "2-year"); British → US spelling ("randomised" → "randomized", "characterising" → "characterizing", "centre" → "center").
- P values reformatted (p=0.396 → P=.39; p≤0.20 → P≤.20); CI punctuation per journal.
- Superscript reference numbers mixed with bracketed ones in the draft (e.g. "wherever possible⁹", "Youden index¹³") were normalized to one bracketed style, and duplicated references (Stanaway 2020 listed twice) were removed.
- Table typos survived to print ("waster, sanitation" in a footnote; "95.5 CI" for "95% CI"). Proofread tables and footnotes separately from the text.

Lesson: the argument structure in his late drafts is already final; the work at that stage is consistency (terms, units, numerals, reference style) and number formatting.

## Gaps that recur in earlier drafts (seen in the cholera draft)
Flag these with `[VERIFY]` or `[INSERT]` rather than fixing silently:
- **Abstract–body mismatches.** The abstract gave 95% CI 29-69 for the primary estimate; the body and table give 29-61.
- **Unit drift.** HR reported per 1% increase in cluster coverage, prose interpreted per 10% increase. State one unit and keep it.
- **Implausible CIs.** Sensitivity 85% (95% CI 85-86) from 123/144 cases is too narrow, and specificity 30% (95% CI 22-37) from ~96,800 non-cases is too wide; the two look swapped or computed wrongly.
- **Selected variables whose CI crosses the null** described as "a 51% reduction" (95% CI −20 to 80). Selection at P<.20 is fine; describe the estimate as imprecise.
- **Missing standard sections:** ethics approval (committee and protocol number), consent, trial registration, data availability, author contributions, conflicts of interest, significance threshold.
- **Placeholders left in tables/figures** ("[TABLE]"), figure legends without abbreviations.
- **Weak sources for headline claims** (a news story for "fastest growing city in the world"). Replace with a peer-reviewed or UN/World Bank source.
- **Inconsistent hyphenation and labels** ("4-years", "Better"-WASH, "Not better"). Fix one form: "Better" WASH, "Not Better" WASH, 4 years.
- **Discussion missing the direction-of-bias sentence** for a limitation, or a strength claimed without saying what it guards against.

## QA pass (run on every section before handing it back)
1. Every number traces to his input; nothing new was invented. Abstract numbers = text numbers = table numbers.
2. Each effect estimate has effect size, 95% CI and P value, in the target journal's format, with the comparison group named.
3. Denominators: n with every %; incidence with units (per 100,000 PYO); follow-up length stated.
4. Causal verbs match design (randomized → protection; observational → association).
5. Non-significant results are reported as such, not as trends dressed as effects.
6. Defined labels, abbreviations and spellings are consistent; abbreviations defined at first use in abstract and text separately.
7. Methods subheadings and Results subheadings mirror each other.
8. Limitations each carry a direction-of-bias sentence; strengths say what bias they guard against.
9. Required sections for the target journal are present (ethics, registration, data availability, funding, contributions, conflicts, summary box for BMJ Global Health).
10. Banned words are absent.
