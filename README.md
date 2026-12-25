# B2B Leads Finder

## Why teams choose Preternix B2B Leads Finder

**From $0.49/1K companies, all-in, $0 start, no login.** One price per company, contacts included. Call it by its Actor ID:

```python
run = client.actor("deepmine/b2b-leads-finder").call(run_input=run_input)
```

<!-- price-sync: actor=deepmine/b2b-leads-finder -->
| Price per 1,000 companies | Free | Starter | Scale | Business | Start fee |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Preternix B2B Leads Finder** | **$0.79** | **$0.69** | **$0.59** | **$0.49** | **$0** |

| | Preternix B2B Leads Finder |
| --- | --- |
| You are charged for | Each unique company saved, once |
| Free of charge | Runs with no results |
| What you send | `companyDomains`, or `keywords` and `location` |
| What you get | Website, business emails, phone, social links, and a contact name and title, each when published |

USD, Apify Store list prices checked December 24, 2026. You need an Apify account and token to run it.

**Ready to import:** the [n8n workflow](n8n/workflow.json) and [MCP config](mcp/config.json) in this repo. More n8n, Make and MCP files are in [our templates](https://github.com/Preternix/apify-n8n-templates) and on [preternix.com](https://preternix.com/templates/).

Look up company records by domain for lead research and CRM enrichment. These examples call the hosted [Apify Actor](https://apify.com/deepmine/b2b-leads-finder) and return its default dataset as JSON.

> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

## Copy-paste quickstart

Each snippet runs [B2B Leads Finder](https://apify.com/deepmine/b2b-leads-finder) by its permanent Actor ID, `QHzx6PN2mWFle8VI0`, which stays the same even if the Actor is renamed. `maxTotalChargeUsd` stops the run at $0.05, well above what this small test costs at the price above.

Copy your `APIFY_TOKEN` from the [Apify integrations settings](https://console.apify.com/settings/integrations) first.

**Python** (`pip install "apify-client>=2.5"`)

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("QHzx6PN2mWFle8VI0").call(  # B2B Leads Finder
    run_input={
        "companyDomains": ["buffer.com", "ghost.org"],
        "requireEmail": False,
        "maxItems": 2,
    },
    max_total_charge_usd=Decimal("0.05"),
)
if not isinstance(run, dict):  # apify-client 3 returns an object
    run = {"defaultDatasetId": run.default_dataset_id}
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

**Node.js or TypeScript** (`npm install apify-client`, save as `quickstart.mjs` or `quickstart.mts`)

```typescript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('QHzx6PN2mWFle8VI0').call( // B2B Leads Finder
  {
    companyDomains: ['buffer.com', 'ghost.org'],
    requireEmail: false,
    maxItems: 2,
  },
  { maxTotalChargeUsd: 0.05 },
);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**cURL** (waits for the run, then prints the dataset as JSON)

```bash
curl -sS -X POST "https://api.apify.com/v2/acts/QHzx6PN2mWFle8VI0/run-sync-get-dataset-items?maxTotalChargeUsd=0.05" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"companyDomains":["buffer.com","ghost.org"],"requireEmail":false,"maxItems":2}'
```

**n8n** (copy the block, click the canvas, press Ctrl+V)

```json
{
  "nodes": [
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.apify.com/v2/acts/QHzx6PN2mWFle8VI0/run-sync-get-dataset-items?maxTotalChargeUsd=0.05",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBearerAuth",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "{\"companyDomains\":[\"buffer.com\",\"ghost.org\"],\"requireEmail\":false,\"maxItems\":2}",
        "options": {
          "timeout": 310000
        }
      },
      "id": "1544c464-0171-55fc-bef1-de4b784d543e",
      "name": "B2B Leads Finder",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        0,
        0
      ]
    }
  ],
  "connections": {}
}
```

Open the node and create a **Bearer Auth** credential with your Apify token. Every result row becomes one n8n item.

**Make** (add the **HTTP** app, module **Make a request**)

| Setting | Value |
| --- | --- |
| URL | `https://api.apify.com/v2/acts/QHzx6PN2mWFle8VI0/run-sync-get-dataset-items?maxTotalChargeUsd=0.05` |
| Method | `POST` |
| Header | Name `Authorization`, value `Bearer YOUR_APIFY_TOKEN` |
| Body type | `Raw`, content type `JSON (application/json)` |
| Request content | `{"companyDomains":["buffer.com","ghost.org"],"requireEmail":false,"maxItems":2}` |
| Parse response | `Yes` |
| Timeout | `300` |

Add an **Iterator** on `Data` to get one bundle per row. The n8n node and the Make module wait up to 5 minutes. For longer runs, start the run with `/runs` and read its dataset when it has finished.

**Claude, Cursor and other MCP clients** (sign in to Apify when asked)

```json
{
  "mcpServers": {
    "apify-b2b-leads-finder": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=call-actor,deepmine/b2b-leads-finder"
    }
  }
}
```

`call-actor` is the tool that accepts a spend cap, so ask your assistant to cap the run at $0.05.

Ready inputs in [examples/presets](examples/presets), each checked against the Actor's input schema on December 24, 2026:

- [`quickstart.json`](examples/presets/quickstart.json): the input above, 2 companies by domain.
- [`agency-leads-london.json`](examples/presets/agency-leads-london.json): 25 London marketing agencies with a public email.
- [`saas-marketing-leaders.json`](examples/presets/saas-marketing-leaders.json): 25 US software companies with a named marketing lead.

The same ID is on the Actor's **API** tab in Apify Console. The name `deepmine/b2b-leads-finder` works too (`deepmine~b2b-leads-finder` in REST URLs).

## Quick start

Set `APIFY_TOKEN` in your shell from your [Apify integrations settings](https://console.apify.com/settings/integrations). Run one command from the repository root. Each starts a separate, billable run.

| Client | Command |
| --- | --- |
| [Python 3.10+](examples/python/run.py) | `python3 examples/python/run.py` |
| [Node.js 20+](examples/node/run.mjs) | `node examples/node/run.mjs` |
| [curl 7.55+ and Bash](examples/curl/run.sh) | `bash examples/curl/run.sh` |

Append `--dry-run` to preview the input without a token or network request. To use your own input, pass its JSON file path as an argument. For runs that take longer than five minutes, use the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) and fetch the finished run’s dataset.

<details>
<summary>Call the API directly</summary>

Run from the repository root with `APIFY_TOKEN` set. Each snippet uses the same example input.

**Python**

```python
import json
import os
from pathlib import Path
from urllib.request import Request, urlopen

request = Request("https://api.apify.com/v2/acts/deepmine~b2b-leads-finder/run-sync-get-dataset-items",
                  data=Path("examples/input.json").read_bytes(),
                  headers={"Content-Type": "application/json"})
request.add_unredirected_header("Authorization", f"Bearer {os.environ['APIFY_TOKEN']}")
with urlopen(request, timeout=310) as response:
    print(json.load(response))
```

**JavaScript (Node.js)**

```javascript
import { readFile } from 'node:fs/promises';

const response = await fetch('https://api.apify.com/v2/acts/deepmine~b2b-leads-finder/run-sync-get-dataset-items', {
  method: 'POST',
  headers: { Authorization: `Bearer ${process.env.APIFY_TOKEN}`, 'Content-Type': 'application/json' },
  body: await readFile('examples/input.json'),
  redirect: 'error',
});
if (!response.ok) throw new Error(`Apify returned HTTP ${response.status}`);
console.log(await response.json());
```

Save the JavaScript as an `.mjs` file and run it with Node.js.

**curl (Bash)**

```bash
curl --disable --silent --show-error --fail --max-time 310 \
  --header 'Content-Type: application/json' --header @- \
  --data-binary @examples/input.json \
  'https://api.apify.com/v2/acts/deepmine~b2b-leads-finder/run-sync-get-dataset-items' <<< "Authorization: Bearer ${APIFY_TOKEN:?Set APIFY_TOKEN}"
```

</details>

## Example input

Look up two known company domains without requiring an email match. See the [input form](https://apify.com/deepmine/b2b-leads-finder/input-schema) for more options.

```json
{
  "companyDomains": [
    "buffer.com",
    "ghost.org"
  ],
  "requireEmail": false,
  "maxItems": 2
}
```

## Output fields

Selected fields from the hosted dataset definition. Availability varies by record and input settings.

| Field | Meaning |
| --- | --- |
| `companyName` | Company name |
| `domain` | Company domain |
| `website` | Company website |
| `industry` | Industry when available |
| `location` | Location when available |
| `sourceUrl` | Source used for the record |

## Pricing

USD per 1,000 events, checked December 24, 2026. Your Apify plan sets the price. Check [current pricing](https://apify.com/deepmine/b2b-leads-finder/pricing) before running at scale.

| Event | Free | Starter | Scale | Business | Platinum | Diamond | When charged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Result | $0.79 | $0.69 | $0.59 | $0.49 | $0.49 | $0.49 | One unique company saved to the dataset. Runs with no results are free. |

## MCP

Merge the `mcpServers` entry from [this config](mcp/config.json) into your Claude Desktop or Cursor configuration. Replace `YOUR_APIFY_TOKEN` in your local copy. The [Apify MCP server](https://docs.apify.com/mcp) runs via `npx` and requires Node.js 22 or later.

```json
{
  "mcpServers": {
    "b2b-leads-finder": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server@0.23.0",
        "--tools",
        "deepmine/b2b-leads-finder",
        "--no-telemetry-enabled"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Example prompt: Look up buffer.com and ghost.org. Return the company name, domain, and source URL.

## n8n

Import [workflow.json](n8n/workflow.json). In **Run Actor**, select a Header Auth credential with header name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your own token. Start the manual trigger to fetch the example dataset.

The companion examples use the [MIT License](LICENSE).
