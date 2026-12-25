# Fix order

Which findings to pick first. Each row is one change, however many checks it clears. Only a failed check counts.

Take up to three rows that apply, critical before high before medium. Between rows of the same severity, the higher row comes first. Rows that come out low are optional: mention them under "what can wait", with any higher rows that didn't fit.

| # | Failing checks | Severity | Applies when |
| --- | --- | --- | --- |
| 1 | `indexable` | critical | Always. On one page's report, ask first whether that page is kept out of search on purpose, such as a cart or a thank-you page. If it is, leave it out |
| 2 | `contentWithoutJs` | critical if people see more text in a browser than the scan found, medium if the page is simply short. If you can't tell, ask | Always |
| 3 | `aiCrawlerAccess` | critical if robots.txt or the server turns away every AI search crawler tested, otherwise high | Always |
| 4 | `https` | high | Always |
| 5 | `canonical` | high if it names another site, otherwise medium | Always |
| 6 | `structuredData`, `entitySchema` | high if there's no markup for the business, medium if it only lacks something such as profile links | Always. One change. On one page's report they are two separate findings (below) |
| 7 | `titleAndDescription` | medium | Always |
| 8 | `sitemap` | medium | Always |
| 9 | `robotsTxt`, `robotsTxtAiRules`, `contentSignals` | medium if there's no usable robots.txt, low if only the AI rules or Content Signals are missing | Always. One change to one file |
| 10 | `ucp`, `acp` | medium | Only when the site sells online and neither passes. If one passes, the other can wait |
| 11 | `headingStructure` | medium | Always |
| 12 | `responseTime` | medium | Always. It's one measurement, and a scan within 10 minutes returns the same one. On a first scan, put it under what can wait and offer to measure it again later |
| 13 | `language` | low | Always |
| 14 | `markdownNegotiation` | low | Always |
| 15 | `webMcp` | low | Only when the page has something to do, such as a search, booking or quote form |
| 16 | `agentSkills`, `ard`, `linkHeaders` | low | Only when the owner wants to publish instructions for agents. One change |

If only low rows are left, say the basics are in place.

## On one page's report

The report marks each finding "This page" or "Whole site". Say which one it is when you list a fix, and don't count the two kinds as one fix.

- **entitySchema** is about the homepage's business markup. It keeps the severity in row 6, and the fix goes on the homepage.
- **structuredData** is about the page that was scanned. It's medium. The page needs markup about its own content, never a copy of the business markup. `ai-search-fix` doesn't write that, so say that it's a job for their web developer or coding agent.

## Only if the business has the service

These checks look for a file that describes a service. Without the service there is nothing to fix, so they go under "what can wait". If the owner says they have it, treat the finding as medium.

| Failing checks | The service |
| --- | --- |
| `apiCatalog` | A public API |
| `oauthDiscovery`, `oauthProtectedResource` | Sign-in for outside software that uses that API or service |
| `authMd` | A service that lets agents register for access |
| `mcpServerCard` | An MCP server |
| `a2aAgentCard`, `ap2` | The business's own AI agent |
| `dnsAid` | An agent or MCP server to point to |
| `x402`, `mpp` | Content, data or an API sold per request |

If the finding says a file or an endpoint is there but old, incomplete or wrong, the service probably exists. Don't say it doesn't. Ask the owner.

## Never a fix

`webBotAuth`, `personalAgentProtocol`, `searchForAgents`, `pageTypeSchema` and `llmsTxt` are informational. Mention one only if the owner asks.
