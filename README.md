# SMS Spam Detection and Text Pre-processing in Python

Group assignment for **CT107-3-3-TXSA Text Analytics and Sentiment Analysis** (Asia Pacific University).
Group: Charvi, Sama, Kritikaa.

The project has two parts:

- **Part A: text pre-processing.** Tokenisation, stop word and punctuation filtering, stemming, part-of-speech tagging, parse trees and bigram language models, using `re`, NLTK, spaCy and TextBlob on three small text files. Each member also implements and evaluates an alternative tokeniser (Q5).
- **Part B: supervised text classification.** Detecting spam in the [SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) (5,574 messages, 13.4% spam) with three tuned linear classifiers, one per member.

The full write-up is in [`1_TO_SUBMIT/TXSA_Group_Report.pdf`](1_TO_SUBMIT/TXSA_Group_Report.pdf).

## Results at a glance

Held-out test set: 1,012 messages, 118 spam. Spam is the positive class.

| Model (owner) | CV F1 | Test F1 | MCC | Ham blocked | Spam missed |
|---|---|---|---|---|---|
| Multinomial Naive Bayes (Charvi) | 0.930 | 0.944 | 0.937 | 4 | 9 |
| Logistic Regression (Sama) | 0.946 | 0.966 | 0.961 | 2 | 6 |
| **Linear SVM (Kritikaa), selected** | **0.950** | 0.966 | 0.961 | 2 | 6 |

The SVM was selected on cross-validation F1, chosen before the test set was used. On the test set it ties with Logistic Regression, and McNemar's test finds no significant difference between any pair of models. Under the original benchmark protocol (Almeida et al., 2013), all three models have a higher MCC than the models in that paper.

## Method

1. **Cleaning** (Notebook 1). Remove exact duplicates (403), decode the corpus's masking tags, replace URLs, phone numbers, prices and other numbers with placeholder tokens, expand negations (`don't` to `do not`) and keep `no`/`not`/`nor`, tokenise with NLTK, remove stop words, apply the Porter stemmer. Then remove messages whose *cleaned* text duplicates an earlier one (112 more), so near-copies cannot fall into both training and test sets.
2. **Split.** A single stratified 80/20 split (`random_state=42`). The test set is used once, for the final evaluation.
3. **Features.** TF-IDF inside a scikit-learn `Pipeline`, so the vocabulary and IDF weights are learnt from the training folds only.
4. **Models and tuning** (Notebooks 2 to 4). A default baseline for each model, then 5-fold stratified CV tuning with F1 as the score: `GridSearchCV` for Naive Bayes and Logistic Regression, `RandomizedSearchCV` (log-uniform C) for the SVM.
5. **Evaluation** (Notebook 5). Accuracy, precision, recall, F1, MCC, false positive rate and PR-AUC, plus bootstrap confidence intervals, McNemar's test, learning curves, a re-run under the benchmark's protocol, and an error analysis of the messages every model misses.

## Repository layout

```
1_TO_SUBMIT/                               report PDF, dataset and notebooks
  TXSA_Group_Report.pdf
  Dataset/                                 dataset and its link (local only)
  Code/
    PartA/
      TXSA_PartA_Group.ipynb                 Q1-Q4 (group)
      TXSA_Q5_Charvi_Gensim.ipynb            Q5: Gensim simple_preprocess
      TXSA_Q5_Sama_BPE_Subword.ipynb         Q5: Byte-Pair Encoding
      TXSA_Q5_Kritikaa_TweetTokenizer.ipynb  Q5: NLTK TweetTokenizer
      data/                                  Data_1.txt, Data_2.txt, Data_3.txt
      figures/                               parse trees
    PartB/
      PartB_1_EDA_and_Preparation.ipynb      Q1: EDA, cleaning, split (group)
      PartB_2_Model1_NaiveBayes_Charvi.ipynb
      PartB_3_Model2_LogisticRegression_Sama.ipynb
      PartB_4_Model3_LinearSVM_Kritikaa.ipynb
      PartB_5_Model_Comparison.ipynb         Q2.3, Q4: comparison (group)
      data/SMSSpamCollection.tsv
      figures/                               plots used in the report
      outputs/                               split, saved models, result files
2_OTHER_FILES/                             not submitted
  Report/                                  editable report (DOCX), screenshots
  Supporting/                              reference checks
  Forms/                                   cover, marking scheme, workload matrix (local only)
  ASSIGNMENT_AUDIT.md                      audit against the brief, and what is left to do
requirements.txt
```

## How to run

1. Install Python 3.12 (the notebooks were run with 3.12.10), then:
   ```
   pip install -r requirements.txt
   python -m spacy download en_core_web_sm
   ```
2. Open Jupyter or VS Code in `1_TO_SUBMIT/Code/PartA` or `1_TO_SUBMIT/Code/PartB` and run each notebook from top to bottom. NLTK data downloads on first run.
3. In Part B, run Notebook 1 first: it writes `outputs/train.csv` and `outputs/test.csv`. Then run 2, 3 and 4 in any order, then 5, which loads the saved models.
4. Keep the folder structure: Kritikaa's Q5 notebook reads `../PartB/data/SMSSpamCollection.tsv`.

Every notebook is saved with its outputs, and the results are reproducible with `random_state=42`.

## Data

SMS Spam Collection v.1, Almeida, T. A., Gómez Hidalgo, J. M., & Yamakami, A. (2011), from the UCI Machine Learning Repository, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Part A uses the three text files supplied with the assignment brief.

## Before submitting to Moodle (group checklist)

Upload the report PDF, the `.ipynb` files and the Part B dataset (`Dataset/SMSSpamCollection.tsv`), all in `1_TO_SUBMIT`. The `data`, `figures` and `outputs` folders are only there so the notebooks run.

- [ ] **Each member rewrites their own sections in their own words.** Report sections 6.1 to 6.3, 8.1.1 to 8.1.3 and the member paragraphs of 10.4, and the matching notebook cells, are marked "DRAFT for ...". Rewrite them, make sure you can explain every line of your notebook, then delete the DRAFT note.
- [ ] Work through the Critical items in [`ASSIGNMENT_AUDIT.md`](2_OTHER_FILES/ASSIGNMENT_AUDIT.md).
- [ ] Fill in TP numbers, intake code and lecturer name on page 2 of the report, in headings 6.1 to 6.3, at the top of each Q5 notebook and in Appendix A.
- [ ] Fill in the group assignment cover with your names and TP numbers.
- [ ] Complete and sign the workload matrix (Appendix A and the form).
- [ ] Open the DOCX in Word, click **Yes** to update fields (table of contents), then export the PDF again to `1_TO_SUBMIT`. Put the filled-in cover as page 1.
- [ ] Word count: the body text is about 5,100 words including headings and draft notes, plus about 1,000 words in tables (references, captions and table of contents excluded). The brief says 5,000, so check with your lecturer whether tables count.
