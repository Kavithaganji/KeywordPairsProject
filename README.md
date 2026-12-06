# Keyword Co-occurrence Network Analysis

## Project Overview

This project analyzes keyword co-occurrence across research
articles to identify prominent research topics and understand
the relationships between them. A weighted network is constructed
to examine keyword connectivity, frequency, and importance.

## Objectives

- Extract and preprocess keywords from research articles.
- Generate keyword pairs using NLTK FreqDist.
- Construct a symmetric co-occurrence matrix.
- Create an undirected weighted network using NetworkX.
- Calculate node degree and node strength.
- Identify the top 10 keywords by degree and strength.
- Identify the top 10 most frequently co-occurring keyword pairs.
- Visualize the relationship between degree and strength.

## Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- NetworkX
- Matplotlib
- Jupyter Notebook
- Visual Studio Code

## Project Structure

```text
KeywordPairsProject/
├── Data/
│   └── keywords_data.csv
├── Notebooks/
│   └── Keyword_pairs.ipynb
└── README.md
```

## Installation and Execution

1. Clone or download the GitHub repository.
2. Install the required Python libraries:

   ```bash
   pip install pandas numpy nltk networkx matplotlib jupyter
   ```

3. Open `Notebooks/Keyword_pairs.ipynb`.
4. Run all notebook cells to reproduce the analysis.

## Key Findings

- The network contains 248 unique keywords and 2,141 edges.
- Organizational behavior has the highest degree (166)
  and strength (265).
- Organizational behavior and organizational effectiveness
  form the strongest keyword pair, appearing together
  in 11 articles.
- The scatter plot shows a positive relationship between
  node degree and strength.

## Conclusion

Keyword co-occurrence analysis helps identify important research
themes and their relationships. The results highlight
organizational behavior as the most prominent topic within
the research articles.