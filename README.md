# SMS Spam Detection and Text Pre-processing in Python

Group assignment for **CT107-3-3-TXSA Text Analytics and Sentiment Analysis** (Asia Pacific University).
Charvi, Samaa and Kritikaa · [Group 40 report](Assignment/Group%2040.docx)

- **[Part A](Assignment/Code/PartA)** uses `re`, NLTK, spaCy and TextBlob to explore tokenisation, filtering, stemming, tagging, parsing and bigram models. Each member also evaluates an alternative tokeniser.
- **[Part B](Assignment/Code/PartB)** detects spam in the [SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) (5,574 messages, 13.4% spam) with three tuned linear classifiers, one per member.

## Results at a glance

The held-out test set contains 1,012 messages, including 118 spam messages. Spam is the positive class.

| Model (owner) | CV F1 | Test F1 | MCC | Ham blocked | Spam missed |
|---|---|---|---|---|---|
| Multinomial Naive Bayes (Charvi) | 0.9303 | 0.9437 | 0.9368 | 4 | 9 |
| Logistic Regression (Samaa) | 0.9462 | 0.9655 | 0.9612 | 2 | 6 |
| **Linear SVM (Kritikaa), selected** | **0.9499** | 0.9655 | 0.9612 | 2 | 6 |

## Reproduce the notebooks

Clone the repository and keep both parts under [Assignment/Code](Assignment/Code). From the repository root, use Python 3.12.10 and create a fresh environment. On macOS or Linux, run the following commands.

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m spacy download en_core_web_sm
python -m nltk.downloader punkt punkt_tab stopwords averaged_perceptron_tagger averaged_perceptron_tagger_eng brown
python -m jupyter lab
```

On Windows, use `py -3.12 -m venv .venv` and activate the environment with `.venv\Scripts\Activate.ps1` in PowerShell. The remaining Python commands are the same. The saved outputs use spaCy’s English model version 3.8.0. Internet access is needed to install packages and language resources. Choose the kernel for the environment above. Run each notebook from its own folder with a fresh kernel and execute its cells in order.

### Part A

1. `Assignment/Code/PartA/TXSA_PartA_Group.ipynb` covers Q1–Q4 with `Data_1.txt`, `Data_2.txt` and `Data_3.txt` from the supplied dataset.
2. The three `TXSA_Q5_*.ipynb` notebooks cover Gensim (Charvi), BPE (Samaa) and TweetTokenizer (Kritikaa). They can run independently. The TweetTokenizer comparison also reads the Part B dataset, so the relative folder structure matters.

The manual bigram products are 1/27 and 1/405000. The latter counts nine possible successors, including the end marker.

### Part B

Open [Assignment/Code/PartB](Assignment/Code/PartB) and run the notebooks in this order.

1. Run `PartB_1_EDA_and_Preparation.ipynb` to create the shared training and test files and the ordered full corpus.
2. Run `PartB_2_Model1_NaiveBayes_Charvi.ipynb`, `PartB_3_Model2_LogisticRegression_Samaa.ipynb` and `PartB_4_Model3_LinearSVM_Kritikaa.ipynb`. Each builds one model and its exploratory variants.
3. Run `PartB_5_Model_Comparison.ipynb` last. It loads the locally generated models and data. Regenerate the three model files locally with steps 1 and 2 before rerunning the comparison.

The notebooks create `figures` and `outputs` as needed. Under `Assignment/Code/PartB/outputs`, the CSV and JSON summaries make the reported results easy to inspect. Reruns replace generated results. Search times vary by machine and the last digits of floating-point scores may vary.

## Interpretation

We removed 403 exact duplicates and 112 messages that repeated a non-empty cleaned text. A stratified split with `random_state=42` left 4,047 training and 1,012 test messages. Each pipeline fits TF-IDF on its training folds. Naive Bayes and logistic regression use grid search, and the linear SVM uses randomised search.

The tuned linear SVM leads the three primary pipelines on five-fold validation F1 (0.9499). It ties logistic regression at test F1 of 0.9655. Both block two genuine messages and miss six spam messages. The paired McNemar tests found no significant differences after Holm correction. The exploratory comparisons use the same test messages. They require independent confirmation.

Notebook 5, Section 7 performs a separate historical comparison. It retains the original order and duplicates, and repeats tuning on the first 1,674 rows only. On the remaining 3,900, logistic regression leads on MCC (0.9419), while the SVM has the fewest false alarms (nine). The [historical comparison table](Assignment/Code/PartB/outputs/fair_comparison_almeida_protocol.csv) reports this split. Existing preprocessing choices and 206 test messages repeated in training limit the comparison.

### Additional checks

- `price_pattern_check.csv` compares the raw currency or price flag with the token produced by cleaning.
- `excluded_cases.csv` reports the number and classification outcomes of test messages removed in the similarity check. The primary scores still use all 1,012 messages.
- `svm_cost_sensitivity.csv` compares baseline and tuned SVM errors when one missed spam costs one unit. A false alarm costing two units produces a tie. These are illustrative costs.

## Data and attribution

The three Part A inputs come from the module’s Part A dataset. The unmodified Part B file is `Assignment/Code/PartB/data/SMSSpamCollection.tsv`. Almeida, T., & Gómez Hidalgo, J. M. (2011). [SMS Spam Collection](https://doi.org/10.24432/C5CC84). UCI Machine Learning Repository. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The notebooks document changes made when generating derived data.

See the [group report](Assignment/Group%2040.docx) for the full bibliography, including [Almeida et al. (2013)](https://dergipark.org.tr/tr/download/article-file/147938) and [Roy et al. (2020)](https://doi.org/10.1016/j.future.2019.09.001).
