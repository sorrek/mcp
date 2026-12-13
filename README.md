<!-- mcp-name: io.magellandata/spotlight -->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-light.png">
    <img src="assets/logo.png" alt="Magellan Data" width="420">
  </picture>
</p>

# Magellan Data MCP

**Corporate ownership intelligence for AI agents.** Connect Claude, Cursor, or any
MCP-compatible client to [Magellan Data](https://magellandata.io)'s Spotlight platform
and ask who owns whom — parent companies, PE backing, corporate families, and portfolio
siblings — over lists of thousands of companies at a time.

Hosted server. No install. In Claude, add the Magellan Data plugin or connector from the
directory and sign in with your Spotlight account (OAuth). No key to copy. Local clients
such as Claude Code, Cursor, and VS Code can also connect with an API key.

```
https://spotlight-mcp.magellandata.io/mcp
```

That's an MCP endpoint, not a web page — paste it into your client's config, not your
browser. Opening it directly returns an error, which is the correct behaviour for every
hosted MCP server.

---

## Try asking

Once connected, these all work in plain language:

> "Read `accounts.xlsx` and tell me which of these companies are PE-backed, and by whom."

> "We just closed Moosend. Find every other company owned by the same PE firm — those are
> our warm expansion targets."

> "Which of my 200 accounts are subsidiaries of a larger parent? Append the parent company
> to the spreadsheet and save it."

> "Map the full corporate family under Constant Contact's parent so I can see the sister
> companies I'm not covering."

The agent handles the whole pipeline — submitting the batch, polling until the runs
finish, checking the price, and joining results back to your original file by `input_url`.

---

## Quick start

**1. Create a Spotlight account.** Sign up at [app.magellandata.io](https://app.magellandata.io).
New accounts start with free credits.

**2. Connect your client.**

<details open>
<summary><b>Claude (claude.ai and Claude Desktop)</b></summary>

Find **Magellan Data** in Claude's directory and add it. You'll be sent to Spotlight to sign
in and approve access, and Claude handles tokens from there. The plugin also adds the three
[skills](#skills) below.
</details>

<details>
<summary><b>Claude Code</b></summary>

Install the plugin from this repo's marketplace (MCP connection plus skills):

```bash
/plugin marketplace add sorrek/mcp
/plugin install magellan-data@magellan-data
```

Then run `/mcp`, choose **magellan-data**, and sign in with your Spotlight account in the
browser window that opens.

To add just the MCP server without the skills, run this in your terminal, then sign in
through `/mcp`. No key is needed:

```bash
claude mcp add --transport http magellan-data https://spotlight-mcp.magellandata.io/mcp
```

To connect with an API key instead, generate one in the Spotlight dashboard, put it in the
`MAGELLAN_API_KEY` environment variable, and add the server directly:

```bash
claude mcp add --transport http magellan-data https://spotlight-mcp.magellandata.io/mcp \
  --header "Authorization: Bearer $MAGELLAN_API_KEY"

claude mcp list   # expect: magellan-data ... ✓ Connected
```
</details>

<details>
<summary><b>Cursor</b></summary>

Set `MAGELLAN_API_KEY` in your environment, then add to `~/.cursor/mcp.json` (or
`.cursor/mcp.json` in a project). This is the same as [`mcp.json`](mcp.json) in this repo:

```json
{
  "mcpServers": {
    "magellan-data": {
      "url": "https://spotlight-mcp.magellandata.io/mcp",
      "headers": {
        "Authorization": "Bearer ${env:MAGELLAN_API_KEY}"
      }
    }
  }
}
```
</details>

<details>
<summary><b>VS Code</b></summary>

Add to `.vscode/mcp.json`. This prompts for the key rather than storing it in the file:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "magellanKey",
      "description": "Magellan Data API key",
      "password": true
    }
  ],
  "servers": {
    "magellan-data": {
      "type": "http",
      "url": "https://spotlight-mcp.magellandata.io/mcp",
      "headers": { "Authorization": "Bearer ${input:magellanKey}" }
    }
  }
}
```
</details>

<details>
<summary><b>Any other MCP client</b></summary>

The server speaks **Streamable HTTP** and is stateless. Point any compliant client at
`https://spotlight-mcp.magellandata.io/mcp` with an `Authorization: Bearer <your API key>`
header.
</details>

**3. Verify.** Ask your agent: *"Check my Magellan Data credit balance."* If it comes back
with a number, you're connected. That call is free.

---

## Authentication

Two methods are supported. Use whichever fits how you're connecting.

**OAuth 2.1** is the primary method, used by hosted connectors such as claude.ai and
ChatGPT. There's nothing OAuth-specific to set up on your side: when you add the connector
from the directory, you'll be sent to Spotlight to sign in and approve access (the usual
"connect, sign in, allow" flow), and the client handles tokens from there. Usage is billed
to the Spotlight account you approved with.

Claude Code supports the same OAuth sign-in, through the plugin or a plain `claude mcp add`
with no key.

**API keys** are for Cursor, VS Code, and other clients configured by hand, for headless
or scripted use, and for the REST API. Generate a key in the
[Spotlight dashboard](https://app.magellandata.io) and pass it as a Bearer token in the
`Authorization` header, as shown in the quick start above. Keep it in an environment
variable or a prompted input, never in a committed file. Usage is billed to the key that
made the call.

Either way, every request is authenticated and attributed to one Spotlight account.
The two methods differ only in how the credential reaches the server.

---

## Data and privacy

The plugin sends the company website URLs you ask about, plus the batch, run, and
output-type identifiers needed to process them, to Magellan Data's hosted server at
`spotlight-mcp.magellandata.io`, which uses `api.magellandata.io`. Results come back as
short-lived download links on `api.magellandata.io`. Nothing else from your conversation
or files is sent: when you hand the agent a spreadsheet, only the URL column goes to the
server, and the join back to your file happens locally. See the
[privacy policy](https://magellandata.io/privacy-policy).

---

## What you can look up

| Output type | Answers | Cost |
| --- | --- | --- |
| `parent_companies` | Is this company a subsidiary, and of whom? | 70 credits per URL **where a parent is found** — no match, no charge |
| `pe_ownership` | Is it PE-backed, by which firm, and what deal type? | 70 credits per URL **found to be PE-backed** — no match, no charge |
| `corporate_families` | Every subsidiary and sister company under a shared parent | 20 credits per record returned (none found, no charge) |
| `pe_portfolios` | Every company held by the same PE firm | 20 credits per record returned (none found, no charge) |

For `parent_companies` and `pe_ownership` you pay only for hits: a URL where nothing is
discovered costs nothing, so 70 credits × your URL count is the *ceiling*, not the bill.
The other two are priced per output record. Either way the exact price is known once a
run completes — the agent reads it off the run and tells you before downloading.

---

## How credits work

This is the part worth understanding, because it's what keeps an autonomous agent from
quietly burning your balance:

- **Submitting a batch is free.** So is starting the processing runs, polling their status,
  and checking your balance.
- **Credits are charged at exactly one point:** `download_run`. Nothing before it costs
  anything.
- **The agent surfaces the price first.** Every run carries a `price` field, and the server
  instructs connected clients to read it and state it before every download. If you
  haven't already told the agent to go ahead, it waits for your OK.
- **Re-downloads are free, forever.** Once a run is purchased it stays purchased. If a
  download link expires, just ask again — no second charge.

If you'd rather not think about it: everything up to and including "how much will this
cost" is free, and the agent will ask.

---

## Tools

| Tool | Charges credits? | What it does |
| --- | --- | --- |
| `check_credits` | No | Your available balance. Doubles as a connection check. |
| `submit_batch` | No | Create a batch from 1–5,000 company URLs. Returns a `batch_id`. |
| `process_batch` | No | Start async runs — one per output type. Returns immediately. |
| `list_runs` | No | Every run for a batch: status, price, purchase state. |
| `get_run_status` | No | One run's status and price. Poll this until `completed`. |
| `download_run` | **Yes** | Buys the results. Returns a short download link plus a preview. |

The flow is always **submit → process → poll → download**. Results come back as a short
download link (`https://api.magellandata.io/dl/…`, valid for 1 hour) rather than inline,
so a 2-million-row result set never touches your agent's context window. The link needs
no auth header — hand it straight to `curl`, `pandas.read_csv`, or a browser. In hosted
chat environments without general internet access (like the claude.ai connector), the
assistant presents it as a clickable link for you to open rather than fetching it itself.

There's also a **`magellan_playbook` prompt** — a GTM strategy guide covering expansion-
target ranking, `deal_type` interpretation, and MSA-timing triggers. In Claude Code it shows
up as a slash command under the `magellan-data` server.

---

## Working example

[`examples/quickstart.py`](examples/quickstart.py) runs the full pipeline against the REST
API directly — useful for understanding what the agent is doing under the hood, or for
wiring Magellan Data into a non-agentic pipeline.

```bash
export MAGELLAN_API_KEY=<your API key>
python examples/quickstart.py --urls moosend.com constantcontact.com --type pe_ownership
```

[`examples/accounts.csv`](examples/accounts.csv) is a 12-row fixture you can point an
agent at without supplying your own data. The companies span independents, acquired
subsidiaries, and PE-backed businesses, so each output type returns something. Enriching all
twelve costs at most 840 credits per match-based output type (only the companies where
something is found are charged) — cheap enough to validate the pipeline for real.

It stops and asks before the download step, so you can run it end to end without spending
credits until you mean to.

[`examples/PROMPTS.md`](examples/PROMPTS.md) has a walkthrough of agent prompts in
increasing order of ambition, with the expected cost of each noted up front.

---

## Skills

The [`skills/`](skills/) directory holds task-focused playbooks that turn raw tool output
into a finished deliverable — a ranked target list, a coverage map, an enriched
spreadsheet — instead of JSON. They ship with the Magellan Data plugin: Claude loads them
on its own when a request matches, and in Claude Code you can also run them directly as
`/magellan-data:account-expansion`, `/magellan-data:pe-portfolio-map`, and
`/magellan-data:ownership-enrichment`. Clients without skill support can be pointed at the
markdown directly.

| Skill | Produces |
| --- | --- |
| `account-expansion` | Ranked warm-intro targets from a closed-won account's ownership graph |
| `pe-portfolio-map` | Coverage map of a PE firm's portfolio against your existing accounts |
| `ownership-enrichment` | Your account list, enriched in place with parent and PE-backing columns |

---

## Repository contents

```
.mcp.json                     Plugin MCP registration (OAuth, no key)
mcp.json                      MCP registration (Cursor, reads MAGELLAN_API_KEY)
.vscode/mcp.json              MCP registration (VS Code, prompts for key)
.claude-plugin/
  plugin.json                 Claude plugin metadata
  marketplace.json            Claude marketplace metadata
server.json                   Official MCP Registry metadata
skills/*/SKILL.md             Task playbooks
examples/
  quickstart.py               Full pipeline against the REST API
  PROMPTS.md                  Agent prompt walkthrough
  accounts.csv                12-row test fixture
assets/
  logo.png                    Wordmark, navy (for light backgrounds)
  logo-light.png              Wordmark, white (for dark backgrounds)
  social-preview.png          1280x640 social card — upload under
                              Settings > Social preview
  social-preview-light.png    Light-background alternate
```

To use the manifests locally:

```bash
git clone https://github.com/sorrek/mcp.git
```

Then point your client at the repo root or the specific manifest path.

---

## Troubleshooting

**The endpoint URL shows an error in my browser.**
Expected. `/mcp` speaks JSON-RPC over POST; the transport spec reserves GET on that path for
opening an event stream, so a server like this one that doesn't offer streams answers with
405. There's nothing to see there. To check the server is actually up, ask your agent to
call `check_credits` — that's free and exercises the whole auth path.

**My client connects but lists no tools.**
Almost always an auth problem rather than a transport one. With OAuth, remove and re-add
the connector to sign in again. With an API key, confirm the header is
`Authorization: Bearer <your API key>` with the `Bearer ` prefix, that the environment
variable is actually set where the client runs, and that the key is active in the
Spotlight dashboard. A client that sends an `Authorization` header won't fall back to
OAuth, so don't set both.

**A download link says it has expired (HTTP 410).**
Download links last an hour. Call `download_run` again for a fresh one — re-downloads are
free.

**A run has been `processing` for a long time.**
Large batches take minutes, not seconds. Poll every 10–30 seconds rather than in a tight
loop. If a run sits past 20 minutes, open an issue with the `run_id`.

---

## Notes and limits

- **Batch size:** up to 5,000 URLs per batch. Larger lists should be chunked; the agent will
  do this if you ask.
- **Timing:** large runs take minutes, not seconds. Polling every 10–30 seconds is the right
  cadence and the server instructions say so.
- **Overlapping inputs:** if two input companies share a parent or a PE firm, you're charged
  for both inputs. Every output row carries `input_url`, so deduplicating client-side is
  trivial.
- **Auth:** every request carries either an OAuth token or an API key (see
  [Authentication](#authentication)), so usage is always attributed to the right
  Spotlight account.

---

## Roadmap

- Listing in the official MCP Registry and downstream directories
- `last_verified` timestamps on ownership records

Issues and feature requests are welcome — open one on this repo.

---

## Support

- **API documentation:** [docs.magellandata.io](https://docs.magellandata.io)
- **Bugs and requests:** [open an issue](https://github.com/sorrek/mcp/issues)
- **Data quality problems:** [support@magellandata.io](mailto:support@magellandata.io?subject=Data%20quality%20issue)
- **Commercial questions:** [magellandata.io](https://magellandata.io)

## License

[MIT](LICENSE) — this repository. The Spotlight API itself is a commercial service governed
by the Magellan Data terms of service.
