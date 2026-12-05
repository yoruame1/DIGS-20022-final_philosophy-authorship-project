# Who Wrote This?

This project tests author attribution across 50 English-language philosophical works. It includes 40 training books and ten held-out books, two from each author.

## Files

- **Who Wrote This.ipynb** is the analysis. Saved outputs show the verified run.
- **manifest.csv** records author, title, source edition, translator where listed, split, and text length. The final field records the half-open paragraph-block range used for each source. These ranges are counted after removing the Project Gutenberg header and splitting on blank lines.
- **raw_corpus/** contains the 52 original Project Gutenberg source files used to regenerate the 50 works.
- **corpus/** contains the 50 cleaned, UTF-8 texts. A row represents a standalone work, including separately published short dialogues and essays. Multi-volume sources for two works were joined. Some editions are translations or contain collected essays. The scope is the work's main text, with editorial matter removed where identified.
- **Screencast notes.md** gives an eight-minute outline and a short live demonstration.

## Running the notebook

Extract the whole archive before opening the notebook. In your Python environment, install the dependencies with `python -m pip install -r requirements.txt`, then launch Jupyter and run all cells. If you use a hosted notebook, start it in the directory containing the extracted raw_corpus folder and manifest. The zero-shot cell downloads a pinned model checkpoint once and caches it locally. Saved outputs are available without that download.

## Corpus notes

The English texts come from Project Gutenberg. The manifest links to each edition. The author split is fixed at two test books per author, with uneven training counts (7–9). Book-length counts are the units for evaluation. Some essays and quotations share passages across works. A 15-word exact overlap check informed the split so the books with substantial detected reuse were kept together in training. Quotations and similarities can still occur across splits.
