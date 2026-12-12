# Birkneh Tadesse: research-paper writing style profile

A living file. Update it whenever new reference documents are read.

## Sources read so far

**Published (ground truth for voice and rigor)**
- Tadesse BT, Khanam F, et al. Association among household WASH status and typhoid risk in urban slums: prospective cohort study in Bangladesh. *JMIR Public Health Surveill* 2023;9:e41207. doi:10.2196/41207
- Tadesse BT, Khanam F, et al. Prevention of typhoid by Vi conjugate vaccine and achievable improvements in household WASH: evidence from a cluster-randomized trial in Dhaka, Bangladesh. *Clin Infect Dis* 2022;75:1681–7. doi:10.1093/cid/ciac289

**Drafts (how work in progress looks)**
- Revised manuscript with tracked changes, Aug 2023, of the JMIR typhoid–WASH paper (pre-copyedit version of the published paper).
- Kang SSY, Chowdhury F, Park J, … Tadesse BT, et al. "Addressing endemic cholera with improved WASH in urban slums: a solvable problem?" Draft for *BMJ Global Health* (co-authored; used for draft patterns, not as a pure sample of his voice).

## Research program to draw on
- International Vaccine Institute (IVI), Seoul; field partner icddr,b (Qadri, Khan, Zaman), with Clemens, Marks, Kim, Oxford Vaccine Group (Liu, Pollard).
- Mirpur, Dhaka: Vi-TT typhoid conjugate vaccine cluster-randomized trial (150 clusters, ISRCTN11643110); earlier ICVB oral cholera vaccine + WASH trial; Kolkata typhoid WASH analysis (Im et al, CID 2021).
- Composite household WASH variable ("Better" vs "Not Better") derived by recursive partitioning in a training subpopulation, cut-off by Youden index on the ROC curve, validated in a separate subpopulation.
- Analyses in dynamic populations (births, in-migration, out-migration, deaths) with census updates every ~6 months; Cox models with robust sandwich SE for cluster design; mixed-effects Poisson models; protection = (1 − HR or IRR) × 100%.

## Title
- Descriptive and design-explicit: "[Exposure] and [outcome] in [setting]: [design] in [country]" (JMIR) or "[Intervention] and [exposure]: evidence from a [design] in [place]" (CID).
- Draft titles are sometimes finding-led ("Better existing WASH is associated with a reduced risk…"); final titles became neutral. Prefer the neutral form unless the journal favors declarative titles.

## Abstract
- Structured: Background → Objective(s) → Methods → Results → Conclusions (+ trial registration where relevant).
- Background: burden in one number-led sentence, then the gap in one sentence ("However, little is known about how…").
- Objective: "In this study, conducted in [place], we aimed to assess… and to evaluate…"
- Methods: design, population with n, exposure definition, model.
- Results: primary estimate with effect size, 95% CI and P value in one sentence; then the key subgroup; then the non-significant secondary result stated as non-significant ("although this association was not statistically significant in the multivariable model").
- Conclusions: "Our findings demonstrate/suggest that…" → practical implication for settings where major infrastructure change is hard → programme/policy sentence.

## Introduction (four to six short paragraphs)
1. Disease, cause, global burden with year of estimate and citation ("Based on 2019 data, approximately 9 million people…"). Clinical severity and AMR in one or two sentences.
2. Transmission route → why WASH matters → historical evidence (elimination in high-income countries attributed to WASH).
3. The constraint: large-scale WASH modernization needs "major financial, capital, and political commitment"; vaccines alone will not eliminate transmission. Hence feasible, achievable WASH improvements.
4. Setting: why urban slums; local incidence numbers with units (per 100,000 PYO).
5. Bridge from the group's own prior work, with its numbers: "Our earlier work demonstrated…" / "Earlier, we reported…" / "In a recent analysis, we demonstrated…". Then its limitation: "Notably, though, the data… were accrued more than 20 years ago, possibly limiting their generalizability…"
6. Aim as hypothesis and public health question: "Here we investigate whether…", "We reexamined the hypothesis that…", "We test this hypothesis using data from…", "Here, we extend these findings by addressing the public health question of…"

## Methods
- Subheadings by study component, in order: parent trial / study population → census and household data → outcome surveillance → exposure definition (variable selection, model development, validation) → statistical analysis → ethical considerations.
- Operational definitions are explicit and quotable: household = "persons sharing the same cooking pot"; fever = history ≥2 days or axillary temperature ≥38 °C; febrile visits within 14 days concatenated into one episode; case = episode with confirmed identity and a positive culture; home visit to confirm identity.
- Follow-up is defined precisely: start date for baseline residents, births and in-migrants; right-censoring at death, out-migration, end of study; first episode only.
- Exposure categorization is stated as done "based on substantive judgment aligned with the local context, and without prior knowledge of the [outcome] incidence rates" — a bias-control move he reuses.
- Analysis paragraph lists, in this order: model and time scale; proportional hazards check; adjustment for randomization strata (ward, distance to clinic, number of eligible children) plus covariates entered if associated at a stated P threshold (P<.15 or stepwise at 0.1); handling of missing covariate data; robust sandwich SE for cluster design effect; protection formula; secondary cluster-level analysis; collinearity check (VIF); software with packages (R: rpart, rpart.plot, pROC, survival, dplyr, glmmTMB); significance threshold "P<.05 (2-tailed)".
- Ethics: committees with protocol numbers, consent and assent ages, DSMBs, data storage, registry ID.

## Results
- Subheadings mirror Methods.
- First paragraph assembles the population: enumerated n and households, sex (%), mean age (SD), in-migrations, births, out-migrations/deaths, population at last census and ever followed (Figure 1, CONSORT), total cases and overall incidence per 100,000 PYO.
- Exposure-building results: bivariate HRs with CIs and P values for the variables selected, then the composite rule (dominant bifurcation named), cut-off, AUC, sensitivity, specificity in training then validation ("yielded comparable characteristics"), PPV/NPV.
- Primary result sentence pattern: incidence in exposed vs unexposed per 100,000 PYO → "a reduction in typhoid risk of 38% (95% CI 22-51; P<.001) after adjusting for covariates."
- Subgroups: "The reduction… was largely attributed to the protection associated with living in 'Better' WASH households among children <10 years old (aHR 0.49, 95% CI 0.36-0.66; P<.001)."
- Null/secondary results: "appeared inversely related…However, the association…was not significant in the adjusted multivariable model", followed by the methodological reason when known (collinearity precluded simultaneous estimation).
- Stepwise combined results (CID): describe the gradient from reference group upward, each with adjusted PE and CI; then the interaction test ("No evidence of statistical interaction… was observed (P = .740)").
- Tables and figures are cited in parentheses at the end of the sentence they support.

## Discussion
1. Opening: one paragraph restating what was done and the main finding with its number ("…with individuals in households with 'Better' WASH having a 38% lower risk of typhoid than those in households with 'Not Better' WASH, a reduction in risk that appeared primarily attributable to…").
2. Interpretation of subgroups with hedged mechanisms ("can be potentially explained by…", "there may be other behavioral disparities…, which could contribute to this discrepancy").
3. Comparison with own prior work and literature; differences "are, however, anticipated owing to the differences between the 2 settings including…".
4. Construct caution: component variables "are very likely to be markers of WASH facilities and practices, rather than the specific facilities and practices per se"; independence from socioeconomic status shows "it was likely that better WASH rather than greater affluence was responsible."
5. Limitations: "Some limitations should be noted while interpreting the results." / "Our study had several potential limitations." Then First, Second, Third… Each states the limitation plainly and the expected direction of bias ("which might make our analysis conservative", "would have attenuated estimates", "because differential sensitivity… would seem unlikely, the relative reductions… should not have been affected").
6. Strengths: "Despite these limitations, our analysis has several strengths. First,… Second,… Third,…" (prospective surveillance, dynamic cohort, blinded outcome ascertainment, cluster demarcation, external validation guarding against overfitting).
7. Implications for stakeholders (decision makers, researchers, clinicians; vaccine roll-out targeting; risk communication; AMR).
8. Close: "In conclusion, our findings suggest that…" / "Taken together, our findings help elucidate…" → "lend optimism to the notion that simple and inexpensive improvements… are possible" / "proof of principle" → what research should follow, and analyses under way.

## Sentences and pacing
- Medium to long declarative sentences; numbers inside the sentence (effect, 95% CI, P).
- One job per paragraph; linear argument, no rhetorical questions in the body (the cholera draft's question-mark title is a co-author's choice, not his default).
- Transitions he uses: However, Furthermore, Moreover, As such, As well, Similarly, Additionally, Consequently, Notably, though, Specifically, Finally, Taken together, In conclusion.
- First-person plural ("we", "our earlier work").
- Defined labels are kept in quotation marks consistently ("Better" / "Not Better" WASH).

## Causal language
- Randomized exposure (vaccine cluster assignment): "protection", "protective effectiveness (PE)", "conferred 85% protection".
- Non-randomized exposure (household WASH): "was associated with a 38% reduction in risk", "protective association", "protection associated with living in…". Avoid "effect of WASH" (the JMIR abstract's Methods said "protective effect"; prefer "protective association").
- Combined or interaction analyses: "independently associated with", "stepwise increase in protection", "no evidence of statistical interaction".
- Implications are conditional: "suggests", "may be an effective strategy", "can contribute to", "probably represents the minimum that can be achieved".

## Preferred terms
"existing/already existing improvements in WASH", "achievable and culturally acceptable", "salutary, already existing practices", "feasible and affordable", "attainable improvements", "densely populated urban slums", "hyperendemic", "dynamic population", "person-years of observation (PYO)", "first episode", "protective association", "overall protection", "proof of principle", "concerted approach", "public health question", "lend optimism to the notion that".

## Avoid
"delve", "tapestry", "testament", "pivotal", "crucial", "underscore", "landscape" (metaphor), "game-changer", "paradigm shift", hype adjectives, loaded descriptors of populations (e.g. "squalid"). Note: "pivotal", "crucial" and "underscore" appear in his past papers, but he has asked for them to be dropped.
