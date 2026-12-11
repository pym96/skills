---
name: academic-paper-readme
description: Academic paper READMEs. Use when drafting or revising a research code release README, or reviewing whether a reader can reproduce its claims or run its demo.
---

# Academic paper README

**Deliverable.** For a draft or revision, produce the README and preserve working commands, citations and credits within the requested scope. For a review, leave the file intact and report each material finding with its location, evidence, reader impact and smallest correction.

1. **Identify the first result.** Read the paper metadata, existing README, release assets and relevant entry point. Choose one thing a reader can obtain from this release and what they need to start. If essential weights or data are unavailable, state the missing prerequisite and lead with an available example, figure or result.
2. **Build the first screen.** Give the public title, author order and venue, observing any anonymity requirements. Group the available paper, project, demo and data links. Show the method pipeline from input through the key stages to output, and identify the stage that carries the paper's contribution. Use the paper's pipeline figure when available, with alt text describing the flow. Otherwise, write the pipeline in one line using the paper's own stage names.
3. **Choose what follows the pipeline.** Lead with the reader's primary goal. Link the secondary route if both apply.
   - **Compare a benchmark.** Put a result beside its baseline, metric, split and aggregation. Identify the released code, data and weights that support it. Label cached evaluations with the stages they skip. MSR-3D distinguishes single-scene prediction from CPU matching on cached features. [MSR-3D README](https://github.com/SparklingPumpkin/MSR-3D/blob/2d3a0a088eff8bc4bb99e4f21a3d274db1ea3afa/README.md)
   - **Try an artifact.** Lead with one available viewer, sample download or command and what the reader will see. Group longer recipes by task. Attach limitations where they change a choice, as MeshSplatting does with the colors stored in exported PLY files. [MeshSplatting README](https://github.com/meshsplatting/mesh-splatting/blob/2a810a6c353215685307da3d4cc6ebd73b1c387b/README.md)
4. **Trace the quickstart.** Follow one sample from a fresh checkout to the first result. Check prerequisites, separate downloads, working directories, flags and paths against the release. Each step must have its inputs when it runs. The last must name an observable output. Distinguish commands checked against source from commands actually run, and tested environments from requirements.
5. **Check the remaining claims.** Match figures and links to their targets, reported numbers to their evaluation protocol, and tool availability to the release. Link detailed formats and third-party terms where they apply. Correct or qualify unsupported claims in a draft and flag them in a review.
6. **Format the citation.** When the paper's citation is public, use the exact heading `## Citation`, a blank line, and a fenced `bibtex` block readers can copy. Use the paper's authoritative entry type, citation key, author order and publication fields. For proceedings, put `title`, `author`, `booktitle` and `year` in the order shown below. Keep additional source fields. Align the equals signs, indent wrapped values, and preserve braces that protect acronyms. For a journal article, use its published `@article` entry and `journal` field.

````markdown
## Citation

```bibtex
@inproceedings{fu2026msr3d,
  title     = {{MSR-3D}: Multi-Mode Semantic Representation for
               Open-Vocabulary 3D Scene Understanding},
  author    = {Jianan Fu and Ting Wu and Rui Yang and Jiacheng Sun and
               Xinghong Zhou and Chenghai Mao and Pan Jiaxiang and Xiaomao Li},
  booktitle = {Advances in Neural Information Processing Systems},
  year      = {2026}
}
```
````
