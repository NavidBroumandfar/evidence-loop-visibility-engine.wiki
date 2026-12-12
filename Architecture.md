# From observations to decisions

An observation describes something that was measured. An opportunity names something someone might do about it. Keeping these separate allows the engine to receive a traffic count without inventing a reason to edit a page.

<picture>
  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/NavidBroumandfar/evidence-loop-visibility-engine/192b71c47eb07bb93efddca2aaf466d2cac70708/docs/visuals/workflow-mobile.svg">
  <img width="100%" src="https://raw.githubusercontent.com/NavidBroumandfar/evidence-loop-visibility-engine/192b71c47eb07bb93efddca2aaf466d2cac70708/docs/visuals/workflow.svg" alt="The engine records a proposed change, a decision to do nothing or a blocked proposal. It never edits the site.">
</picture>

## Reading the result

| Outcome | What the reviewer should do |
| --- | --- |
| `approval-required` | Inspect the proposal and its cited evidence. Decide whether to proceed separately. |
| `clean-no-op` | Leave the site alone. No eligible change was selected. |
| `blocked` | Review the recorded reason before trying again. |

## Where the input comes from

The [connector example](https://github.com/NavidBroumandfar/evidence-loop-visibility-engine/blob/main/examples/connector-envelope.json) records a site, measurement window, collection time and a synthetic count. Normalisation takes an explicit UTC cutoff and produces a common document for the engine. Normalisation alone creates no opportunity.

The [optional Vercel connector](https://github.com/NavidBroumandfar/evidence-loop-vercel-web-analytics-connector) is a separate project. The core runs offline, making it possible to review the same evidence twice without fetching a changing traffic report.

[Overview](https://github.com/NavidBroumandfar/evidence-loop-visibility-engine/wiki) · [Worked example](https://github.com/NavidBroumandfar/evidence-loop-visibility-engine/wiki/Walkthrough)
