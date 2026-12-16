---
name: optimize-by-analogy
description: Derives optimizations from computer science first principles and analogous problems. Use when a user is stuck on a computational bottleneck, wants to borrow a technique, or needs new alternatives during systems-design-reasoning.
---

# Optimize by Analogy

## 1. Model the bottleneck

Use the workload, code, or measurements to identify the costly operation. State the objective, the resource or correctness constraint, the decision you can change, and what is knowable at that point. If the bottleneck is suspected, name the observation that would confirm it.

## 2. Derive a computer science principle

Remove the project vocabulary. Compare two feasible decisions under the same constraint. Use a cost equation, a bound, an invariant, or a small counterexample to show when one wins. For example, if a cache lookup costs L and a hit avoids C units of work, the expected saving per request is the hit rate times C minus L, before maintenance costs.

State what follows from the model, which assumption could reverse the conclusion, and which quantity the real system must estimate or measure. If the argument already assumes the proposed optimization works, return to the two decisions.

## 3. Find two familiar problems with the same structure

Use the unresolved question from step 2 to select the cases. For each, map the scarce resource, decision, and information available at decision time. Walk a small input through the familiar solution and show why the principle predicts its effect. Replace a case if the mapping fails or both cases teach the same intervention.

## 4. Transfer each mechanism back

Beside each case, identify where the original system could make the corresponding decision, what it would read, what work would change, and what overhead it adds. Give one concrete case where the analogy breaks. Reject transfers that violate the constraint or require unavailable information. If both fail, revisit the principle using the failed assumption. If feasibility remains unclear, end with the measurement that would resolve it.

If `systems-design-reasoning` requested alternatives, return the candidates and failure cases to that review now. Otherwise, if a candidate changes shared resources, component boundaries, or queueing, use steps 2–4 of that skill when available. Carry forward the baseline and candidates. Use the cost most likely to reverse the choice to guide the experiment below.

## 5. Choose the first experiment

Pick the cheapest test of the assumption most likely to overturn a candidate. If the bottleneck itself is uncertain, test that first. Specify the baseline, one change, controls, metric, and decision rule. Account for the borrowed mechanism's cost and distinguish predicted outcomes from measurements.

For BVI query allocation or an example of deriving a principle by exchanging two choices, read [the BVI worked example](bvi-query-allocation.md).
