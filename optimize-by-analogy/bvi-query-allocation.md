# Allocating BVI appearance queries

**Starting question.** BVI renders a base image from interpolated vertex colors and can add a learned appearance correction at selected samples. Suppose the goal is better image quality for a fixed number of neural queries. Which samples should get them?

**Principle.** An extra query is valuable where it reduces final image error. Choosing queries in advance requires a cheap signal that predicts that reduction.

| Familiar case and small demo | Idea to bring back to BVI | Where the analogy could fail |
| --- | --- | --- |
| A search engine retrieves 100 documents cheaply and can afford to rerank ten. Its first-pass scores decide which ten get the expensive model. | Treat visible samples as candidates. On training views, measure how much adding a correction reduces image error. Test whether cheap features available from the base render can rank samples by that gain. | A strong edge can already be correct. Ranking by edge strength alone could spend queries on samples with little to gain. |
| An adaptive integrator can split one of two intervals. It splits the one where coarse and refined estimates disagree more, then spends its next evaluations there. | Use a few probe queries per surface region to estimate variation in the correction. Spend the remaining queries refining regions where a coarse estimate appears unreliable. Count probes against the same budget. | Sparse probes can miss a narrow highlight. Variation is informative only if it predicts the benefit of denser queries. |

**First experiment.** Test the ranking idea offline before building a scheduler. On held-out views, use a frozen score computed from the base render to select samples. Compare against uniform selection with the same actual query count, model, and cameras. Apply the selected corrections and measure image error. If the ranking gives no consistent gain across views, revisit the signal. If it does, time the full frame with selection enabled to see whether the gain survives its overhead.
