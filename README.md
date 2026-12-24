# Agent Ready Report by agenticplug.ai

Agent Ready Report scans a public website and reports how ready it is for AI agents and AI search. It runs 37 checks in three groups: agent readiness (for example robots.txt rules for AI crawlers, a sitemap, markdown for agents, an MCP server card, WebMCP and DNS-AID), agentic commerce (x402, MPP, UCP, ACP and AP2, scored only for sites that sell online) and AI search foundations (for example HTTPS, AI crawler access, structured data and response time). Each result is explained in plain English and technically, and a full report adds the pass criteria, the evidence and the official sources.

It is built for business owners, marketers and developers who want to know whether AI assistants can find, read and use a website. A scan takes 5 to 30 seconds and needs no account.

## What's inside

- **Agent Ready Report server** (`https://scan.agenticplug.ai/mcp`): two read-only tools. `scan_website` scans a site. `explain_check` explains any single check.
- **`agent-ready-scan`**: runs the report, explains it in plain language and picks up to three fixes to make first.
- **`agent-readiness-fix`**: turns an agent readiness finding into a prompt for your coding agent or a note for your web developer, then scans again to check it.
- **`ai-search-fix`**: does the same for AI search findings, including a basic starting block of business markup for the homepage.

Agentic commerce findings are explained, not written up as fixes.

## Try it

- How agent-ready is example.com?
- Can ChatGPT and Perplexity read my website? It's myplumbing.com
- My store sells online. Can AI shopping agents buy from mystore.com?
- Scan example.com, then write a prompt for my coding agent to add a robots.txt file.

## Limits

- The tools only read and never change your website. You, your developer or your coding agent make the change. If you're already working in your site's code with an assistant, it asks before changing anything there.
- It only reads what any visitor to a public website can see. The scan covers the homepage, the site's public root files and the domain's DNS records.
- It never signs in, submits forms or buys anything, and it cannot scan private networks, IP addresses or pages behind a login.
- When a site blocks or times out a request, that check is reported as couldn't check, not as a failure.
- The same site can be scanned at most four times a minute, and a repeat request within 10 minutes is answered from a cache.
- A report is an automated check at one point in time. It does not guarantee how any AI assistant or search engine will treat a website.

## What is sent

The server receives the website address you ask it to scan, the scan options and the technical details that come with any web request, such as an IP address. It does not store IP addresses or request headers, and it does not receive the rest of your conversation. The privacy policy says what is kept and for how long.

- Privacy: https://agenticplug.ai/privacy-policy#agent-ready-report
- Terms: https://agenticplug.ai/terms-of-service#agent-ready-report
- Docs: https://agenticplug.ai/agent-ready-report/docs
- Support: info@agenticplug.ai

## License

Copyright 2026 agenticplug.ai. Licensed under the Apache License 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). The license covers the files in this repository, not the hosted scanner or the Agent Ready Report and agenticplug.ai names.
