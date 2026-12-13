# DataEngine

DataEngine builds reliable data quality, automation testing, and workflow safety tools for developers, businesses, and AI agents.

## Products on Apify

| Product | What it does | Try it |
| --- | --- | --- |
| [Dataset Quality Gate](https://apify.com/dataengine/dataset-quality-gate) | Deduplicates, normalizes and validates scraped data (Apify datasets, CSV, JSON, JSONL); returns clean rows, rejected rows with reasons and a 0–100 score with a PASS/FAIL gate. Up to 10,000 rows per run. | [Lead list example](https://apify.com/dataengine/dataset-quality-gate/examples/deduplicate-and-validate-a-lead-list) · [E-commerce example](https://apify.com/dataengine/dataset-quality-gate/examples/validate-an-e-commerce-product-dataset) |
| [AI Crash Simulator](https://apify.com/dataengine/ai-crash-simulator) | Static analysis and fault simulation for exported n8n workflows: retry loops, duplicate writes, timeouts, missing error branches and cost against a budget. Nothing in the workflow is executed. | [Retry loops example](https://apify.com/dataengine/ai-crash-simulator/examples/find-retry-loops-and-duplicate-writes-in-n8n) · [API failure example](https://apify.com/dataengine/ai-crash-simulator/examples/test-an-n8n-workflow-for-api-failures) |
| [Government Tender Intelligence](https://apify.com/dataengine/government-tender-intelligence) | Search EU TED procurement notices and track new tenders and amendments. | [Tender examples and n8n](https://github.com/dataenginehq/dataengine-examples/tree/main/monitor-and-extract/government-tender-intelligence) |
| [RAG Knowledge Base Auto Sync](https://apify.com/dataengine/rag-knowledge-base-sync) | Export incremental Markdown upserts, confirmed deletes and versions for retrieval pipelines. | [RAG sync examples and n8n](https://github.com/dataenginehq/dataengine-examples/tree/main/monitor-and-extract/rag-knowledge-base-sync) |
| [RAG Release Verification](https://apify.com/dataengine/rag-release-verification) | Check ranked retrieval exports for regressions and stale document versions. | [Sample report](https://github.com/dataenginehq/dataengine-examples/tree/main/audits/rag-release-verification) |
| [Supplier Margin Impact](https://apify.com/dataengine/supplier-margin-impact) | Compare supplier quotes and rank SKUs by projected gross-profit loss. | [Sample report](https://github.com/dataenginehq/dataengine-examples/tree/main/audits/supplier-margin-impact) |
| [Demand vs Sell-through Monitor](https://apify.com/dataengine/demand-sell-through-monitor) | Compare search-interest trends with unit sales to spot demand gaps. | [Sample report](https://github.com/dataenginehq/dataengine-examples/tree/main/audits/demand-sell-through-monitor) |
| [B2B Hiring Intent Finder](https://apify.com/dataengine/b2b-hiring-intent-finder) | Track open and closed roles and technology signals from authorized Greenhouse, Lever and Ashby boards. | [Examples and n8n](https://github.com/dataenginehq/dataengine-examples/tree/main/monitor-and-extract/b2b-hiring-intent-finder) |
| [Competitor Price & Profit Monitor](https://apify.com/dataengine/competitor-price-profit-monitor) | Compare verified equivalents, track changes and protect margins. Supports Shopify, imported offers and WooCommerce verified on a controlled store. | [Examples and n8n](https://github.com/dataenginehq/dataengine-examples/tree/main/monitor-and-extract/competitor-price-profit-monitor) |
| [App Review & Release Intelligence](https://apify.com/dataengine/app-review-release-intelligence) | Import JSON or CSV reviews to compare apps, releases and recurring complaints. Live Apple and Google API access remains unverified. | [Examples and n8n](https://github.com/dataenginehq/dataengine-examples/tree/main/monitor-and-extract/app-review-release-intelligence) |

[PDF Supplier Price List Extractor](https://apify.com/dataengine/pdf-supplier-price-extractor) extracts reviewable SKU and pack costs. [Synthetic demo and n8n](https://github.com/dataenginehq/dataengine-examples/tree/main/monitor-and-extract/pdf-supplier-price-extractor).

## Guides

- [Testing an n8n workflow for HTTP 503, timeouts, retries and repeated webhooks](https://dataenginehq.github.io/resources/testing-n8n-workflows-for-failure.html): duplicate writes from retries, webhook deduplication, error paths, and a small mock API to reproduce the failures locally.

More: https://dataenginehq.github.io/resources/

## Examples

Ready-to-run inputs: [dataengine-examples](https://github.com/dataenginehq/dataengine-examples)

All DataEngine Actors: https://apify.com/dataengine

Website: https://dataenginehq.github.io/
