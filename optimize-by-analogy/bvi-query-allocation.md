# Allocating BVI appearance queries

BVI renders a base image from interpolated vertex colors and can add a learned correction at selected visible samples. Suppose each view must use exactly K neural queries. Which samples should receive them to minimize mean absolute image error? At selection time the base render is available. The reference image is available during training and evaluation.

## Derive the principle by exchanging two choices

Hold K − 1 choices fixed. Suppose the remaining query can reduce total absolute error by 2 units at A or 5 at B. Switching from A to B saves 3 units at the same query count. These numbers illustrate the decision.

The general principle is **marginal gain under a fixed budget**. For equal-cost operations with independent, additive gains, selecting the K largest gains is optimal. Any selection that omits a larger gain for a smaller one admits an improving swap.

The independence assumption matters. Suppose a pixel is 4 units too dark and two queries each add 3 units. Either query alone reduces absolute error from 4 to 1. Adding the second raises it to 2. Evaluate the resulting image as a whole.

The open question is how to estimate marginal gain before spending the budget. Two familiar problems get that information in different ways.

## Search reranking uses a prediction made in advance

A search engine can score two of three documents with an expensive model. A cheap first pass estimates their chances of relevance at 0.8, 0.6, and 0.1. Sending the first two gives 1.4 expected relevant candidates, compared with 0.9 for the first and third. This assumes each relevant candidate is equally valuable.

**Transfer to BVI.** On training views, measure the error reduction from applying individual corrections to the base image. Group samples by local base-image gradient and estimate the mean gain in each group. Freeze this lookup table. At inference, rank visible samples by predicted gain and query the top K. Computing gradients and selecting samples cost time. A sharp edge already rendered correctly can earn a high score and gain nothing.

## Adaptive integration buys information with probes

An integrator has enough evaluations left to refine one of two equal-width intervals. Earlier probes show that coarse and fine estimates differ by 0.01 on the left and 0.2 on the right. It refines the right interval under the assumption that larger disagreement predicts more reducible error.

**Transfer to BVI.** Spend part of K on spaced probes within visible surface regions. Compare the corrections at neighboring probes, then allocate more of the remaining queries to regions with larger disagreement. Count the probes, region statistics, and second dispatch in the cost. A narrow highlight between probes can go undetected, and a constant but large correction can have zero disagreement.

## First experiment

Test the lookup table first because it can be evaluated on saved base renders without a second query pass. Compare it with uniform selection using a fixed seed. Hold the checkpoint, held-out cameras, resolution, and actual per-view query count fixed.

For each view, subtract the uniform render's mean absolute error from the ranked render's. Average within each scene, then average the scene means equally. A negative result justifies timing the full implementation, including gradient computation and selection. A zero or positive result rejects this score for the tested workload. Measure warmed-up end-to-end frame time separately before claiming a speedup.
