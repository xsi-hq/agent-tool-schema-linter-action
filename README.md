# Agent Tool Schema Linter (Apify)

Product page: https://xsi-hq.github.io/paid-apify-catalog/agent-tool-schema-linter/

GitHub Action that runs the public Apify Actor [xsi/agent-tool-schema-linter](https://apify.com/xsi/agent-tool-schema-linter) and writes the dataset rows to results.json.

The Actor is paid per event on Apify and is billed to the Apify account whose token you provide. No Base USDC wallet is needed.

## Usage

~~~yaml
name: Run Agent Tool Schema Linter
on:
  workflow_dispatch:

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - id: result
        uses: xsi-hq/agent-tool-schema-linter-action@v1
        with:
          apify-token: ${{ secrets.APIFY_TOKEN }}
          urls: |
            https://example.com/tools.json
          max-charge-usd: '0.50'
      - uses: actions/upload-artifact@v4
        with:
          name: tool-schema
          path: tool-schema
~~~

Store your Apify API token as a repository secret named APIFY_TOKEN (Settings, Secrets and variables, Actions). You can create a free Apify account and copy the token from Apify Console, Settings, API & Integrations.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| apify-token | yes |  | Apify API token of the account that runs and pays for the Actor (pay per event on Apify). |
| tools | no |  | Optional JSON array of tool definitions to lint. |
| urls | no |  | Optional public JSON URLs serving tool definitions, one per line. |
| output-dir | no | tool-schema | Directory where results.json is written. |
| max-charge-usd | no | 1 | Maximum amount in USD the Actor run may charge to the Apify account, at least 0.01. Sent as maxTotalChargeUsd. |
| timeout-seconds | no | 600 | Maximum time to wait for the Actor run, from 30 to 3600 seconds. |

## Outputs

| Output | Description |
|---|---|
| row-count | Number of dataset rows written to results.json. |
| error-count | Number of dataset rows that carry an error. |
| results-json | Path of results.json. |
| output-dir | Directory containing the result files. |

## Price

Pricing is set by the Actor on Apify and can change: see the [pricing page](https://apify.com/xsi/agent-tool-schema-linter/pricing). On the FREE plan, read from the public Apify API on 2026-12-25, one tool schema report costs $0.02. max-charge-usd caps what one run can charge.

## Links

- Actor on the Apify Store: https://apify.com/xsi/agent-tool-schema-linter
- Apify MCP tool for AI agents: https://mcp.apify.com?tools=xsi/agent-tool-schema-linter
- XSI-Ai: https://xsi-ai.com

## n8n workflow

Importable n8n workflow: [n8n/agent-tool-schema-linter-n8n.json](n8n/agent-tool-schema-linter-n8n.json). It calls the public paid Apify Actor [xsi/agent-tool-schema-linter](https://apify.com/xsi/agent-tool-schema-linter) at `https://api.apify.com/v2/acts/xsi~agent-tool-schema-linter/run-sync-get-dataset-items` with a `maxTotalChargeUsd` cap. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required. This file is not an n8n library listing.

## Make blueprint

Importable Make blueprint: [make/agent-tool-schema-linter-make.json](make/agent-tool-schema-linter-make.json). In the Make Scenario Builder, open the three dots menu, choose Import blueprint, and select this file. It uses the Make HTTP module to call the public paid Apify Actor [xsi/agent-tool-schema-linter](https://apify.com/xsi/agent-tool-schema-linter) at `https://api.apify.com/v2/acts/xsi~agent-tool-schema-linter/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## Activepieces flow

Importable Activepieces flow: [activepieces/agent-tool-schema-linter-activepieces.json](activepieces/agent-tool-schema-linter-activepieces.json). In Activepieces, open Automations, choose Import Flow, and select this file. It uses the Activepieces HTTP piece to POST to the public paid Apify Actor [xsi/agent-tool-schema-linter](https://apify.com/xsi/agent-tool-schema-linter) at `https://api.apify.com/v2/acts/xsi~agent-tool-schema-linter/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## License

MIT
