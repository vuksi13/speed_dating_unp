# Change log: what we changed and why

A running list of every correction to the seminar, so you can explain to the professor what was done and why. Newest chapter at the bottom. Each entry says what was wrong or missing, what we changed, and the reason.

## Whole seminar

| What | Why |
|---|---|
| Cramér's V removed; effect size is now the gap in percentage points | Not part of the course; a percentage gap is easier to interpret |
| `car::vif` replaced with our own `vif_glm()` | The `car` package would not install; the result is the same for numeric predictors |
| Code hidden (`echo = FALSE`) in 33 blocks of chapters 2–6 that only print a table or chart; results still appear. Code stays visible where data is created or changed and for the chapter 7 hypothesis tests | Shorter seminar (about 2,100 fewer words); the full code is still in the Rmd file |
| Caching for the slow model chunks | A full knit took about 10 minutes; now it takes about 1 minute after the first knit |
| Hypothesis H5 (hypergamy) removed from the whole seminar: chapter 1 list (now four hypotheses), chapter 2 note, chapter 7 section and summary row, chapter 11 bullet | Our decision. The only available status measure was the partner's planned career, which isn't actual status; all participants have similar education; and `income` is area income, not personal income. The test also wasn't needed for the main goal (predicting the decision) |

## Chapter 1: Uvod

| What | Why |
|---|---|
| Added a note on three participants aged 18–19 | The text said "postdiplomci", but some are too young to be graduate students |

## Chapter 2: Opis i priprema podataka

| What | Why |
|---|---|
| Rewritten and shortened; column descriptions moved to an appendix | Easier to read; the full list stays available |
| Added a check of same home area via zip code (74 dates, p = 0.34) | The `from` column is free text and can't be compared; the result isn't significant, so it isn't added to models |
| Noted that the zip-code test is only a rough row-level check | Rows of the same person aren't independent |
| Noted in the column table that `income` is the area's median income, not personal income | It explains why the column isn't useful beyond its missing values |

## Chapter 3: Čišćenje podataka

| What | Why |
|---|---|
| `met`: 0 treated as "no" | In 7,993 of 7,993 rows the partner's `met_o` matches `met` with 0 recoded to 2; wave list shows 0 was used instead of 2 |
| All values outside the 1–10 scale set to NA (515 fields) | A 0 has no single meaning: its "yes" rate looks like a 1 for `prob`, but like nothing else for `shar` |
| Participant 66: `amb1_1` 53 changed to 5 | The other five traits sum to 95, so 5 makes exactly 100; 53 is the largest value in the column (next is 30). Logical imputation: strong evidence, not proof |
| `samerace` set to NA in 136 rows where one person's race is unknown | It said 0 ("different race") without real information. H3 now drops these rows automatically. Models fill NA with the most common value ("Ne"), so model input is the same |
| Partial preference answers: blank fields set to 0 (participants 129, 130, 528) | The filled fields already sum to 100, so the blanks mean 0 points. Left as NA, median imputation would add about 10 points per blank and push the sum over 100 |

## Chapter 4: Nedostajuće vrednosti

| What | Why |
|---|---|
| Missingness test excludes invalid values (zeros) | They weren't skipped ratings, so counting them as missing mixed two different things |
| Added a per-person test (paired Wilcoxon) next to the chi-square | Rows of the same person aren't independent; the per-person test showed that only `shar` keeps a real link with the decision (−12.5 points) |
| "189 fully blank forms" corrected to 186 fully blank + 3 with only invalid values | The original count was wrong |
| Added a bar chart of the "yes" share by number of blank ratings | Shows the drop from 43.5% to 2.1% at a glance |
| Counts updated after the chapter 3 fixes: 58 columns with NA, 6,270 complete rows (74.8%) | `samerace` now has NA values; the preference zeros made 30 more rows complete |

## Chapter 5: Ekstremne vrednosti

| What | Why |
|---|---|
| Intro compares three methods (boxplot, z-score, IQR) and explains why IQR is the main one | Quartiles don't depend on the extreme values and don't assume a normal distribution |
| `exphappy` added to the check (29 flagged columns) | It was missing from the list |
| Rewrote the IQR examples with actual numbers (reading: fence 4, 26 people; `attr1_1`: fence 40, 39 people) | The old "middle 50%" wording and "about 20 points" were confusing |
| Model sensitivity check without extreme ages (chapter 10: AUC 0.821) | Shows the result doesn't depend on these participants |

## Chapter 6: Eksplorativna analiza

| What | Why |
|---|---|
| New section "Izbor promenljivih": correlation of all 51 numeric columns with `dec` | Answers "why these variables?": only the 8 date ratings have correlation ≥ 0.1; 35 columns are below 0.05 |
| Ratings boxplot now ordered by mean, with the mean as a red dot; table shows mean, median and SD | The text talked about means while the graph showed medians, so they seemed to disagree |
| Explained what standard deviation means (e.g. `shar` SD 2.11 = about two points from its mean) | The number was given without explanation |
| Explained how the attractiveness graph is built (e.g. men gave a 7 on 855 dates and said yes on 510 → 59.6%) | It wasn't clear what each point means |
| Corrected: at low attractiveness ratings women say yes slightly more often, not "identically"; men are higher only at ratings 6–9; women at 9 are 74.9%, not "over 75%" | The old text didn't match the data |
| "Even for women, attractiveness pulls hardest" changed to point to H4 | Chapter 6 never showed women separately |
| Small vs large events: noted that size is the same for everyone at one event | The difference can come from other differences between events |
| "Druga tabela" fixed; tables printed as real tables | The first output was a chart, not a table |
| Clarified the preference scale is 100 points for everyone | Waves 6–9 answered on 1–10 but the data were already converted to 100 |
| Conclusion as prose instead of bullets; filler words removed | Shorter and easier to read |

## Chapter 7: Statistički testovi

| What | Why |
|---|---|
| H2 now also tested per person: for each person, how many percentage points the yes-chance rises per attractiveness point; men vs women with Mann-Whitney | The logistic model runs on rows, which aren't independent, so its p < 0.001 overstates certainty. Per person: men 16.5, women 15.0 points per rating point (p = 0.034). H2 still holds, but the gender difference is small |
| Removed the two Q-Q plots (H1 and H3 age); normality is now shown with the Shapiro-Wilk test (H1) and the skewness coefficient (H3) | Shorter; the numbers give the same conclusion as the plots |
| Dependence note rewritten as prose: every hypothesis is checked per person where possible | Previously only H1 and race were tested per person |
| H4: dropped the claim that negative sincerity/ambition coefficients mean partners were "rated high out of politeness" | That was a guess not supported by the data; the text now says what the coefficient means (no extra information once other ratings are in the model) |
| H4: H0 reworded ("the most important stated traits are the ones that most affect decisions") | The old wording promised a formal test of rank agreement that the chapter doesn't do |
| H3 age: effect size in the summary table 0.52 → 0.525 | Matches the text |
| Prose shortened throughout; filler removed | The chapter had to be shorter |

Later fix: the intro sentence "veličina efekta koliko je velik" was unclear. It now says the effect size (e.g. the gap in % of "yes") shows how big the difference is and whether it matters in practice.

## Chapter 8: Nove promenljive

| What | Why |
|---|---|
| Corrected the age-direction text: only men say "yes" most often to same-age partners (53.1%, lower at 3+ years younger 46.0% or older 42.9%); for women the rate is flat (37.3–37.8%), lower only for partners 3+ years older (34.8%) | The old text said both genders prefer same-age partners, which isn't true for women |
| Same field of study now also tested per person (paired Wilcoxon: 325 people, 50.2% vs 42.6%, p = 0.002) | Row-level chi-square ignores repeated rows per person; the per-person test confirms the effect |
| Removed the table of "yes" by number of blank ratings | It repeated the chart from chapter 4 |
| Merged the correlation table and the single-column AUC table ("global rating") into one table that also shows range and blanks; replaced the long `summary()` printout | Same information in one table instead of three outputs |
| Descriptive tables print without code (`echo = FALSE`); code is shown only where data is created or changed | Fewer pages; the full code is still in the Rmd |
| Rare-category code simplified into one chunk; the saved data set is byte-for-byte identical | Shorter; model results don't change |
| Chapter about 40% shorter (3,053 → 1,822 words) | The seminar has to be shorter |

Also tested (not added): extra feature ideas from an outside suggestion: minimum and spread of the six ratings, partner's attractiveness minus own self-rating (`attr - attr3_1`), same race × race importance, same career, a blank-form flag, and counting blanks over 6 traits instead of 8. None improved the lasso in cross-validation (all within ±0.001 AUC, most slightly lower; all together 0.833 vs 0.835), so the model stays as it is. The suggested "person-centered attractiveness" already exists as `attr_relativno`, in the stricter version that uses only earlier dates.

## Chapter 9: Mašinsko učenje

| What | Why |
|---|---|
| Explained why the baseline model's AUC is 0.47, not 0.50 (each fold gets a slightly different constant, so pooled predictions aren't identical) | The table showed 0.47 without explanation; a likely defence question |
| Noted that logistic regression has almost the same F1 as lasso (0.699 vs 0.698) because it finds more real "yes" answers | The old text called lasso best without mentioning this |
| "Improvement of about 2 percentage points in AUC" changed to "about 0.02" | AUC isn't a percentage |
| Removed the claim that the lasso without `like` "stays close in accuracy" | It wasn't checked |
| The kNN "curse of dimensionality" explanation is now called an assumption, tested in chapter 10 | It was stated as a fact before being tested |
| Metrics and models described in two short tables instead of bullet lists; metric code and library loading hidden; fold-size printout removed | About 31% shorter (2,524 → 1,737 words); model code unchanged, results identical |

## Chapter 10: Iteracije modela

| What | Why |
|---|---|
| VIF section now says what we do with the result: columns stay, because lasso and ridge handle overlap (lasso dropped `prosek_ocena` itself), but plain logistic regression coefficients for these columns aren't interpreted. Also added `ponderisana_ocena` VIF 14.7 in the first model | The old text measured multicollinearity but never said what follows from it |
| kNN result stated with numbers (13 columns vs all: AUC 0.826 vs 0.768 at k = 51) instead of "fully confirms our hypothesis" | Overclaim removed; the numbers show it |
| Bootstrap: "the model separates classes stably and reliably" replaced with what the interval shows (the lower bound 0.783 is far above 0.5; the interval is about 0.07 wide, so 0.01–0.02 differences between models aren't reliable) | Overclaim removed |
| Lasso recall at threshold 0.5: 66.5% → 66.6% | Matches the output |
| Plot, table and check code hidden (λ curves, kNN grid, coefficients, threshold plot, overview, ROC, like/prob, sensitivity checks); preview of six test probabilities removed; the two sensitivity checks merged into one paragraph | About 36% shorter (3,939 → 2,514 words); all results identical after re-running |
| Baseline model explained in chapters 9 and 10: it always says "no", so its accuracy equals the share of "no" (57.3% in training, 60.9% in test); on the test set its AUC is exactly 0.50 because every date gets the same constant | The two chapters showed different numbers for the same model without saying why |
| "uprosečava" replaced with "uzima prosek mnogo sastanaka, pa predviđanje postaje previše uopšteno" | Awkward word |
| Regression imputation: added what happens on single dates. On 39 dates whose given ratings average 4 or lower, the average "yes" probability drops from 0.08 to 0.05, but all were far below 0.5 already (none ended in "yes"), so the decision changes on only 72 of 6,732 dates (cross-validation, test set not used) | The text said the results are the same without showing that low-rated partners don't get a wrong prediction from the median |
| Bootstrap now also measures the AUC difference between logistic regression and lasso on the same samples: 0.006, interval −0.017 to 0.028, lasso better in 28% of samples | Logistic regression beat lasso on the test set; this shows the gap is within chance, so keeping lasso (best in cross-validation) is justified. The lasso interval itself is unchanged (0.783–0.857) |

## Chapter 11: Zaključak

| What | Why |
|---|---|
| H2: added the per-person check (16.5 vs 15.0 percentage points per attractiveness point, p = 0.034) and "the difference between genders is small" | The conclusion only gave the row-level model, which overstates certainty |
| H3 age: probability of superiority 0.52 → 0.525, p < 0.001 → p = 0.00013 | Matches chapter 7 |
| H4: "u potpunosti potvrđena kroz dve nezavisne provere" → "potvrđena, izraženije kod žena"; noted that the after-event survey covers waves 15–21 | Overclaim: both checks use the same people, so they aren't independent; wording now matches the chapter 7 summary table |
| Models: "regularized linear models give the best results" → "lasso and ridge were best in cross-validation"; added that logistic regression's 0.006 test advantage is within chance (bootstrap) | On the test set logistic regression scored highest, so the old sentence was only true for cross-validation |
| kNN: "AUC rose from 0.768 to 0.828" → "from 0.768 to 0.826 at k = 51"; "demonstrated that it solves the curse of dimensionality" softened | The old numbers compared different k values (51 vs 151) |
| Limitations: "is a direct consequence of the four-minute format" → "probably partly because" | It's an interpretation, not something the data shows |
| Added an opening sentence that the main results were also checked per participant; text tightened throughout | Ties the conclusion to the method used in every chapter; 750 → 644 words |

## Final pass (outside review, 28 Nov)

| What | Why |
|---|---|
| Chapter 1: added a note that code for charts, summary tables and helper checks is hidden, and that the full code is in the Rmd file | The assignment asks for code at each step; this explains why some steps show only the output |
| Chapter 6: the two bar charts no longer cut off labels (`0.51`, `27.2`) or the title; labels always show the same number of decimals (0.40, 18.0); legend moved below the chart | Labels and title were clipped at the right edge |
| Chapter 7, H3 age: added a per-person check (paired Wilcoxon). For 492 people, the average age gap is 3.46 years on "yes" dates and 3.90 on "no" dates (p < 0.001), and 61% of people say "yes" to partners who are closer in age on average. Conclusion changed from "negligible" to "real but small (under half a year)" in chapter 7, its summary table, and chapter 11 | Every other hypothesis was checked per person except this one. The row-level test mixes different people, like with race, and hid part of the effect |
| Chapter 7, H4: "dva nezavisna načina" → "dva načina" | Both checks use the same people, so they aren't independent (same fix as chapter 11) |
| Chapter 9: the metric functions (`auc()`, `metrike()`) are now shown | They are used in every model evaluation, so they're core code, not display code |
| Chapter 10: "Desno, gde je kazna skoro nula" → "Levo" under the λ plot | Penalty grows from left to right, so the near-zero penalty is on the left |
| Chapter 10: explained why lasso F1 at threshold 0.5 is 0.697 here and 0.698 in chapter 9 | `cv.glmnet()` randomly splits people inside each fold, and here it runs from a different random state. Making them equal would require re-running and changing all chapter 9 results |
| Chapter 10: removed the first confusion matrix (0/1); only the Da/Ne version next to the ROC curves remains | The same matrix was printed twice |
| Chapter 10: noted that regression imputation only changes the six ratings; `prosek_ocena`, `ponderisana_ocena` and `attr_relativno` stay median-filled | That's what the code does; better to state it than have it found |
| Chapter 10: comment in the final test code saying where `izbaci_knn`, `najbolji_knn` and `najbolji_prag` come from | They are created in chunks whose code is hidden |

Not changed: counting `broj_na_ocena` over 6 ratings instead of 8 (without `like` and `prob`). We already tested it in chapter 8 (cross-validation AUC 0.834 vs 0.835 now), so the change would only lower the result slightly and move every model number. `like` and `prob` are left out of the models because their values almost restate the decision. Whether the fields are empty doesn't reveal the decision, apart from fully blank forms, which the six ratings already show.

## Later chapters affected by earlier fixes

None left: all chapters are reviewed.


Numbers already updated in chapters 7–10 after the chapter 3 fixes: H4 now has 124 people (participant 528 was dropped before because of a blank field), attractiveness 24.0 → 32.4 points; small model changes (logistic regression CV accuracy 74.9%, test 75.8%; recall at threshold 0.35: 84.8%). Main results unchanged: lasso test AUC 0.821, accuracy 75.1%.
