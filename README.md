# Who Wrote This?

This project tests author attribution across 50 English-language philosophical works. It uses 40 books for training and ten for evaluation, with two held-out books per author. The notebook compares TF–IDF document similarity with logistic regression for prediction, and uses NMF and K-means to examine topic and author patterns.

## Files

- **Who Wrote This.ipynb** is the analysis. Saved outputs show the verified run.
- **manifest.csv** records author, title, source edition, translator where listed, split, and text length. The final field records the half-open paragraph-block range used for each source. These ranges are counted after removing the Project Gutenberg header and splitting on blank lines.
- **raw_corpus/** contains the 52 original Project Gutenberg source files used to regenerate the 50 works.
- **corpus/** contains the 50 cleaned, UTF-8 texts. A row represents a standalone work, including separately published short dialogues and essays. Multi-volume sources for two works were joined. Some editions are translations or contain collected essays. The scope is the work's main text, with editorial matter removed where identified.

## Running the notebook

Clone the repository or extract its ZIP before opening the notebook. In your Python environment, install the dependencies with `python -m pip install -r requirements.txt`, then launch Jupyter and run all cells. If you use a hosted notebook, start it in the directory containing the extracted raw_corpus folder and manifest.

## Corpus notes

The English texts come from Project Gutenberg. The manifest links to each edition. The author split is fixed at two test books per author, with uneven training counts (7–9). Book-length counts are the units for evaluation. Some essays and quotations share passages across works. A 15-word exact overlap check informed the split so the books with substantial detected reuse were kept together in training. Quotations and similarities can still occur across splits.
