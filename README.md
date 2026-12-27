# HTML Email & Newsletter Rendering QA Checker: agent integration kit

Check one HTML email or `.eml` newsletter for rendering and pre-send problems before it is sent. The checker renders the message in headless Chromium at desktop (600x900) and mobile (375x812) viewports, rechecks contrast in dark mode by default, and inspects the HTML source. It returns a JSON report with `status` of `pass`, `warn`, or `fail`, issue codes with the selector of each issue, and desktop and mobile PNG evidence screenshots. It reports problems and does not edit or send the email.

- Apify Store listing (after publishing): https://apify.com/balmy_carving/html-email-visual-layout-qa-verifier
- Actor: `balmy_carving/html-email-visual-layout-qa-verifier`
- Pricing: https://apify.com/balmy_carving/html-email-visual-layout-qa-verifier/pricing

This repository contains integration instructions and discovery files only. The checker itself runs on Apify.

## Office QA Suite

This checker complements an Office QA Suite. Each checker takes one file per run and returns a JSON `pass`, `warn`, or `fail` report.

| Format | Checker | Store listing | MCP endpoint |
| --- | --- | --- | --- |
| Spreadsheets and PDFs | Spreadsheet & PDF QA Verifier | https://apify.com/balmy_carving/spreadsheet-pdf-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/spreadsheet-pdf-qa-verifier` |
| PowerPoint (`.pptx`) | PowerPoint Visual & Layout QA Verifier | https://apify.com/balmy_carving/pptx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/pptx-visual-layout-qa-verifier` |
| Word (`.docx`) | Word Visual & Layout QA Verifier | https://apify.com/balmy_carving/docx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier` |
| Charts (SVG, HTML, PNG) | Chart & SVG Visual Layout QA Checker | https://apify.com/balmy_carving/chart-svg-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/chart-svg-visual-layout-qa-verifier` |
| HTML email and newsletters | HTML Email & Newsletter Rendering QA Checker (this kit) | https://apify.com/balmy_carving/html-email-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/html-email-visual-layout-qa-verifier` |
| Contract bundles | Contract Bundle Consistency & Cross-Reference Auditor ($0.10/bundle, `contract-bundle` mode of the Word Actor) | https://apify.com/balmy_carving/docx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier` |

Contract Bundle Consistency & Cross-Reference Auditor costs $0.10/bundle, plus the $0.00005 Actor start event. MCP server name: `io.github.jmeitz-claw/contract-bundle-consistency-auditor`. [Starter kit](https://github.com/jmeitz-claw/contract-bundle-consistency-auditor-mcp).

## Price per check

Planned pricing is pay-per-event. Platform usage costs are included in these prices. Prices apply only after pricing is configured on the Actor; see the Pricing tab for current prices.

| Event | Price | When it is charged |
| --- | --- | --- |
| `email-checked` | $0.04 | Once per checked email, after the report is saved |
| `apify-actor-start` | $0.00005 | When the Actor starts (once for up to 1 GB of memory, then once per GB) |

There is no additional charge for writing the report to the dataset.

No `email-checked` event is charged when the run input is invalid (including `htmlText` over 2 MB or `fileBase64` over 5 MB decoded), or when the URL is rejected (including by the private-address guard) or the download fails (for example HTTP 404). These runs fail without writing a report. The automatic start event is separate and can apply to failed runs.

An email that is checked and contains rendering problems is charged. An input that cannot be read as an email returns a structured `fail` report with `EMAIL_UNREADABLE`, and that report is also charged.

## Endpoint

The checker is exposed through Apify's hosted MCP server, scoped to this one Actor:

```
https://mcp.apify.com?tools=balmy_carving/html-email-visual-layout-qa-verifier
```

- Transport: Streamable HTTP.
- Tool name: `balmy_carving--html-email-visual-layout-qa-verifier`.
- Authentication is required to run the Actor. Use either:
  - Apify OAuth sign-in, if your MCP client supports OAuth, or
  - the header `Authorization: Bearer <APIFY_TOKEN>`, where the token is your Apify API token or a prepaid, spend-capped token that an agent buys from Apify AGI (agentic payments, minimum $1, experimental).

You can also call the default Apify MCP server at `https://mcp.apify.com` and run the Actor by name with `call-actor`.

## Cursor

Add to `.cursor/mcp.json` in a project, or `~/.cursor/mcp.json` globally:

```json
{
  "mcpServers": {
    "html-email-visual-layout-qa": {
      "url": "https://mcp.apify.com?tools=balmy_carving/html-email-visual-layout-qa-verifier",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Replace `<APIFY_TOKEN>` with your Apify API token, or omit the `headers` object to sign in with Apify OAuth. Do not commit a real token to a repository.

## Claude Desktop and claude.ai

Add a custom connector with the scoped URL:

1. Open **Customize**, then **Connectors** (in Claude Desktop: **Settings**, then **Connectors**).
2. Add a custom connector named `Email Rendering QA` with the URL `https://mcp.apify.com?tools=balmy_carving/html-email-visual-layout-qa-verifier`.
3. Under **Sign-in method**, choose **OAuth** to sign in to Apify, or **API key** with **Authorization: Bearer** and paste your Apify API token.

## LangChain (Python, `langchain-mcp-adapters`)

```python
import os
from langchain_mcp_adapters.client import MultiServerMCPClient

client = MultiServerMCPClient(
    {
        "html_email_visual_layout_qa": {
            "transport": "http",
            "url": "https://mcp.apify.com?tools=balmy_carving/html-email-visual-layout-qa-verifier",
            "headers": {"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
        }
    }
)
tools = await client.get_tools()
```

## CrewAI

```python
import os
from crewai import Agent
from crewai.mcp import MCPServerHTTP

agent = Agent(
    role="Email QA reviewer",
    goal="Check generated newsletters before sending",
    backstory="Reviews HTML emails produced by other agents.",
    mcps=[
        MCPServerHTTP(
            url="https://mcp.apify.com?tools=balmy_carving/html-email-visual-layout-qa-verifier",
            headers={"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
            streamable=True,
        )
    ],
)
```

## Direct REST call

`POST /v2/actors/:actorId/run-sync-get-dataset-items` runs the Actor and returns its dataset items in the HTTP response.

```bash
curl -X POST \
  "https://api.apify.com/v2/actors/balmy_carving~html-email-visual-layout-qa-verifier/run-sync-get-dataset-items" \
  -H "Authorization: Bearer <APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"htmlText": "<!DOCTYPE html><html lang=\"en\">...</html>"}'
```

## Direct MCP call

```bash
# Example tools/call body. Send it only after the MCP initialize handshake,
# and include the Mcp-Session-Id header if the server returned one.
curl -X POST \
  "https://mcp.apify.com?tools=balmy_carving/html-email-visual-layout-qa-verifier" \
  -H "Authorization: Bearer <APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "balmy_carving--html-email-visual-layout-qa-verifier",
      "arguments": {"url": "https://example.com/newsletters/march.html"}
    }
  }'
```

`https://example.com/...` is a placeholder. Use a public HTTPS link to your own email.

The Actor tool returns the run's storage IDs, not the report itself. Read the report with `get-dataset-items` and the returned dataset ID, or with `get-key-value-store-record` for the `OUTPUT` key. The PNG evidence is in the `desktop.png` and `mobile.png` records.

## Input

Provide exactly one of `htmlText`, `fileBase64`, or `url`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `htmlText` | string | — | Inline HTML email or raw `.eml` source. Max 2 MB. |
| `fileBase64` | string | — | Base64-encoded `.html` or `.eml` file. Max 5 MB decoded. |
| `url` | string | — | Public HTTPS URL of one HTML email or `.eml` file. Max 5 MB. |
| `fileName` | string | — | Optional original file name. A `.eml` suffix forces MIME parsing. |
| `minFontPx` | number | `12` | Visible text smaller than this size is reported as `EMAIL_FONT_TINY`. |
| `gmailClipLimitBytes` | integer | `102400` | Gmail clip limit in bytes. A warning is emitted at 88% of the limit. |
| `checkDarkMode` | boolean | `true` | If `true`, also measure contrast under `prefers-color-scheme: dark`. |
| `failOnWarnings` | boolean | `false` | If `true`, any warning makes the status `fail`. |
| `captureScreenshots` | boolean | `true` | If `true`, save `desktop.png` and `mobile.png` evidence. |

## Issue codes

| Code | Severity | Meaning |
| --- | --- | --- |
| `EMAIL_UNREADABLE` | error | Empty, non-HTML/EML, or unparseable payload, or `.eml` with no `text/html` part. |
| `EMAIL_GMAIL_CLIP_RISK` | error / warning | HTML larger than the Gmail clip limit (error), or at least 88% of that limit (warning). |
| `EMAIL_HORIZONTAL_OVERFLOW` | error | Rendered content is wider than the 600 px desktop or 375 px mobile viewport. |
| `EMAIL_TEXT_OVERLAP` | error | Two visible text runs overlap beyond tolerance. |
| `EMAIL_TEXT_CLIPPED` | error | Text is clipped by overflow or extends outside the viewport. |
| `EMAIL_UNSUPPORTED_CSS` | warning | Flex, grid, fixed or sticky positioning, script, media, form, iframe, or `@import`. |
| `EMAIL_IMAGE_MISSING_ALT` | warning | Visible image missing alt text. |
| `EMAIL_IMAGE_BROKEN_OR_EMPTY` | error | Empty, unresolved, malformed, or broken `data:` image `src`. |
| `EMAIL_INSECURE_HTTP_ASSET` | warning | `http://` image or link URL. |
| `EMAIL_BROKEN_OR_PLACEHOLDER_LINK` | error | Empty, `#`, `javascript:`, localhost, `example.com`, or token `href`. |
| `EMAIL_CTA_TOO_SMALL` | warning | Button-styled call to action smaller than 44x36 px on mobile. |
| `EMAIL_FONT_TINY` | warning | Visible text below `minFontPx` (default 12 px); footer or legal text may go down to 10 px. |
| `EMAIL_LOW_CONTRAST` | warning | WCAG 2.1 contrast below 4.5:1, or 3.0:1 for large text. |
| `EMAIL_PLACEHOLDER_LEFT` | error | Leftover `{{...}}`, `*\|...\|*`, `[FIRST_NAME]`, `TODO`, `TBD`, or lorem ipsum. |
| `EMAIL_MISSING_PREHEADER` | warning | Missing `<title>`, preheader preview text, or `lang` on `<html>`. |

## Output

One dataset item per checked email, also stored as the `OUTPUT` key-value record. Example from a clean newsletter:

```json
{
  "schemaVersion": "1.0.0",
  "actorVersion": "0.0.1",
  "status": "pass",
  "summary": {
    "htmlBytes": 3714,
    "gmailClipLimitBytes": 102400,
    "errorCount": 0,
    "warningCount": 0,
    "issueCount": 0,
    "viewportsChecked": [
      "desktop-600x900",
      "mobile-375x812"
    ],
    "darkModeChecked": true
  },
  "issues": [],
  "evidence": {
    "desktopScreenshotKey": "desktop.png",
    "mobileScreenshotKey": "mobile.png"
  },
  "runId": "<actor run id>"
}
```

A failed verification (`status: "fail"`) is still a successful run when the report was produced. Read `status` in the report. `warn` means the report contains only warnings. With `failOnWarnings: true`, warnings make the status `fail`.

## Discovery files

- [`llms.txt`](llms.txt): short guide for AI agents.
- [`.well-known/agent-card.json`](.well-known/agent-card.json): A2A Agent Card describing this service, its access endpoints, prices, and input/output schema. [`.well-known/agent.json`](.well-known/agent.json) is the same file under the older name. These files are useful only when hosted at a domain you control.
- [`server.json`](server.json): metadata for the official MCP Registry, describing the remote Apify MCP endpoint above.

## Limits and notes

- Supported inputs: HTML email and `.eml` files.
- Rendering uses headless Chromium with the fonts installed in the Actor, so layout can differ from a mail client when an email names fonts that are not installed. Client-specific engines such as Outlook's Word renderer are not emulated.
- Layout checks are heuristics and can miss issues or raise false alarms on unusual emails.
- Remote images, fonts, and tracking pixels are not loaded during rendering.
- `url` must be public HTTPS. Non-HTTPS URLs and private, loopback, link-local, and metadata addresses are rejected.
- Do not send emails containing secrets or personal data you are not allowed to share with a third-party service.

## License

MIT. See [LICENSE](LICENSE).
