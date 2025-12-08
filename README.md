
# TypoDetect

TypoDetect is a project for the **UT Introduction to Data Science (LTAT.02.002)** course, Fall 2025. Author: Waseh Basit, Project ID: G3.


## Description
TypoDetect develops a machine‑learning model that predicts whether a given **English token** is spelled correctly, focusing **exclusively on typographical errors** (not grammar, semantics, morphology, or syntax). The approach uses a labelled dataset of correct and incorrect words with standard preprocessing (normalisation, tokenisation).

We extract features primarily from **character‑level n‑grams** (TF‑IDF) and optionally **subword/word embeddings** to capture common misspelling patterns. Multiple classifiers are evaluated—starting from simple baselines and progressing to stronger linear models—selecting the best performer based on validation metrics.

The goal is a **lightweight, dictionary‑assisted spelling validator** that **generalises to unseen words** without relying solely on static lexicons. 

## Expected Deliverables
- **Trained & validated model** with standard metrics: accuracy, precision, recall, and F1‑score.
- **Comparative benchmarking** against existing spelling tools (e.g., dictionary‑based correctors).
- **Interactive user interface**:
  - check whether a word is **correctly spelled** using the ML detector, and
  - return up to *k* **suggestions** ranked by **Nearest Neighbors (cosine)** over TF‑IDF vectors of the correct‑word lexicon.

## Scope & Non‑Goals
- Scope: single‑token **typographical** error detection and suggestion.
- Out of scope: grammar checking, semantic validity,

## Interactive UI — Word Check & Suggestions (Cosine NN)

A lightweight user interface is provided to:
1) **Check** whether a single English token is **correctly spelled** (TypoDetect ML detector).
2) If **misspelled**, **suggest** up to *k* candidate corrections using **Nearest Neighbors (cosine)** over TF‑IDF vectors of the correct‑word lexicon.

## Data used

- **Correct words:** NLTK English word list (`nltk.corpus.words`) + “correct” tokens observed across typo corpora.  
  *NLTK corpus access & docs:* [NLTK corpus HOWTO](https://www.nltk.org/howto/corpus.html))

- **Typos (naturally occurring):** **Birkbeck Spelling Error Corpora** (Roger Mitton) – multiple files of real misspellings gathered from varied sources.  
  *Source pages:* [Birkbeck misspelling corpora (overview & downloads)](https://titan.dcs.bbk.ac.uk/~roger/corpora.html))

- **Typos (synthetic):** **Torin Riley – Spell Correction** dataset (Hugging Face): pairs of misspelled words and their correct forms.  
  *Dataset card:* [torinriley/spell-correction](https://huggingface.co/datasets/torinriley/spell-correction))

- **Held‑out validation/benchmark:** **Mistake‑to‑Meaning** (ProCreations, Hugging Face) – synthetic misspellings and corrections, used to test generalisation (≈56% of tokens in our validation were unseen in training).  
  *Dataset card:* [ProCreations/Mistake‑To‑Meaning](https://huggingface.co/datasets/ProCreations/Mistake-To-Meaning)

- **NOW — News on the Web** (English‑Corpora.org).  
  We sampled two files from the NOW corpus (web news, 2010–present) and computed each speller’s acceptance rate—the percentage of tokens classified as “correctly spelled.”
  Corpus page: [english‑corpora.org/now](https://www.english-corpora.org/now/)· Overview & sizes across corpora (NOW listed as a multi‑billion‑word news corpus): [english‑corpora.org](https://www.english-corpora.org/) 

**Repository guide & replication**

This repository contains a single Jupyter notebook with the full code for data preparation, model training, and benchmarking. All input files used in the analysis are already included in the repo, and the finished **lexicons** are provided as plain `.txt` files where **each word is on a new line** (`vocab.txt` and `typo_lexicon.txt`). To **replicate** the results, keep the **folder structure and file paths exactly as uploaded** (do not move or rename files); then open the notebook and run all cells from top to bottom. The code will read the bundled files directly from their paths and produce the same figures and metrics.`Project.ipynb` contains the final implementation. `Project_test.ipynb`documents alternative approaches and the full development process, including how the vocabulary and lexicon were sourced.

**Download the files as ZIP**

[Download all files needed as a zip](https://github.com/WasehB/TypoDetect_v1/zipball/master/)
