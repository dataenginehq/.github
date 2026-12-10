# DataEngine

DataEngine builds reliable data quality, automation testing, and workflow safety tools for developers, businesses, and AI agents.

## Products on Apify

| Product | What it does | Try it |
| --- | --- | --- |
| [Dataset Quality Gate](https://apify.com/dataengine/dataset-quality-gate) | Deduplicates, normalizes and validates scraped data (Apify datasets, CSV, JSON, JSONL); returns clean rows, rejected rows with reasons and a 0–100 score with a PASS/FAIL gate. Up to 10,000 rows per run. | [Lead list example](https://apify.com/dataengine/dataset-quality-gate/examples/deduplicate-and-validate-a-lead-list) · [E-commerce example](https://apify.com/dataengine/dataset-quality-gate/examples/validate-an-e-commerce-product-dataset) |
| [AI Crash Simulator](https://apify.com/dataengine/ai-crash-simulator) | Static analysis and fault simulation for exported n8n workflows: retry loops, duplicate writes, timeouts, missing error branches and cost against a budget. Nothing in the workflow is executed. | [Retry loops example](https://apify.com/dataengine/ai-crash-simulator/examples/find-retry-loops-and-duplicate-writes-in-n8n) · [API failure example](https://apify.com/dataengine/ai-crash-simulator/examples/test-an-n8n-workflow-for-api-failures) |

## Guides

- [Testing an n8n workflow for HTTP 503, timeouts, retries and repeated webhooks](https://dataenginehq.github.io/resources/testing-n8n-workflows-for-failure.html): duplicate writes from retries, webhook deduplication, error paths, and a small mock API to reproduce the failures locally.

More: https://dataenginehq.github.io/resources/

## Examples

Ready-to-run inputs: [dataengine-examples](https://github.com/dataenginehq/dataengine-examples)

All DataEngine Actors: https://apify.com/dataengine

Website: https://dataenginehq.github.io/
