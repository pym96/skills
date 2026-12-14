---
name: optimize-by-analogy
description: Uses analogy to find optimizations for a computational bottleneck. Use when a user is stuck optimizing a system or asks what technique a familiar problem could lend it.
---

# Optimize by Analogy

1. **Locate the bottleneck.** Use a trace, the code, or the user's observations to identify the workload and costly operation. State the target metric and the constraint a change must preserve. If the cause is uncertain, label it as a hypothesis and identify the measurement that would settle it.

2. **Distill the principle.** State a prediction that still makes sense after removing the project's vocabulary. Use the form “When ___ holds, changing ___ should improve ___ because ___.”

3. **Demonstrate the principle twice.** Choose familiar problems that exploit the relationship in different ways. For each, walk one small input through the decision and show what work or error it saves. If the two demos suggest the same intervention, replace one.

4. **Bring each mechanism back.** Beside each demo, name the corresponding operation in the user's system, the information available when it runs, and the change the analogy suggests. Identify the assumption most likely to break. Discard a candidate if a required input arrives too late or its cost violates the constraint. If both fail, use the failed assumption to refine the principle. If feasibility hinges on a missing measurement, make that measurement the first experiment.

5. **Pick the first experiment.** Choose the cheapest comparison that could disprove a surviving idea. Specify the baseline, the one change, what stays fixed, and which outcome on the target metric would justify pursuing or dropping it. Include the cost of the borrowed mechanism in the comparison.

For BVI query allocation, or to see a complete transfer from two demos to one experiment, read [the BVI worked example](bvi-query-allocation.md).
