# Audit against the brief and marking scheme

Marking scheme rubric for every question (Distinction, 5/5): "Clear and complete answers with necessary explanation are provided. All answers are correct, and the information provided are relevant." The brief also asks each section to have an introduction, a justified method, results in tables/graphics, and critical analysis, with code placed beside each answer.

## Part A (50 marks)

| Requirement | Marks | Where | Evidence |
|---|---|---|---|
| Q1.1 Tokenisation with regex, NLTK, spaCy | 2 | Report 2.1; Group notebook | Code, all three outputs, difference table |
| Q1.2 Justify best tokeniser with outputs | 3 | 2.2 | NLTK chosen with 3 output-based reasons |
| Q1.3 Stop word and punctuation removal; stop words found | 2 | 2.3 | Filtered tokens, stop words found with counts (output) |
| Q1.4 Importance of filtering | 3 | 2.4 | 4 reasons plus limitations, from Data_1 |
| Q2.1 Importance of stemming | 3 | 3.1 | 4 reasons, drawbacks |
| Q2.2 Regex, Porter, Lancaster output | 3 | 3.2 | stemmer output table (words where stemmers differ), summary statistics |
| Q2.3 Differences using the output | 4 | 3.3 | Comparison table and analysis per stemmer |
| Q3.1 NLTK, TextBlob, regex POS tagging | 3 | 4.1 | Code, outputs, side-by-side table |
| Q3.2 Differences among taggers | 3 | 4.2 | Error analysis |
| Q3.3 Parse trees with code and output | 4 | 4.3 | CFG, 2 trees (text and figures), spaCy dependency comparison |
| Q4.1 Unsmoothed bigram by hand | 3 | 5.2 | Every bigram worked: 1/27 |
| Q4.2 Smoothed bigram by hand | 3 | 5.3 | Add-one, every bigram worked: 1/405000 (V = 9; V = 10 alternative stated) |
| Q4.3 Python for both models | 4 | 5.4 | Matches hand calculation exactly; unseen-bigram demo |
| Q5 Alternative tokeniser (each member) | 3 + 2 + 5 | 6.1 Charvi (Gensim), 6.2 Sama (BPE), 6.3 Kritikaa (TweetTokenizer) | Three different approaches, each with implementation, comparison table, better/worse/different verdict and evidence; one notebook each |

## Part B (50 marks)

| Requirement | Marks | Where | Evidence |
|---|---|---|---|
| Q1.1 Problem, dataset description and suitability, literature review, justification | 7 | 7.1.1 to 7.1.4 | SMS spam problem with error costs; dataset provenance; review of 9 studies; alternatives considered |
| Q1.2 EDA, critical analysis, n = 3 suggested models, all data preparation reported | 5 | 7.2.1 to 7.2.5; Notebook 1 | Duplicates (403), masking-tag artefact, length/surface features, top tokens; cleaning code with examples; stratified split; 3 models justified |
| Q2.1 Build supervised models | 10 | 8.1.1 to 8.1.3; Notebooks 2 to 4 | Pipelines (TF-IDF + model), CV and test results per model |
| Q2.2 Evaluation measures described | 3 | 8.2 | 7 measures with formulas and reasons, F1 chosen for tuning |
| Q2.3 Evaluate and present results | 3 | 8.3; Notebook 5 | Results table, majority baseline, bar chart, ROC/PR curves, bootstrap CIs |
| Q3.1 Hyper-parameters of all models explained | 4 | 9.1 | Shared TF-IDF and model-specific tables |
| Q3.2 GridSearchCV / RandomizedSearchCV with results | 8 | 9.2 | Grid (NB, LR) and randomised (SVM) searches; best parameters; before/after; 3 tuning figures; over-fitting check |
| Q4 Critical analysis, best model, comparison with previous work | 10 | 10.1 to 10.4 | McNemar tests, shared error analysis, interpretability; SVM selected; comparison table with Almeida et al. (2013) and Roy et al. (2020), plus a re-run of all three models under the original 30/70 protocol; further experiments by each member (own-model idea plus own Q5 tokeniser) and learning curves |

## Deliverables

| Deliverable | Status |
|---|---|
| Report as PDF | Done (`Report/TXSA_Group_Report.pdf`), DOCX included |
| Code as .ipynb with comments and clear output | Done: 9 notebooks, all run top to bottom with saved outputs |
| Part B dataset | Done (`Dataset/` and `Code/PartB/data/`) |
| Code beside each answer in the report | Done |
| APA 7th references, verified | Done: 29 references, each cited in text (see `References_Verification.md`) |
| Signed workload matrix | **Group to complete** (Appendix A and `Forms/`) |
| Names, TP numbers, cover | **Group to complete** |
| ~5,000 words | About 5,250 words of main text including tables; see README |

## Checks carried out

- Every notebook was executed from a clean kernel with no errors (Python 3.13, NLTK 3.10.4, spaCy 3.8.18, Gensim 4.4.0, tokenizers 0.23.3, scikit-learn 1.9.1).
- Every number in the report was copied from those runs and cross-checked (confusion matrices, CV scores, best parameters, CIs, McNemar counts).
- Every in-text citation was matched to a reference entry and vice versa by script.
- The test set was used only once per model after tuning; the vectoriser is inside the pipeline, so no leakage.

## Weaknesses found and fixed during the audit

- The data contains 403 duplicates; they were removed before splitting to avoid train/test leakage.
- Masking tags (`&lt;#&gt;`) occur only in ham and would have become a fake ham signal; they are neutralised in cleaning.
- A plotting bug hid the `class_weight=None` series in the LR and SVM tuning figures; fixed and re-run.
- A deprecated scikit-learn argument (`penalty="l2"`) produced warnings; removed (L2 is the default).
- Several draft claims were corrected after checking the outputs (e.g. most duplicates are ham, not spam; BPE does produce `[UNK]` for unseen characters).
- The main text (prose plus tables) was cut from about 8,300 to about 5,250 words without dropping any rubric item; full outputs remain in the notebooks.

## Remaining limitations (stated in the report)

- Only 131 spam messages in the test set, so confidence intervals are wide.
- The main comparison with Almeida et al. (2013) uses a different split; a same-protocol re-run was added (Notebook 5, Section 7), which is slightly optimistic because our hyper-parameters were tuned on data overlapping their test part.
- The further experiments in 10.4 reuse the same test set, so the best of them (BPE with Logistic Regression) is reported as a promising next step, not as the selected model.
- The 5:1 cost ratio in Sama's threshold experiment is an assumption, stated as such.
