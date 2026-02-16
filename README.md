# 📘 NLP Assignment -- AIG230

## Text Preprocessing, Representation & Word Embeddings

------------------------------------------------------------------------

## 🔹 Overview

This project explores the complete NLP pipeline using an NLTK corpus.\
The workflow is divided into three major parts:

-   **Part A:** Text Preprocessing\
-   **Part B:** Text Representation (Bag-of-Words & TF-IDF)\
-   **Part C:** Word Embeddings (Word2Vec)

The goal is to transform raw text into structured numerical
representations and analyze semantic relationships.

------------------------------------------------------------------------

# 🅰 Part A -- Text Preprocessing

## Objective

Prepare a clean token stream and justify preprocessing choices.

## Steps Performed

1.  Loaded raw corpus text using NLTK.
2.  Reported:
    -   Total number of characters
    -   Total number of sentences
    -   Total tokens before preprocessing
3.  Applied preprocessing:
    -   Lowercasing
    -   Tokenization
    -   Removal of punctuation
    -   Stopword removal (for representation tasks)
    -   Lemmatization
4.  Reported after preprocessing:
    -   Total number of tokens
    -   Vocabulary size
    -   Top 20 most frequent tokens

## Why Preprocessing?

-   Reduces noise
-   Improves consistency
-   Lowers dimensionality
-   Enhances statistical modeling

Preprocessing ensures cleaner and more meaningful representations in
later stages.

------------------------------------------------------------------------

# 🅱 Part B -- Text Representation

## Objective

Compare Bag-of-Words and TF-IDF representations and interpret results.

------------------------------------------------------------------------

## B1 -- Document Creation

-   Split the corpus into sentence-level documents.
-   Justification: Sentence-level splitting provides manageable document
    sizes while preserving contextual meaning.

------------------------------------------------------------------------

## B2 -- Vectorization (Using scikit-learn)

Created:

-   **Bag-of-Words matrix (CountVectorizer)**
-   **TF-IDF matrix (TfidfVectorizer)**

Reported: - Matrix shapes (num_docs × vocab_size) - Top 15 TF-IDF terms
for selected documents

### Comparison

  Bag-of-Words               TF-IDF
  -------------------------- ---------------------------------
  Uses raw frequency         Weights distinctive words
  Treats all words equally   Downweights common words
  Simpler representation     More informative representation

TF-IDF provides more meaningful document comparison than raw counts.

------------------------------------------------------------------------

## B3 -- Cosine Similarity

-   Computed cosine similarity using TF-IDF.
-   Identified the most similar document pair.
-   Provided interpretation of similarity patterns.

TF-IDF similarity captures thematic closeness between documents.

------------------------------------------------------------------------

# 🅲 Part C -- Word Embeddings

## Objective

Train Word2Vec embeddings and explore semantic similarity.

------------------------------------------------------------------------

## C1 -- Training Data Preparation

-   Split corpus into sentences.
-   Applied preprocessing:
    -   Lowercasing
    -   Tokenization
    -   Removal of punctuation
    -   Lemmatization
-   Retained stopwords (recommended for embeddings).
-   Removed very short sentences.

------------------------------------------------------------------------

## C2 -- Word2Vec Training

Hyperparameters:

-   `vector_size = 100`
-   `window = 5`
-   `min_count = 3`
-   `sg = 0` (CBOW)
-   `epochs = 20`

Reported: - Vocabulary size - Chosen hyperparameters

CBOW was selected for stability on smaller datasets.

------------------------------------------------------------------------

## C3 -- Semantic Similarity

-   Selected 5 frequent words.
-   Displayed top 10 most similar words using cosine similarity.
-   Interpreted whether the neighbors made contextual sense.

Observation: On smaller corpora, similarity reflects co-occurrence
rather than deep semantic understanding.

------------------------------------------------------------------------

## C4 -- Analogies

Ran analogy queries such as:

    king - man + woman ≈ ?

Some analogies failed due to: - Missing vocabulary - Limited corpus
size - Insufficient semantic diversity

Word2Vec performs better with large-scale corpora.

------------------------------------------------------------------------

# 🔧 Tools Used

-   Python
-   NLTK
-   scikit-learn
-   Gensim
-   Pandas
-   NumPy
-   Jupyter Notebook

------------------------------------------------------------------------

# 📌 Conclusion

This project demonstrates the progression of NLP techniques:

Raw Text → Clean Tokens → Bag-of-Words → TF-IDF → Word Embeddings

It highlights:

-   The importance of preprocessing
-   The advantages of weighted representations
-   The impact of corpus size on embedding quality
-   The transformation of text into meaningful numerical representations

------------------------------------------------------------------------
