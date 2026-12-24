# Agent Ready Report by agenticplug.ai

## What is Agent Ready Report?

Agent Ready Report is a website scanner by agenticplug.ai that shows how ready a public website is for AI agents and AI search. Give it a website address and it runs 37 checks, explains the results in plain English and technically, and can write up fixes for your developer or coding agent. A scan usually takes 5 to 30 seconds and needs no account.

## Who is it for?

Agent Ready Report is for business owners, marketers and developers who want to know whether AI assistants can find, read and use a website. You can ask it about any public website, for example:

- "Can ChatGPT and Perplexity read my website?"
- "Can AI agents interact with my website?"
- "What should I fix first for AI search?"
- "Is my online store ready for AI shopping agents?"

## What does it check?

Agent Ready Report runs 37 checks in three groups: up to 32 are scored, and 5 are for information only. A full report adds what counts as a pass, the evidence and the official sources.

- Agent readiness: whether AI agents can find and work with a website. This includes robots.txt rules for AI crawlers, a sitemap, Markdown for agents, an MCP server card, WebMCP and DNS-AID.
- AI search foundations: whether AI search can read and understand a website. This includes HTTPS, AI crawler access, structured data and response time.
- Agentic commerce: whether a website supports the payment and checkout standards AI shopping agents use (x402, MPP, UCP, ACP and AP2). This is scored only for sites that sell online.

## How does it help you fix a website?

Agent Ready Report starts with the fixes that matter most, up to three at a time, and you can ask for the others.

- It can write an agent readiness or AI search fix as a prompt for your coding agent or a note for your web developer.
- It explains agentic commerce results, but doesn't write prompts, notes or payment code for them.
- It is designed to ask you to confirm business facts before they go into a fix, and to leave out files for services you don't have.
- It can scan the website again once the change is live, to check it.

## Does it change your website?

No. Agent Ready Report's tools only read what a website shows publicly. They never change a website, sign in, submit forms or buy anything. You, your developer or your coding agent make the change. If you're already working in your site's code with an assistant, the assistant is designed to ask before changing anything there.

## What are its limits?

Agent Ready Report scans the homepage, a set of standard files and addresses on the site, and the domain's DNS records.

- It cannot scan private networks, IP addresses or pages behind a login.
- When a site doesn't answer, or its bot protection stops the scanner, the affected checks usually say "couldn't check" instead of failing.
- The markup it writes for a structured data fix is a basic starting block for the homepage. The assistant may also read your homepage's text to prepare it.
- The same site can be scanned about four times a minute, and a repeat request within 10 minutes usually gets the saved result.

A report is an automated check at one point in time. It does not guarantee how any AI assistant or search engine will treat a website.

## What's inside

- **Agent Ready Report server** (`https://scan.agenticplug.ai/mcp`): two read-only tools. `scan_website` scans a site. `explain_check` explains any single check.
- **`agent-ready-scan`**: runs the report, explains it in plain language and starts with the fixes that matter most, up to three at a time. You can ask for the others.
- **`agent-readiness-fix`**: turns an agent readiness finding into a prompt for your coding agent or a note for your web developer, then scans again to check it.
- **`ai-search-fix`**: does the same for AI search findings, including a basic starting block of business markup for the homepage.

## Try it

- How agent-ready is example.com?
- Can ChatGPT and Perplexity read my website? It's myplumbing.com
- Can AI agents interact with my website? It's myplumbing.com
- My store sells online. Can AI shopping agents buy from mystore.com?
- Scan example.com, then write a prompt for my coding agent to add a robots.txt file.

## What is sent

The server receives the website address you ask it to scan, the scan options and the technical details that come with any web request, such as an IP address. It does not store IP addresses or request headers, and it does not receive the rest of your conversation. The privacy policy says what is kept and for how long.

- Privacy: https://agenticplug.ai/privacy-policy#agent-ready-report
- Terms: https://agenticplug.ai/terms-of-service#agent-ready-report
- Docs: https://agenticplug.ai/agent-ready-report/docs
- Support: info@agenticplug.ai

## License

Copyright 2026 agenticplug.ai. Licensed under the Apache License 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). The license covers the files in this repository, not the hosted scanner or the Agent Ready Report and agenticplug.ai names.
