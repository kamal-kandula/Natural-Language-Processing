# Natural Language Processing — Learning Examples

This repository contains small, standalone Python examples used to explore common NLP preprocessing and text-representation techniques. It is a learning notebook in script form, not a packaged NLP application.

## Topics covered

- Tokenization
- Stop-word removal
- Stemming
- Lemmatization
- Bag-of-words features
- TF-IDF features
- Word2Vec

The scripts use a short sample passage and demonstrate how text is transformed before it is passed to a vectorizer or embedding model.

## Environment

The examples use Python with NLTK and scikit-learn. Install the libraries used by the individual scripts:

```bash
python -m pip install nltk scikit-learn gensim
```

Some NLTK examples require corpus data. Download the resources needed by the relevant script before running it:

```python
import nltk
nltk.download("punkt")
nltk.download("stopwords")
nltk.download("wordnet")
nltk.download("omw-1.4")
```

Run a script from the repository root, for example:

```bash
python Tokenization.py
python Stemming.py
python Lemmatization.py
python BagofWords.py
python TF-IDF.py
python word2vec.py
```

## Scope

These are introductory demonstrations rather than reusable production components. The scripts use a fixed sample passage, and they do not currently provide a shared preprocessing API, command-line configuration, test suite, or benchmark.

For a portfolio review, this repository is best treated as supporting learning material rather than a flagship project.
