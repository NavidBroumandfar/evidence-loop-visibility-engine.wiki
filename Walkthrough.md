# Follow a single suggestion

Open the [example input](https://github.com/NavidBroumandfar/evidence-loop-visibility-engine/blob/main/examples/normal.json) and look for the site named `site-alpha`.

| Field | What to notice |
| --- | --- |
| `alpha-crawl-1` | The observation includes a collection date and information about freshness and completeness. |
| `alpha-technical-1` | A proposed indexability review points back to the observation by its identifier. |
| `priority` | This ranks the opportunity. The number cannot establish the effect of performing the work. |

## Run it locally

After the [source setup](https://github.com/NavidBroumandfar/evidence-loop-visibility-engine#run-from-source), run these commands from the repository root with Python 3.10 or newer.

```bash
.venv/bin/evidence-loop validate --input examples/normal.json
.venv/bin/evidence-loop run --input examples/normal.json --output work/normal
```

Inspect the result for `site-alpha` in the output directory. Which evidence does the selected action cite? Which decision still belongs to the reviewer?

To check reproducibility, run the second command again with the same input bytes and a fresh output directory. Compare the recorded decision and digest. Using a different observation date would change the input.

[Overview](https://github.com/NavidBroumandfar/evidence-loop-visibility-engine/wiki) · [How outcomes are recorded](https://github.com/NavidBroumandfar/evidence-loop-visibility-engine/wiki/Architecture)
