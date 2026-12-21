# Daily research feed: file format

The Body and Brain holograms read one file: `latest.json` at the top of this repository.
The research agent writes a draft, Albert Grandy III approves it, and only the approved file is published as `latest.json`.

## Rules the page enforces

1. On the live site a day only shows when `"status": "published"`.
2. A file with `"sample": true` only shows on a local preview (localhost), never on grandyenterprises.com.
3. A finding with no `source.doi` and no `https` `source.url` is skipped. No source, no light.
4. A node id that does not exist on a page is ignored, so a typo can never break a hologram.

## Top level

| Field | Meaning |
|---|---|
| `schema` | Always `grandy.research.feed/1` |
| `date` | The research day, `YYYY-MM-DD` |
| `status` | `draft`, `approved` or `published` |
| `sample` | `true` only for preview data |
| `generatedAt`, `approvedAt`, `approvedBy` | When the agent wrote it, when it was approved, by whom |
| `headline` | Short title for the day |
| `summary` | Two or three plain sentences about the whole day |
| `findings` | The list below (aim for 3 to 5) |
| `disclaimer` | `For learning together. Not medical advice.` |

## Each finding

| Field | Meaning |
|---|---|
| `id` | `YYYY-MM-DD-NN`, unique |
| `title` | Short plain title, no jargon |
| `plain` | What the study found, in plain words, with its limits (mice, small group, review). Describes findings only; never tells a reader what to take or do |
| `why` | One line on why it matters to the framework |
| `evidence` | `human_trial`, `human_observational`, `animal`, `cell`, `review` or `preprint` |
| `source` | `name` (authors · journal), `year`, `doi` and/or `url`, optional `pmid` |
| `pillars` | Any of `biological`, `physical`, `mental`, `environmental`, `financial` |
| `where.body` | Body node ids it touches |
| `where.brain` | Brain node ids it touches |

## Node ids the agent may use

**Body:** pillars above, plus systems `sleep stress heart breath metabolism gut muscle`, cell inputs `fasting movement rest food`, cell nodes `ampk mtor foxo3 autophagy resilience`, and `moai`, `generations`.

**Brain:** themes `awe purpose sleep movement community`, regions `prefrontal dmn basalganglia amygdala hippocampus insula hypothalamus brainstem cerebellum motor visual`.

## Writing rules for the agent

No dashes or hyphens in the text, except scientific names such as DAF-16. Plain language. Every claim tied to its source. No medical advice.

© 2026 Grandy Enterprises LLC. All rights reserved.
