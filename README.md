# Assignment 4: Clustering, Web Search, and PageRank

This repository contains the solution for **CSL7110 Assignment 4**.  
The assignment covers three parts:

1. Clustering using **Farthest-First Traversal** and **k-means++**
2. **Web Search** using an inverted index and TF-IDF
3. **PageRank on Spark**

## Repository Contents

- `Assignment4_Solution.ipynb`  
  Final Jupyter notebook with all code, outputs, tables, and plots.

- `build_assignment4_notebook.py`  
  Script used to generate the notebook structure.

- `Q1- UCI Spam clustering/`  
  Dataset for Part 1 clustering.

- `Q2- webSearch/`  
  Dataset and query files for Part 2 web search.

- `Q3- PageRank/`  
  Graph files used for Part 3 PageRank.

## Part 1: Clustering

Implemented the following functions:

- `readVectorsSeq(filename)`
- `kcenter(P, k)`
- `kmeansPP(P, k)`
- `kmeansObj(P, C)`

### Notes

- The `spambase.data` file contains 58 columns.
- The last column is the spam/non-spam class label.
- Clustering is performed only on the first 57 feature columns.
- `kcenter` and `kmeansPP` are implemented in `O(|P| × k)` time.

### Experiments Performed

- Runtime of `kcenter(P, k)`
- Objective value of `kmeansPP(P, k)`
- Coreset-based experiment using `kcenter(P, k1)` followed by `kmeansPP(X, k)`

## Part 2: Web Search

Implemented the required classes:

- `MySet`
- `Position`
- `WordEntry`
- `PageIndex`
- `PageEntry`
- `MyHashTable`
- `InvertedPageIndex`
- `SearchEngine`

### Features

- Case-insensitive indexing
- Stop-word removal
- Punctuation handling
- Singular/plural normalization for:
  - `stack/stacks`
  - `structure/structures`
  - `application/applications`

### Validation

The outputs generated for `actions.txt` were matched against the provided `answers.txt`.

## Part 3: PageRank on Spark

Implemented PageRank on Spark for 40 iterations with:

- `beta = 0.8`

### Graph Files

- `small.txt`
- `whole.txt`

### Output Reported

- Top 5 nodes with highest PageRank
- Bottom 5 nodes with lowest PageRank

### Note

The downloaded `small.txt` graph contains 100 nodes in the local dataset, and the top PageRank score is close to the expected value `0.036`.

## Requirements

Recommended environment:

- Python 3.x
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- PySpark
- Java 17

## How to Run

1. Clone this repository.
2. Open the folder in Jupyter Notebook or VS Code.
3. Open `Assignment4_Solution.ipynb`.
4. Run all cells.

## Submission Note

This notebook was prepared as the final submission notebook with outputs already embedded.

## Author

- **Name:** Nitin Awasthi
- **Roll Number:M25DE1013**
- **Course:** CSL7110
- **Assignment:** Assignment 4
