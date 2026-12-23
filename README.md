# SMS Spam Classification

Classifies entirely fictional messages and holds out whole phrase families during testing.

## How it works

1. Create legitimate and spam examples from templates.
2. Split on template family so variants of one template do not straddle training and testing.
3. Fit a TF-IDF logistic regression and inspect a classification report and confusion matrix.

## Run locally

**Stack:** Python, Jupyter Notebook, pandas, scikit-learn.

1. Download or clone this repository and open its folder in a terminal.
2. Install dependencies, then open the notebook:

   ```bash
   python -m pip install notebook pandas scikit-learn
   jupyter notebook sms-spam-classifier-reimplementation.ipynb
   ```

3. Run the cells from top to bottom. No separate dataset is required.

## Repository layout

- [`sms-spam-classifier-reimplementation.ipynb`](sms-spam-classifier-reimplementation.ipynb): Project notebook.

## Scope

No phone numbers, private messages, or mobile export files are used. Template results are not a measure of real-world spam filtering.

This notebook is a fresh educational reimplementation of the project idea. It does not include copied tutorial code, credentials, or saved results.
