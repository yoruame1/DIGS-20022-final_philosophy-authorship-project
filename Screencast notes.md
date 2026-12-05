# Eight-minute screencast outline

Use the executed notebook on screen. The suggested timing leaves room for a short live code demonstration.

| Time | What to explain and show |
|---|---|
| 0:00–0:55 | Introduce the question. Show the author counts and fixed 40/10 split. Explain why the evaluation unit is a whole book. |
| 0:55–1:35 | Show the manifest and Section 1 cleaning code. Explain the manually reviewed body ranges, point to the raw and cleaned word counts, and explain how author names are masked. |
| 1:35–2:45 | **Run the document similarity cell live.** Explain that vocabulary and IDF came from training. Read one row from the ten-book result and identify the nearest work. |
| 2:45–3:55 | Show the NMF top words and heatmap. Describe one topic in your own words and compare a test book with its neighbor. |
| 3:55–4:50 | Show K-means and the SVD scatterplot. Explain which labels the model saw and what adjusted Rand index compares. |
| 4:50–5:55 | Compare the lexical and common-word logistic regression results. Explain the feature choice and what the comparison can tell you about style and subject. |
| 5:55–6:45 | Explain the zero-shot hypothesis, how passages were selected, and what happened on the ten books. Use the saved result because the model download can take extra time. |
| 6:45–8:00 | Return to the overall results. Explain an error, identify the method most useful for your question, and discuss translator, text type, or test-set size. Describe one concrete follow-up. |

For the live demonstration, have Section 1 already run. Then select the Section 2 code cell and press **Shift+Enter**. Record your screen and voice, test the microphone, and keep the finished recording between seven and ten minutes.

## Examples from the executed notebook

Lexical TF–IDF nearest-neighbor and logistic regression each attributed **10/10** books correctly. The common-word model scored **9/10**, and zero-shot MobileBERT scored **2/10**. The lexical result on this split was stronger by one book. The common-word features still captured substantial signal. It does not isolate which cues drove the predictions. The nearest-neighbor method was the easiest successful method to explain because every prediction has a named comparison work.

**What the descriptive methods add.** 9/10 test books share their nearest neighbor’s dominant NMF topic. The neighbor of *Memories and Studies* is *The Varieties of Religious Experience: A Study in Human Nature* (T1 and T2, respectively). K-means had a training adjusted Rand index of **0.811**, indicating that the discovered clusters aligned fairly closely with the author labels. The zero-shot model misattributed *Phaedrus* by Plato to Friedrich Nietzsche. The common-word model assigned *The Antichrist* to Dewey.
