# Evidence Loop Visibility Engine

**If a website has ten possible improvements, which one should a person review first?**

Evidence Loop reads dated observations and proposed changes. It chooses at most one eligible proposal per site, records why it was chosen and stops for review. A run can also end without a proposal.

The [normal example](https://github.com/NavidBroumandfar/evidence-loop-visibility-engine/blob/main/examples/normal.json) pairs a synthetic crawl observation with a request to review whether pages can be indexed. You can trace the recommendation to its source without connecting a real website.

- [Follow an observation to a proposal](https://github.com/NavidBroumandfar/evidence-loop-visibility-engine/wiki/Walkthrough)
- [Understand the three possible outcomes](https://github.com/NavidBroumandfar/evidence-loop-visibility-engine/wiki/Architecture)
- [Inspect the source code](https://github.com/NavidBroumandfar/evidence-loop-visibility-engine)

The offline engine never edits a site. Publishing a change and measuring its effect are separate decisions.
