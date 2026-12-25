# Agent-readiness fixes

What to change for each check. The pass criteria and official sources come from `explain_check`, so they aren't repeated here.

## Any site

**robots.txt** (`robotsTxt`, `robotsTxtAiRules`, `contentSignals`): one file, one change.
- Start from the live file at /robots.txt and compare it with the one in the code. If the host, a plugin or a security service writes it or adds lines, change it there. A second file could replace the rules that are live.
- Keep every existing rule. The one exception is a block the owner agrees to lift.
- With no file, begin with these two lines. With a file that has no rules for `*`, add them to it. If the address returns a web page, serve a real text file there instead. The two lines already cover AI crawlers, so naming them is only needed to treat some differently:

```text
User-agent: *
Allow: /
```

- A crawler that has its own group ignores the `*` group. If you add a named group, repeat in it every `*` rule that should still apply to that crawler.
- Never list private or admin addresses that aren't in it already. The file is public, and it doesn't protect anything.
- Add a `Sitemap:` line with the sitemap's full https address, and only if that sitemap works.
- Content Signals go in this file, but the values are the owner's choice (below).
- If the file shuts out AI search crawlers, that is the `aiCrawlerAccess` finding. Put it in the same prompt, with the owner's yes, and leave the rules for training crawlers as they are.

**Sitemap** (`sitemap`)
- Turn on the one the platform or SEO plugin already makes, before building anything.
- If there's one at another address, the fix is a `Sitemap:` line in robots.txt with its full https address.
- In code, build it from the site's real pages, so it stays current. Only public pages that load normally and may be indexed.
- Dates only when they're real.

## Owner's choice

**Content Signals** (`contentSignals`), emerging. Ask for three answers, yes or no:
- `search`: may search engines list this site, with a link and a short excerpt? This covers ordinary search engines too, so a no can take the site out of them.
- `ai-input`: may AI use the content when it answers someone's question? A no asks AI assistants not to use the site in their answers.
- `ai-train`: may AI models be trained on it?

Write a signal only for the ones they answered. Say that these state a preference. They don't block anyone.

**Markdown for agents** (`markdownNegotiation`)
- The finding is about one page: the homepage, or the page that was scanned. If the platform can only do this for the whole site, ask the owner first.
- The same address returns Markdown when a visitor asks for `text/markdown`, and the normal page to everyone else.
- The Markdown says what the page says: same facts, nothing added for machines.
- A page marked noindex gets no Markdown version, unless the Markdown carries the same noindex in its response header.
- Send `Vary: Accept` on both versions and `Cache-Control: no-store` on the Markdown one. Some CDNs ignore `Vary`, and without this people can be shown the Markdown. After it's live, open the page in a normal browser to check.
- Some hosts have a switch for this. Before the owner uses one, check what else it publishes: some also announce a yes to AI training unless the site sends its own `Content-Signal` header. Get the three answers above first.
- If the host can't do it, leave it out.

**WebMCP** (`webMcp`), emerging
- Only for something the page in the finding already does, such as a search, booking or quote form.
- The simplest version labels the form that's there with `toolname` and `tooldescription`. The assistant fills the form in and the visitor presses the button.
- Never add `toolautosubmit` to a form that sends, books or buys something. It lets the assistant submit without the visitor checking.
- A tool added in a script is for actions with no form. It has to ask the visitor to confirm, in the page, before anything is sent, booked or bought.
- Don't remove a captcha, a consent box or a confirmation step. It must do nothing in browsers without support.

**Agent skill, catalog and Link header** (`agentSkills`, `ard`, `linkHeaders`). One set, done in this order:
1. One short skill for a real task on the site, such as finding the right service and requesting a quote. The file opens with a `name` and a `description`. It uses facts the owner confirmed, says what an agent must not do (submit the form, promise a price) without the customer's yes, and is listed in the skills index with its digest worked out from the exact file that's served.
2. A catalog that lists that skill, and anything else that really exists. Give each entry two to five example questions a customer might ask, because agent directories search on those.
3. A Link header on the homepage that points to the catalog.

Tell the owner that agents may follow what they publish here, so they should read it first, and that few assistants look for these files yet.

A Link header on its own (`linkHeaders`) needs something real to point to. Don't point it at a file that doesn't exist.

## Only with the service

Leave these out unless the owner has said they have the service. When they do, ask for its address and documentation, and describe only what it does today. If a check can only pass by publishing something untrue, leave it failing and say why.

| Check | Needs | Then |
| --- | --- | --- |
| `apiCatalog` | A public API | List each API with its real address and documentation. Serve it as `application/linkset+json` |
| `oauthDiscovery` | Sign-in for other software, run on this site's own address | Publish the sign-in service's own metadata, with an issuer that matches the address it's served from. If the sign-in runs on another domain, the file belongs there. Don't copy it here, and say this check will keep failing |
| `oauthProtectedResource` | An API or MCP server behind that sign-in | Name the exact address of the API or server as the resource, and the real sign-in service, and publish the file on that address's own host. This check passes only when that is the site's own root address. If it isn't, don't change a working value to pass |
| `authMd` | A way for agents to register | Document the real registration steps. If agents can't register yet, there is nothing to publish. If the site has auth.md and is adding OAuth metadata, the `agent_auth` details go in at the same time |
| `mcpServerCard` | An MCP server | Use a name in reverse-domain form, such as `com.example/bookings`, a description of up to 100 characters, and the server's real version and address. List the card in the site's `ai-catalog` file under `/.well-known/`, at the exact address `explain_check` gives. That's where assistants look |
| `a2aAgentCard` | The business's own AI agent, open to other agents | Describe what it can do and its real address |
| `dnsAid` | An agent or MCP server, and access to the domain's DNS | DNS changes can take the site or email down. The person who manages the domain adds the record; a coding agent doesn't |

All of these files are public. Never put anything private in them, such as an access token or a private key.
