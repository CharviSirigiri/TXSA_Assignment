# Assignment Audit: CT107-3-3-TXSA Text Analytics and Sentiment Analysis

Audit date: 22 December 2026. Group: Charvi, Sama, Kritikaa.

**How this audit was done.** The brief, marking scheme, cover sheet and workload form were read in full. The report, all 9 notebooks and the sample assignment were read. All 9 notebooks were re-run from start to finish with the versions in `requirements.txt` (on Python 3.12.3), and their output was compared with the saved output. Extra checks were run on your data. Links were tested. Anything that could not be checked is marked **Not verified**.

> **A note on scope.** The request described this as a *computer vision* project (image preprocessing, segmentation, morphology). The brief is for **text analytics**. There are no images in this assignment, so those headings are answered with their text equivalents, listed in Section 2.3. Do not add image processing content to the report.

**Priority labels:** **Critical** = must fix before submitting. **High** = important for Distinction. **Medium** = a real improvement. **Optional** = only if time is left.

---

## 1. Executive Summary

**The technical work is strong and complete. What could cost marks now is the submission itself, the individual writing, and a few claims in the report that your own results do not support.**

| Area | Judgement |
|---|---|
| Every question attempted | Yes. All 9 questions (A Q1 to Q5, B Q1 to Q4) are answered |
| Code runs and results are correct | Yes. Every score in all 9 notebooks was reproduced |
| Dataset is genuine | Yes. Your file is byte-for-byte identical to the official UCI download |
| Data leakage | No serious problem. Duplicates are removed before the split and TF-IDF is inside the pipeline |
| Report matches the code | Mostly. Seven claims need correcting (Section 10) |
| Individual component | **Not ready.** Still marked as draft text to be rewritten by each member |
| Ready to submit | **No** |

**The seven most important actions**

1. **Critical:** Submit by **25 December 2026** (confirmed by Charvi). Late work gets zero. The Word report now shows this date, but the **PDF still says 21 December** on its cover and page 2, so replace the cover and export the PDF again.
2. **Critical:** Each member rewrites their own sections. The report has 9 "DRAFT for ..." notes and the notebooks have 15.
3. **Critical:** Fill in TP numbers, intake code, lecturer, cover, and the signed workload matrix.
4. **Critical:** Ask the lecturer which vocabulary size (V) to use in Part A Q4.2. The answer changes your final number.
5. **High:** Report the preprocessing experiment that is in Notebook 5 but missing from the report. It contradicts a claim in Section 10.3.
6. **High:** Expand the literature review (Part B Q1.1, 7 marks). It is the thinnest part of the report.
7. **High:** Cite the dataset itself, with its link, and add the confusion matrices.

---

## 2. Understanding of Assignment Requirements

### 2.1 What the brief asks for

- **Part A (50 marks):** practical text preprocessing with NLTK, `re`, spaCy and TextBlob on three small files. The marks are split between showing output and **explaining it using that output**. Q5 (10 marks) is individual.
- **Part B (50 marks):** choose a dataset, review the literature, explore the data, build one model per member, tune every model with `GridSearchCV` or `RandomizedSearchCV`, then compare critically with earlier work.

### 2.2 What the marker is looking for

The marking scheme uses the same wording for every question. Distinction (5) is:

> "Clear and complete answers with necessary explanation are provided. All answers are correct, and the information provided are relevant."

Credit (4) is "Clear, complete yet **very basic explanation** is provided but briefly discussed". So the difference between Credit and Distinction is **depth of explanation, correctness and relevance**. It is not the number of techniques. Your code already goes further than the brief asks. Your explanations are often very short.

### 2.3 Image terms in the request and what they mean here

| Term in the request | Equivalent in this project | Where |
|---|---|---|
| Image preprocessing | Lower-casing, masking numbers and URLs, expanding negation | Notebook 1, cell [11] |
| Segmentation | Tokenisation | Part A Q1, Q5 |
| Morphological operations | Stemming (word morphology) | Part A Q2 |
| Feature extraction | TF-IDF, word and character n-grams | Notebooks 2 to 4 |
| Classification and evaluation | Naive Bayes, Logistic Regression, SVM | Notebooks 2 to 5 |

### 2.4 Inconsistencies in the official documents

| Issue | What to do | Priority |
|---|---|---|
| Hand-in date: the report PDF's cover and page 2 say **21 December**; the supplied brief's cover says **25 December** | Settled: it is 25 December. Use the supplied cover with that date and export the PDF again | **Critical** |
| Part B weights differ: the marking sheet gives Q2 = 16 and Q4 = 10, but the rubric beside it says 14% and 12% | Nothing to fix. Treat Q4 (discussion) as worth at least 10 | Optional |
| Brief says 5,000 words but not whether tables, captions or code count | Ask the lecturer in the same email | **High** |

---

## 3. Marking Scheme Compliance Table

"Full" means the requirement is met. The last column says what would lift it to Distinction.

### Part A (50 marks)

| Question | Marks | Where | Status | Weakness | What to do | Priority |
|---|---|---|---|---|---|---|
| Q1.1 Tokenise with regex, NLTK, spaCy | 2 | Report 2.1; group notebook [3] to [6] | Full | None | Nothing | - |
| Q1.2 Justify the best tokeniser using output | 3 | Report 2.2; [7], [8] | Mostly | The *isn't* and *2.5* examples are described, but their output (cell [7]) is not shown. That output also shows spaCy handles them **as well as** NLTK | Add a screenshot of cell [7]. Say that only *open-class* and the line break separate NLTK from spaCy | **High** |
| Q1.3 Remove stop words and punctuation, list those found | 2 | Report 2.3; [9], [10] | Full | None | Nothing | - |
| Q1.4 Importance of filtering | 3 | Report 2.4 | Full | Only one source | Add one sentence linking to the Part B result that filtering did not help there (Section 5.2) | **High** |
| Q2.1 Importance of stemming | 3 | Report 3.1 | Mostly | One short paragraph for 3 marks | Explain over-stemming and under-stemming with one word each from Data_1 | **Medium** |
| Q2.2 Regex, Porter, Lancaster output | 3 | Report 3.2; [11] to [13] | Full | None | Nothing | - |
| Q2.3 Differences using the output | 4 | Report 3.3 | Full | Good, specific analysis | Nothing | - |
| Q3.1 Three POS taggers | 3 | Report 4.1; [14] to [17] | Full | None | Nothing | - |
| Q3.2 Differences between taggers | 3 | Report 4.2 | Mostly | Says the statistical taggers use context, but cell [18] shows them **failing** on *book* as a verb, and this is not reported | Report it honestly (Section 10, item 4) | **High** |
| Q3.3 Parse trees with code | 4 | Report 4.3; [19] to [21] | Full | Better than expected: two trees plus a dependency parse | Nothing | - |
| Q4.1 Unsmoothed by hand | 3 | Report 5.2 | Full | Re-checked: 1/27 is correct | Nothing | - |
| Q4.2 Smoothed by hand | 3 | Report 5.3 | Correct for V = 9 | Your course may teach a different V (Section 5.3) | Ask, then match the taught method | **Critical** |
| Q4.3 Python for both models | 4 | Report 5.4; [22] to [27] | Full | Exact fractions, matches by-hand work | Update only if V changes | - |
| Q5 Individual alternative | 10 | Report 6.1 to 6.3; three notebooks | Work done, **writing not done** | Text is marked as a draft for each member to rewrite | Each member rewrites their own | **Critical** |

### Part B (50 marks)

| Question | Marks | Where | Status | Weakness | What to do | Priority |
|---|---|---|---|---|---|---|
| Q1.1 Problem, dataset, **comprehensive** literature review | 7 | Report 7.1 | **Partial** | The review is two short paragraphs. The dataset itself is not in the reference list and has no link | Section 5.4 and Section 6 | **High** |
| Q1.2 EDA, preparation, n models | 5 | Report 7.2; Notebook 1 | Mostly | Bigrams are tuned but never explored. No link to the ablation result | Add a bigram table (Section 14, change 4) | **Medium** |
| Q2.1 Build models | 10 | Report 8.1; Notebooks 2 to 4 | Work done, writing in draft | Three DRAFT notes. Explanations are 2 to 3 sentences each | Each member rewrites and expands | **Critical** |
| Q2.2 Evaluation measures | 3 | Report 8.2 | Full | None | Nothing | - |
| Q2.3 Results | 3 | Report 8.3; Notebook 5 | Mostly | Confusion matrices exist in Notebooks 2 to 4 but **none is in the report** | Add one combined figure (Section 14, change 1) | **High** |
| Q3.1 Explain hyper-parameters | 4 | Report 9.1 | Full | Table entries are brief | Explain `C` and `alpha` in a sentence each, in your own words | **Medium** |
| Q3.2 Tuning with results | 8 | Report 9.2 | Full | Best `C` for Logistic Regression is on the edge of the grid | Add the wider search result (Section 7.3) | **Medium** |
| Q4 Critical analysis, best model, previous work | 10 | Report 10 | Mostly | Some claims go further than the evidence. Member paragraphs are drafts | Section 10 | **High** |

### Deliverables

| Item | Status | Priority |
|---|---|---|
| Report as PDF | Exists, but contains placeholders and draft notes | **Critical** |
| `.ipynb` files with comments and clear output | Ready, apart from draft notes and TP numbers | **Critical** |
| Part B dataset | Ready: `1_TO_SUBMIT/Code/PartB/data/SMSSpamCollection.tsv` | - |
| Completed cover | Names and TP numbers missing | **Critical** |
| Signed workload matrix | Empty. The supplied form has sample percentages in it; replace them | **Critical** |

---

## 4. Current Project Evaluation

### 4.1 What is already done well

- Two rounds of duplicate removal (403 exact, then 112 after cleaning) **before** the split.
- You noticed that the `&lt;#&gt;` tags appear only in ham and neutralised them. This is a real insight, and many projects using this dataset could miss it.
- TF-IDF is learnt inside each training fold, so test information does not leak in.
- F1, MCC and false positive rate are used, not just accuracy.
- Confidence intervals, McNemar's test, near-duplicate check, learning curves and error analysis.
- A re-run under the original 30/70 benchmark set-up.
- The Q5 tokenisers are tested again in Part B, which links the two halves.

### 4.2 Reproduced results

Test set: 1,012 messages, 118 spam. All values below were reproduced.

| Model | CV F1 | Test F1 | MCC | Ham blocked | Spam missed |
|---|---|---|---|---|---|
| Naive Bayes (Charvi) | 0.930 | 0.944 | 0.937 | 4 | 9 |
| Logistic Regression (Sama) | 0.946 | 0.966 | 0.961 | 2 | 6 |
| Linear SVM (Kritikaa) | 0.950 | 0.966 | 0.961 | 2 | 6 |

The only differences between the two runs were the order of features with tied values, run times, and figure size.

### 4.3 What was changed during this audit

| Change | Reason |
|---|---|
| Hard-to-read cells in Notebooks 1, 2 and 5 rewritten in simpler steps | You asked for clear code. All notebooks were re-run and the results are the same |
| Plain explanations added above the cleaning code (Notebook 1) and the McNemar code (Notebook 5) | These are the two hardest cells to explain in a viva |
| Cells shown in your report screenshots were **not** changed | So your 53 screenshots still match |
| `Report/figures/` removed | It held charts from an **older run** that contradicted the report. The report has the right ones embedded |
| `all_messages_original_order.csv`, `eda_features.csv`, `model3_svm_char.joblib` removed, with the lines that used them | Not used by any later step |
| `Supporting/Marking_Scheme_Audit.md` removed | Replaced by this file. It had old numbers (131 test spam instead of 118) |

Everything removed is still in the git history.

---

## 5. Individual Research Audit

### 5.1 Is each technique properly researched?

Key: Y = done, P = partly, N = missing.

| Technique | How it works | Why it fits | Alternatives | Evidence cited | Linked to code | Own results | Gap to close |
|---|---|---|---|---|---|---|---|
| Regex, NLTK, spaCy tokenisers | Y | Y | Y | Y | Y | Y | Show cell [7] |
| Gensim (Charvi) | Y | Y | P | P | Y | Y | Own words |
| BPE (Sama) | Y | Y | N | Y | Y | Y | One sentence comparing BPE with WordPiece |
| TweetTokenizer (Kritikaa) | Y | Y | N | P (documentation only) | Y | Y | One academic source on tokenising informal text |
| Stop word removal, stemming in Part B | Y | P | N | **N** | Y | Y, **but not reported** | Section 5.2 |
| TF-IDF | **P** (one sentence) | P | N | Y | Y | Y | Give the formula, and say why not plain counts |
| Naive Bayes | P | Y | Y (3 variants) | Y | Y | Y | Expand, own words |
| Logistic Regression | P | Y | P | P | Y | Y | Expand, own words |
| Linear SVM | P | Y | P | Y | Y | Y | Expand, own words |
| Search methods | Y | Y | Y | Y | Y | Y | None |
| Evaluation measures | Y | Y | Y | Y | Y | Y | Cite a source for McNemar's test |

### 5.2 The missing finding: preprocessing did not clearly help (High)

Notebook 5, Section 10 tests cleaning with and without stop word removal and stemming. **The report never mentions it.** The results (cross-validated F1, re-tuned) are:

| Model | No extra cleaning | Stop words only | Stemming only | Both (your pipeline) |
|---|---|---|---|---|
| Naive Bayes | **0.945** | 0.936 | 0.936 | 0.930 |
| Logistic Regression | **0.948** | 0.942 | 0.946 | 0.946 |
| Linear SVM | 0.944 | 0.948 | 0.950 | **0.950** |

- For Naive Bayes the full cleaning gives the **lowest** score of the four. For the other two the differences are tiny.
- All differences are smaller than the spread between folds (0.014 to 0.028), so the fair conclusion is "no clear benefit", not "harmful".
- This matters because Part A Q1.4 and Q2.1 argue these steps are important, and Section 10.3 says the gain over the benchmark "comes from pre-processing and tuning".

**Why this is good news.** It is an honest, original result that ties Part A to Part B. Published work also treats preprocessing as something to test for each task: [Uysal and Gunal (2014)](https://doi.org/10.1016/j.ipm.2013.08.006) compared combinations of tokenisation, stop word removal, lower-casing and stemming in two languages and two domains. Read the paper before you quote its conclusions; only its record and scope were checked here.

**Action:** put the table in Section 7.2.2 or 10.1 with a short discussion, then correct the sentence in 10.3.

### 5.3 The vocabulary size question in Q4.2 (Critical)

There is more than one accepted way to count V, and the final answer depends on it.

| Method | Denominator | Sentence probability |
|---|---|---|
| Your main answer: V = 9, `<s>` not counted | C + 9 | 1/405000 ≈ 2.469 × 10⁻⁶ |
| Your alternative: V = 10, both pads counted | C + 10 | 512/418161601 ≈ 1.224 × 10⁻⁶ |
| V = 10 plus 1 for an unknown word | C + 11 | 1/1555848 ≈ 6.427 × 10⁻⁷ |

The sample group used the third method and described it as "**per course convention**". That may or may not be true for your class. Your V = 9 is a sound choice, because `<s>` is never predicted. However, if your lecture slides use another method, a marker with an answer sheet may mark it wrong.

**Action:** check the lecture slides on add-one smoothing. If they differ, make the taught method the main answer and keep the others as one line of discussion. Changing it affects report 5.1 and 5.3 to 5.4 and notebook cells [23] to [27], and Screenshots 19 and 21 to 24 need retaking.

### 5.4 Literature review (High)

This has the most room for improvement. The brief asks for a **comprehensive** review for a 7-mark question, and yours is two paragraphs that mostly list one finding per paper.

What to add:

1. **A comparison table** with columns: study, dataset and size, features, model, measures reported, main result, limitation.
2. **More on short messages.** [Cormack, Gómez Hidalgo and Puertas Sanz (2007)](https://doi.org/10.1145/1321440.1321486) studied filters for SMS, blog comments and e-mail summaries, and reported that bag-of-words filters could be improved substantially with different features. This supports Kritikaa's character n-gram experiment.
3. **Recent work.** Your newest study is from 2020. [Salman, Ikram and Kaafar (2024)](https://doi.org/10.1109/ACCESS.2024.3364671) built a set of more than 68,000 SMS messages and found that existing models are vulnerable to evasion techniques. This supports your "old data" limitation with evidence.
4. **Disagreement between studies.** For example, Naive Bayes did well on e-mail but caught only 52.06% of spam in the SMS benchmark. Explain why.
5. **A clear link** from each gap to what your project does about it.

---

## 6. Dataset Audit and Verified Dataset Links

### 6.1 SMS Spam Collection v.1 (Part B)

| Item | Detail | Checked? |
|---|---|---|
| Official page | https://archive.ics.uci.edu/dataset/228/sms+spam+collection | Works |
| Direct download | https://archive.ics.uci.edu/static/public/228/sms+spam+collection.zip | Works |
| Dataset DOI | https://doi.org/10.24432/C5CC84 | Works, leads to the UCI page |
| Original authors' page | https://www.dt.fee.unicamp.br/~tiago/smsspamcollection/ | **Did not respond.** Use the UCI link instead |
| Paper | [Almeida, Gómez Hidalgo and Yamakami (2011)](https://doi.org/10.1145/2034691.2034742) | DOI works |
| Benchmark paper | [Almeida, Gómez Hidalgo and Silva (2013)](https://dergipark.org.tr/en/pub/ijiss/article/167834) | Found in search; page not opened from here |
| Size | 5,574 messages: 4,827 ham (86.6%), 747 spam (13.4%) | Matches your notebook |
| Format | Plain text, one message per line: label, tab, message | Checked |
| Licence | CC BY 4.0 on the UCI page | Checked |
| Your copy | Identical to the official file (477,907 bytes) | Checked byte by byte |

**Where the messages come from** (from the official `readme`):

| Source | Ham | Spam |
|---|---|---|
| NUS SMS Corpus (Singapore) | 3,375 | 0 |
| Caroline Tag's PhD thesis | 450 | 0 |
| Grumbletext website (UK complaints forum) | 0 | 425 |
| SMS Spam Corpus v0.1 Big | 1,002 | 322 |

**A limitation worth explaining well (High).** Three of the four sources contain only one class. A model can therefore score well partly by learning **where a message came from**. In your training data, *lor* appears in 120 ham and 0 spam messages, and *da* in 98 ham and 0 spam. You mention this briefly in 7.2.4. The table above turns it into a proper, sourced argument.

It also means "manually labelled" (used in 7.1.2, 7.1.4 and 7.2.4) should be worded carefully. The readme says the Grumbletext spam was extracted by hand, while the NUS and thesis messages were collected as legitimate messages. "Labelled by source, with the spam extracted by hand from a complaints site" is closer to the readme.

**Missing from your report (High):** the dataset is not in your reference list and no link is given. Add:

> Almeida, T., & Gómez Hidalgo, J. M. (2011). *SMS Spam Collection* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CC84

### 6.2 Part A files

`Data_1.txt`, `Data_2.txt` and `Data_3.txt` match the checksums stored in the supplied `Part A Dataset.rar`, so you have the right versions. **The sample group's `Data_3.txt` has a different test sentence**, so their answer (2/27) is not comparable with yours (1/27).

### 6.3 Other resources used

| Resource | Used for | Status |
|---|---|---|
| Brown corpus (through NLTK) | Training Sama's BPE | Downloads correctly. **Not cited in the report.** Ask Sama to add the citation NLTK gives (Medium) |
| Penn Treebank | Background on taggers | [Cited](https://aclanthology.org/J93-2004/), link works |
| `en_core_web_sm` 3.8.0 | spaCy parsing | Installs correctly |

### 6.4 Would another dataset help?

| Dataset | Benefit | Recommendation |
|---|---|---|
| "Super" SMS dataset from Salman et al. ([paper](https://doi.org/10.1109/ACCESS.2024.3364671), [preprint](https://arxiv.org/abs/2210.10451)) | Newer and much larger | **Optional.** Cite it as future work. The download location was **not verified**. Changing datasets now would mean redoing Part B |
| IMDB reviews (used by the sample) | Balanced, well known | **Do not switch.** A different task, and it would copy the sample |

Your dataset meets the "medium size" requirement. Keep it.

---

## 7. Code and Technical Implementation Audit

### 7.1 Stage by stage

| Stage | File and cell | Result |
|---|---|---|
| Loading | Notebook 1 [2] | Correct. `QUOTE_NONE` prevents lost rows; 5,574 loaded |
| Duplicates | Notebook 1 [4], [6], [17] | Correct, before the split |
| Cleaning | Notebook 1 [11] `clean_text` | Works. Small gap: Section 7.2 |
| Split | Notebook 1 [18], [19] | Correct: stratified, fixed seed, leakage check |
| Features | `TfidfVectorizer` inside each `Pipeline` | Correct |
| Models | Notebooks 2 to 4 [3] | Correct |
| Tuning | Notebooks 2 to 4 [5] | Correct, training data only |
| Evaluation | `evaluate()` in Notebooks 2 to 4 [2] | Correct, same function for all members |
| Statistics | Notebook 5 [8], [9] | Correct: exact McNemar with Holm correction |
| Benchmark re-run | Notebook 5 [13] | Correct, and its caveat is stated |
| Q4 bigrams | Part A [22] to [27] | Correct |

### 7.2 Issues found

| # | Issue | Evidence | Effect | Priority |
|---|---|---|---|---|
| 1 | The preprocessing test is missing from the report | Notebook 5 [17] | Report contradicts its own code | **High** |
| 2 | `expand_negation` handles *don't* but not *dont*, *cant*, *wont* | 257 ham and 12 spam messages contain a form without an apostrophe | Low. The word survives as its own token, so meaning is kept but split between two features | **Medium**: state as a limitation. Do not change the code now, as every number and many screenshots would change |
| 3 | Logistic Regression's best `C` (100) is the largest value tried | Wider search below | Low | **Medium** |
| 4 | The same helper functions are copied into Notebooks 2, 3, 4 and 5 | `light_clean`, `evaluate` | None on results. It keeps each notebook runnable alone | **Optional**: leave |
| 5 | Notebooks 3 and 4 still have some dense lines | For example Notebook 4 [20] | Harder to explain in a viva | **Medium**: Sama and Kritikaa should simplify what they cannot explain |
| 6 | Notebook 2 has a "What to look for" note **after** the results | Markdown cell above Section 7.2 | Reads like leftover instructions | **High**: Charvi deletes or rewrites it |
| 7 | NLTK downloads use `quiet=True` | Downloads fail with no message behind some proxies | A confusing `LookupError` later | **Optional**: mention in the README |

### 7.3 Extra checks run for this audit

These use training data only, unless stated.

**A. Wider `C` for Logistic Regression** (5-fold F1):

| C | 10 | 30 | 100 | 300 | 1000 | 3000 | 10000 |
|---|---|---|---|---|---|---|---|
| F1 | 0.940 | 0.943 | **0.946** | **0.946** | 0.945 | 0.943 | 0.942 |

The curve is flat around 100 to 300 and then falls, so **C = 100 is a safe choice**. One sentence in the report closes this gap.

**B. Is the SVM really the best?** Repeating 5-fold cross-validation 10 times gives:

| Model | Mean F1 | Spread |
|---|---|---|
| Linear SVM | **0.947** | 0.014 |
| Logistic Regression | 0.944 | 0.014 |
| Naive Bayes | 0.929 | 0.019 |

The SVM stays first, which supports your choice. Its lead over Logistic Regression is not significant (p = 0.38, using the correction for repeated cross-validation by [Nadeau and Bengio, 2003](https://doi.org/10.1023/A:1024068626366)). Your cautious wording in 10.2 is right.

**C. A very simple rule.** "Call it spam if it contains a phone number, price or URL" scores **F1 = 0.920, MCC = 0.911** on your test set, with 3 ham blocked and 15 spam missed. This is a much tougher comparison than "always ham" and shows how much the machine learning adds: 6 missed spam instead of 15.

---

## 8. Sample Assignment Comparison

**Use the sample only as a comparison.** Do not copy its wording, code or structure, and do not put it in this repository. The brief treats paraphrasing another group's work as plagiarism.

The sample uses IMDB film reviews (50,000, balanced) with Naive Bayes, an MLP, Logistic Regression and an SVM.

### 8.1 What the sample does that you do not

| Technique | Sample | You | Relevant? | Improves your work? | How | Priority |
|---|---|---|---|---|---|---|
| Confusion matrix figures in the report | Yes, for each model | Made in the notebooks, not in the report | Yes | Yes | Section 14, change 1 | **High** |
| Bigram analysis in EDA | Bar charts of bigrams and trigrams | None, although you tune bigrams | Yes | Yes, it justifies `ngram_range` | Section 14, change 4 | **Medium** |
| Widening the grid when the best value is on the edge | Yes, for the SVM's `C` | Noted but not followed up | Yes | Yes | Section 7.3 A | **Medium** |
| One table comparing all alternative tokenisers | Yes | One table per member | Yes | Slightly, helps the reader | A small summary table at the start of Section 6 | **Optional** |
| Top TF-IDF terms | Yes | Top tokens and model weights | Partly | Little | Skip | - |
| Word clouds | Yes | Bar charts | Weak | No. Bar charts are easier to read accurately | Skip | - |
| Neural network (MLP) | Yes, and tuning made it slightly worse | None | Partly | Little. The brief wants one model per member and you have three | Skip | - |
| Lemmatisation with POS tags | Yes | Porter stemming | Partly | Small. Your ablation shows this stage barely matters | Mention as an alternative | **Optional** |

### 8.2 What you do better

| Area | Sample | You |
|---|---|---|
| Statistical testing | None | Confidence intervals, McNemar, Holm |
| Leakage control | Removes duplicates | Two rounds, plus a near-duplicate check |
| Comparison with earlier work | Two short sentences | Table, plus a re-run of the original set-up |
| Error analysis | Counts only | Looks at the messages all models miss |
| Parse trees | One structure | Two trees plus a dependency parse |
| Sources | Includes Medium and GeeksforGeeks | Mostly peer-reviewed |
| Editing | "figure xx" left in, wrong captions | Clean numbering |

**Overall:** your technical work is stronger. The sample explains each model at greater length and shows more figures per model. That is the lesson to take from it.

---

## 9. Missing Requirements and Research Gaps

| Gap | Type | Priority |
|---|---|---|
| Old hand-in date (21 December) still in the report PDF | Submission | **Critical** |
| 9 draft notes in the report, 15 in the notebooks | Individual work | **Critical** |
| TP numbers (page 2, headings 6.1 to 6.3, Q5 notebooks, Appendix A), intake code, lecturer | Submission | **Critical** |
| Workload matrix not filled in or signed | Submission | **Critical** |
| V for add-one smoothing not confirmed | Correctness | **Critical** |
| Literature review too short | Research | **High** |
| Dataset not cited, no link | Citation | **High** |
| Preprocessing experiment not reported | Results | **High** |
| No confusion matrix in the report | Figures | **High** |
| Source-by-class table for the dataset | Critical analysis | **High** |
| Evidence for the Q1.2 examples not shown | Evidence | **High** |
| *book* tagging failure not reported | Honesty and analysis | **High** |
| Best value on the edge of the grid not followed up | Tuning | **Medium** |
| Simple-rule baseline | Comparison | **Medium** |
| Bigram EDA | EDA | **Medium** |
| Source for McNemar's test ([Dietterich, 1998](https://doi.org/10.1162/089976698300017197)) | Citation | **Medium** |
| Brown corpus citation | Citation | **Medium** |
| TF-IDF formula | Explanation | **Medium** |

---

## 10. Technical Red Flags and Potential Errors

Each of these is a statement in the report that a careful marker could challenge.

| # | Where | What the report says | Problem | Suggested fix | Priority |
|---|---|---|---|---|---|
| 1 | PDF cover, page 2 | Hand-in date 21 December | The deadline is 25 December | Corrected in the Word file. Replace the cover and export the PDF again | **Critical** |
| 2 | 10.3 | The gain over the benchmark "comes from pre-processing and tuning" | Your own test shows stop word removal and stemming gave no clear gain. The other steps, such as masking numbers, were never tested separately | Say that tuning helped (you have before and after scores), and that the effect of masking was not tested on its own | **High** |
| 3 | 7.1.3 | Almeida et al. (2013) "found a linear SVM best" | Your table in 10.3 shows their Logistic Regression with a **higher MCC** (0.899 against 0.893). The SVM is best on accuracy and blocks far less ham | "The SVM had the best accuracy and blocked very little ham, while Logistic Regression had a slightly higher MCC" | **High** |
| 4 | 4.2 | Statistical taggers "use context" | True in design, but in cell [18] NLTK and TextBlob tag *book* as a noun in "I want to book a room". Re-checked here: it is also wrong in "He will book the flight" | Add this example and explain that context helps but does not guarantee the right tag | **High** |
| 5 | 7.1.3 Gaps | "Most studies report accuracy" | No source is given, and the main benchmark also reports spam caught, ham blocked and MCC | Name the studies you mean (for example, the Roy et al. figure you quote is accuracy) | **High** |
| 6 | 7.1.2, 7.1.4, 7.2.4 | "Manually labelled" | Section 6.1 | Reword | **Medium** |
| 7 | 10.4 Kritikaa | Character n-grams changed nothing, because test F1 is the same | Their PR-AUC is clearly higher: **0.991 against 0.978**. They rank messages better even though the errors at the default threshold are equal | Kritikaa adds this. Point out that it is one test set | **High** |
| 8 | 7.1.3 Gaps | "the benchmark used default parameters" | **Not verified** in this audit | Find the sentence in the paper, or delete the claim | **Medium** |
| 9 | 8.3 | Naive Bayes has the best PR-AUC (0.980, in bold) | Never discussed, although it makes the most errors | One sentence: the values are nearly equal (0.978 to 0.980), so no conclusion should be drawn | **Medium** |
| 10 | 10.4 | Several further experiments are scored on the test set | Already admitted in the report, which is good | Keep the wording. Do not switch the chosen model | - |

**Checked and found to be correct:** 1/27 and 1/405000; 69 unseen of 81 possible bigrams; 31 words giving 26 to 28 stems; all duplicate counts; all p-values; 40 of 118 test spam having a near-duplicate; and all scores in the results table.

---

## 11. What We Need to Do to Achieve Distinction

This section is based on the published rubric. It is not a promise of a grade.

### 11.1 Where you stand on each rubric idea

| Rubric idea | Now | Needed |
|---|---|---|
| "Complete" | Nearly | Remove drafts, fill in placeholders, sign the matrix |
| "All answers are correct" | Nearly | Confirm V. Fix the claims in Section 10 |
| "Necessary explanation" | **Often too brief** | Explain *why*, using your own output |
| "Relevant" | Good | Do not pad. Do not add new models |

### 11.2 Explain more, using your own results

At several points the report states a result and moves on. A good pattern is: **claim, evidence, reason, consequence.**

Three questions to answer in your own words, using results you already have:

- **Why did tuning help Naive Bayes and Logistic Regression more than the SVM?** Compare how each model treats the many easy ham messages.
- **Why did stemming and stop word removal not help?** Think about message length (a median of 7 tokens after cleaning) and what short messages lose when words are removed.
- **Why do all three models miss the same 5 spam messages?** They share the same features. What information would be needed to catch them?

### 11.3 Make the individual parts truly individual (Critical)

Q5 is worth 10 marks for each person, and the brief says "your grade should reflect your own work". The current text was left as a draft for you to replace. **This audit does not provide replacement text, because that would not solve the problem.** Swapping a few words will not solve it either.

A method that works:

1. Close the draft. Run your own notebook.
2. For each output, write down what surprised you and why it happened.
3. Write the section from those notes, then check the numbers against the notebook.
4. Explain it aloud to another member without notes. Rewrite anything you could not explain.
5. Delete the DRAFT note only when all of this is done.
6. Check whether the university requires you to declare the use of AI tools, and follow that rule.

Suggested angles, using evidence that already exists:

| Member | Question to answer |
|---|---|
| Charvi | Gensim used 22% fewer tokens for almost the same CV F1. When is that trade worth making? |
| Sama | BPE splits *label* into *la + bel* when trained on the Brown corpus. What does this show about the training corpus? Why retrain on SMS? |
| Kritikaa | On Data_1 the two tokenisers gave **identical** output. Why is that a useful finding, and what kind of text separates them? |

### 11.4 Turn the literature review into an argument (High)

Follow Section 5.4. Aim for a table plus three linked paragraphs: e-mail filtering, SMS filtering, and what is still missing. End with "therefore we ...".

### 11.5 Show stronger evidence (High and Medium)

- Combined confusion matrices (**High**).
- Preprocessing table with discussion (**High**).
- Dataset source table with the point about learning the source (**High**).
- Simple-rule baseline beside "always ham" (**Medium**).
- Repeated cross-validation to support choosing the SVM (**Medium**).

### 11.6 Stay within the word count (High)

Measured from the DOCX: about **5,100 words** of body text (including headings, short code extracts and the 9 draft notes, but not captions or references), plus about **1,000 words** in tables. The limit is 5,000, so new text must replace old text.

| Shorten | Reason |
|---|---|
| 10.4 Further experiments | It goes beyond the brief. Keep the table and 2 to 3 sentences each |
| Repeated descriptions of the Q5 results in 6.x, 10.4 and 11 | The same numbers appear up to three times |
| 5.4 | Four screenshots support one point |

---

## 12. Recommended Additional Techniques

| Technique | Why | Cost | Priority |
|---|---|---|---|
| Combined confusion matrix | Expected by markers, and shows the type of error | Very low | **High** |
| Simple-rule baseline | Shows what the models really add | Very low | **Medium** |
| Repeated cross-validation | Makes the choice of model more reliable | Very low | **Medium** |
| Bigram table in the EDA | Justifies the tuning choice | Low | **Medium** |
| Wider `C` range | Closes a known gap | Very low | **Medium** |
| Lemmatisation row in the ablation | Completes the comparison with stemming | Low | **Optional** |

**Not recommended:** BERT or other deep models, SMOTE, word clouds, an extra classifier, a new dataset. None is required. Your classes are already handled with class weights, and each one would take time away from the Critical items.

---

## 13. Academic Papers, References and Useful Resources

### 13.1 References already in the report

The report lists 29 references.

| Reference | Link | Result |
|---|---|---|
| Almeida et al. (2011) | https://doi.org/10.1145/2034691.2034742 | Link works |
| Almeida et al. (2013) | https://dergipark.org.tr/en/pub/ijiss/article/167834 | Details confirmed by search. **The result values you quote were not re-checked**, as the page could not be opened |
| Androutsopoulos et al. (2000) | https://arxiv.org/abs/cs/0006013 | Details and cost-sensitive argument confirmed by search |
| Bergstra & Bengio (2012) | https://jmlr.org/papers/v13/bergstra12a.html | Opened, details match |
| Chen & Goodman (1999) | https://doi.org/10.1006/csla.1999.0128 | Link works |
| Chicco & Jurman (2020) | https://doi.org/10.1186/s12864-019-6413-7 | Link works |
| Delany et al. (2012) | https://doi.org/10.1016/j.eswa.2012.02.053 | Volume, issue and pages **now confirmed**, which settles the open question in `References_Verification.md` |
| Fan et al. (2008) | https://jmlr.org/papers/v9/fan08a.html | Opened, details match |
| Honnibal et al. (2020) | https://doi.org/10.5281/zenodo.1212303 | Link works |
| Joachims (1998) | https://doi.org/10.1007/BFb0026683 | Link works |
| Kaufman et al. (2012) | https://doi.org/10.1145/2382577.2382579 | Link works |
| Marcus et al. (1993) | https://aclanthology.org/J93-2004/ | Opened, details match |
| Metsis et al. (2006) | https://core.ac.uk/works/16760537 | Details confirmed by search |
| Paice (1990) | https://doi.org/10.1145/101306.101310 | Link works |
| Pedregosa et al. (2011) | https://jmlr.org/papers/v12/pedregosa11a.html | Opened, details match |
| Porter (1980) | https://doi.org/10.1108/eb046814 | Link works |
| Rennie et al. (2003) | https://web.stanford.edu/class/cs276/handouts/rennie.icml03.pdf | Details confirmed by search |
| Roy et al. (2020) | https://doi.org/10.1016/j.future.2019.09.001 | 99.44% and the 747 / 4,827 split confirmed by search |
| Saito & Rehmsmeier (2015) | https://doi.org/10.1371/journal.pone.0118432 | Link works |
| Sennrich et al. (2016) | https://aclanthology.org/P16-1162/ | Opened, details match |
| Webster & Kit (1992) | https://aclanthology.org/C92-4173/ | Opened, title and year match |

"Link works" means the DOI leads to a publisher record. It does not mean the paper was read. **Not re-checked in this audit:** Bird et al. (2009), Jurafsky & Martin (2025), Loria (n.d.), Manning et al. (2008), McCallum & Nigam (1998), NLTK Project (n.d.), Řehůřek & Sojka (2010) and Sahami et al. (1998). See `Supporting/References_Verification.md` for the earlier check of these.

### 13.2 References worth adding

Read each one before citing it. Only the record, and the abstract or summary where stated, was checked.

| Reference | Link | Use it for | Priority |
|---|---|---|---|
| Almeida & Gómez Hidalgo (2011), dataset | https://doi.org/10.24432/C5CC84 | Citing the data | **High** |
| Cormack, G. V., Gómez Hidalgo, J. M., & Puertas Sanz, E. (2007). Spam filtering for short messages. *CIKM 2007*, 313–320 | https://doi.org/10.1145/1321440.1321486 | Why short messages are hard; features beyond words | **High** |
| Salman, M., Ikram, M., & Kaafar, M. A. (2024). Investigating evasive techniques in SMS spam filtering: A comparative analysis of machine learning models. *IEEE Access* | https://doi.org/10.1109/ACCESS.2024.3364671 | Recent work, newer data, weakness of current models. Copy volume and pages from the IEEE page | **High** |
| Uysal, A. K., & Gunal, S. (2014). The impact of preprocessing on text classification. *Information Processing & Management, 50*(1), 104–112 | https://doi.org/10.1016/j.ipm.2013.08.006 | Discussing your ablation | **High** |
| Dietterich, T. G. (1998). Approximate statistical tests for comparing supervised classification learning algorithms. *Neural Computation, 10*(7), 1895–1923 | https://doi.org/10.1162/089976698300017197 | Supporting McNemar's test: it reports a low rate of false positives when models are run only once | **Medium** |
| Nadeau, C., & Bengio, Y. (2003). Inference for the generalization error. *Machine Learning, 52*, 239–281 | https://doi.org/10.1023/A:1024068626366 | Only if you report the p-value in Section 7.3 B | **Optional** |
| Willett, P. (2006). The Porter stemming algorithm: Then and now. *Program, 40*(3), 219–223 | https://doi.org/10.1108/00330330610681295 | Background for Q2 | **Optional** |

### 13.3 Official documentation

These appeared in search or are the standard addresses. They were not opened from here.

- scikit-learn, common pitfalls and leakage: https://scikit-learn.org/stable/common_pitfalls.html
- scikit-learn, choosing a threshold: https://scikit-learn.org/stable/modules/classification_threshold.html
- NLTK tokenisers: https://www.nltk.org/api/nltk.tokenize.html
- spaCy linguistic features: https://spacy.io/usage/linguistic-features

---

## 14. Exact Code Changes Required

No correction to existing code is needed for your results to be right. The snippets below **add** evidence. Changes 1 to 5 were run inside copies of your notebooks. Change 6 was not run. Put 1 to 3 in new cells at the **end** of `PartB_5_Model_Comparison.ipynb`, so the cell numbers in your captions do not change.

### Change 1: confusion matrices for all three models (High)

Uses `scores` from cell [1]. Then add the figure to report Section 8.3.

```python
from sklearn.metrics import ConfusionMatrixDisplay

# One confusion matrix per tuned model, side by side
fig, axes = plt.subplots(1, 3, figsize=(12, 3.6))
for ax, (name, s) in zip(axes, scores.items()):
    ConfusionMatrixDisplay.from_predictions(s["target"], s["pred"], display_labels=["ham", "spam"],
                                            cmap="Blues", colorbar=False, ax=ax)
    ax.set_title(name, fontsize=10)
plt.tight_layout()
plt.savefig("figures/b5_confusion_all.png", dpi=150)
plt.show()
```

### Change 2: a simple rule as a baseline (Medium)

```python
# Call a message spam if it contains a phone number, a price or a URL
rule_pred = test["clean"].str.contains("phonetoken|moneytoken|urltoken").astype(int)
print(f"Simple rule: F1 = {f1_score(y_test, rule_pred):.3f}, MCC = {matthews_corrcoef(y_test, rule_pred):.3f}")
```

Expected output: `Simple rule: F1 = 0.920, MCC = 0.911`

### Change 3: repeated cross-validation (Medium)

```python
from sklearn.model_selection import RepeatedStratifiedKFold

# Repeat the 5-fold cross-validation 10 times with different splits (training set only)
repeated_cv = RepeatedStratifiedKFold(n_splits=5, n_repeats=10, random_state=RANDOM_STATE)
for name, model in tuned_models.items():
    f1 = cross_val_score(clone(model), train["clean"], train["target"], cv=repeated_cv, scoring="f1", n_jobs=-1)
    print(f"{name:<28} mean F1 = {f1.mean():.4f} (+/- {f1.std():.4f})")
```

Expected means: 0.9288 (NB), 0.9435 (LR), 0.9471 (SVM).

### Change 4: most common word pairs (Medium)

Add at the end of `PartB_1_EDA_and_Preparation.ipynb`. It uses `df_model`, the data after both rounds of duplicate removal.

```python
# Count pairs of neighbouring words in each class
bigrams = {"ham": Counter(), "spam": Counter()}
for label, text in zip(df_model["label"], df_model["clean"]):
    words = text.split()
    bigrams[label].update(zip(words, words[1:]))

for label in ["ham", "spam"]:
    print(label, [(" ".join(pair), n) for pair, n in bigrams[label].most_common(10)])
```

Spam is led by pairs such as *call phonetoken* (176) and *moneytoken cash* (34). Ham has *let know* (42) and *take care* (32). This supports trying bigrams in the tuning.

### Change 5: wider `C` for Logistic Regression (Medium, Sama)

Add at the end of Notebook 3. Do not edit cell [5], because it is in Screenshot 51.

```python
# The best C was the largest value in the grid, so check larger values too
wider = GridSearchCV(tuned_lr, {"clf__C": [10, 30, 100, 300, 1000, 3000, 10000]}, scoring="f1", cv=cv, n_jobs=-1)
wider.fit(X_train, y_train)
for c, score in zip([10, 30, 100, 300, 1000, 3000, 10000], wider.cv_results_["mean_test_score"]):
    print(f"C = {c:<6} CV F1 = {score:.4f}")
```

Expected output: the table in Section 7.3 A.

### Change 6: only if the lecturer uses a different V (Critical if it applies)

In `TXSA_PartA_Group.ipynb` cell [23], change how `V` is set, then re-run the notebook. For example, to count `<s>` as well:

```python
vocabulary = set(unigram_counts)      # counts <s> as well
V = len(vocabulary)                   # 10
```

For the "+1 for an unknown word" version, use `V = len(vocabulary) + 1`, which gives 11. Cell [26] prints V and V + 1 with fixed labels, so its labels must be changed too. Then update report Sections 5.1, 5.3 and 5.4 and the screenshots listed in Section 5.3 above.

---

## 15. Prioritised Action Plan

The deadline is **25 December 2026**. The plan aims to submit on the 24th, which leaves a day for problems.

### Today (22 December)

| # | Action | Who | Priority |
|---|---|---|---|
| 1 | Ask the lecturer about the method for V and what counts in the word limit (one email) | Charvi | **Critical** |
| 2 | Start rewriting your own Q5 and model sections | Everyone | **Critical** |
| 3 | Collect TP numbers, intake code, lecturer name and contribution percentages | Everyone | **Critical** |

### 23 December

| # | Action | Who | Priority |
|---|---|---|---|
| 4 | Finish the individual rewrites in the report **and** notebooks | Everyone | **Critical** |
| 5 | Expand the literature review, add the comparison table and dataset citation | Group | **High** |
| 6 | Add the preprocessing table and correct the claim in 10.3 | Group | **High** |
| 7 | Fix the other claims in Section 10 | Owner of each section | **High** |
| 8 | Run changes 1 to 5 and add the figure and results | Group; Sama for change 5 | **High** / **Medium** |

### 24 December

| # | Action | Who | Priority |
|---|---|---|---|
| 9 | Cut the report back to the word limit | Group | **High** |
| 10 | Run every notebook from top to bottom one last time | One member | **Critical** |
| 11 | Update the table of contents, export the PDF, read all of it | Everyone | **Critical** |
| 12 | Sign the workload matrix and fill in the cover | Everyone | **Critical** |
| 13 | Submit on Moodle and open the uploaded files to check them | One member, another watching | **Critical** |

If time runs short, drop all Medium and Optional items first.

---

## 16. Final Submission Checklist

**Submission details**
- [x] Deadline confirmed: 25 December 2026
- [x] Hand-in date corrected in the Word report
- [ ] New cover (25 December) used and PDF exported again
- [ ] Names and TP numbers on the cover, page 2, headings 6.1 to 6.3, Q5 notebooks and Appendix A
- [ ] Intake code and lecturer name filled in
- [ ] Workload matrix filled in with real percentages and signed by all three members
- [ ] Appendix A no longer says "To be completed" or mentions `Forms/Workload_Matrix.docx`

**Individual work**
- [ ] Charvi has rewritten 6.1, 8.1.1 and their part of 9.2 and 10.4, and Notebook 2
- [ ] Sama has rewritten 6.2, 8.1.2 and their part of 9.2 and 10.4, and Notebook 3
- [ ] Kritikaa has rewritten 6.3, 8.1.3 and their part of 9.2 and 10.4, and Notebook 4
- [ ] Searching for "DRAFT" finds nothing in the report or any notebook
- [ ] Each member can explain every line of their own notebook
- [ ] AI-use declaration made, if the university requires one

**Correctness**
- [ ] V matches the method taught in class
- [ ] All claims in Section 10 fixed
- [ ] Every number in the report matches the final notebook output

**Research and evidence**
- [ ] Literature review has a comparison table and at least one study from 2024 or later
- [ ] Dataset cited with its DOI
- [ ] Dataset source table included
- [ ] Preprocessing results reported and discussed
- [ ] Confusion matrices in Section 8.3
- [ ] Every new reference has been read, is cited in the text, and is in APA 7th style

**Files for Moodle**
- [ ] Report PDF, with the cover first
- [ ] 9 `.ipynb` files, run from top to bottom, with output saved
- [ ] `SMSSpamCollection.tsv`
- [ ] Table of contents and figure numbers updated
- [ ] Word count checked
- [ ] Uploaded files opened and checked after submission
