# AI search foundations fixes

What to change for each check. The pass criteria and official sources come from `explain_check`, so they aren't repeated here.

"The page" below is the page the finding is about: the homepage, or the one page that was scanned when the finding is marked "This page".

## What hides the site

**noindex** (`indexable`)
- Ask first whether it's on purpose. A site that isn't finished may be hidden deliberately, and so may a single page, such as a cart, a thank-you page or an account page. If it's on purpose, leave it and say that the finding is expected.
- It can sit in the page, in a response header or in a platform or SEO plugin setting. Find which one sets it.
- Lift it only for that page on the live site. If the same setting also hides other pages or a test site, list those for the owner and change nothing until they answer.
- If robots.txt blocks the page as well, both have to change before search engines can read it.

**Text that needs JavaScript** (`contentWithoutJs`)
- The finding counts words and says whether the page has scripts. With no scripts, JavaScript is unlikely to be the reason. Either way, first compare it with what people see in a browser. If the page shows the same few words, it's simply short: rendering won't help, and the owner has to supply more real text. Don't write filler to reach a number.
- If people see more, the page's real text has to be in the HTML the server sends. In most frameworks that means rendering the page on the server or at build time.
- Never add a hidden copy of the text for crawlers. It must be the same page people see.
- This can be a big change. Say so, and suggest starting with this one page.

**Blocked AI crawlers** (`aiCrawlerAccess`)
- The finding says which crawlers are turned away, and whether robots.txt or the server does it. Ask whether it's on purpose.
- **By robots.txt:** if a group aimed at those crawlers blocks them, take their `User-agent` lines out of it, and remove the group if no crawler is left in it. A leftover `User-agent` line joins the group below it. If the file then has no `*` group, add one with `Allow: /`. If the `*` group blocks everyone, give the AI search and assistant crawlers their own group. A crawler with its own group ignores the `*` group, so repeat in it every `*` rule that should still apply, such as the ones for cart and account pages. Rules for training crawlers are a separate choice, so leave them as they are.
- **By the server:** it's usually a firewall, a bot setting at the host or a security plugin. The person who runs it allows these crawlers by name together with the addresses the operator publishes, not by name alone, because anyone can fake a name. A provider's verified-bot setting may not include every crawler. Keep the rest of the bot protection on.
- The scan tests crawler names from its own servers, so a real crawler may be treated differently. It tests ChatGPT's and Perplexity's this way. For Claude's it reads only robots.txt. Say that when you report the result.

**HTTPS** (`https`)
- The host turns on the certificate. Then every plain HTTP address sends visitors to the secure one with a permanent (301) redirect. If the certificate is already there, only the redirect is missing.
- Use the host's or CDN's own setting for the redirect. A redirect written in code can loop behind a CDN and take the site down.
- Check first that the https address loads. Afterwards, check that neither address loops and that nothing on the page still loads over http.

## What machines read

All of this has to be in the HTML the server sends, not added later by a script.

If pages share one layout, a homepage title, description or canonical address must not end up on the other pages. Each page keeps or names its own.

**Business markup** (`structuredData`, `entitySchema`): follow [business-block.md](business-block.md). It goes on the homepage only, so it never fixes a `structuredData` finding marked "This page". If the finding mentions invalid JSON, repair that block instead of adding one, and have the owner confirm the facts in it, because a repair makes them public again.

**Title and description** (`titleAndDescription`)
- Write one title and one description from what the page says. For the homepage, that is what the business is, what it does and where. For another page, it is what that page is about, and the title differs from the homepage's. If only one of the two is missing, leave the other alone. Offer them to the owner to edit. Use only the wording they pick.
- About 60 characters for the title and 155 for the description is a common guide. Search engines cut longer ones to fit the screen.
- No claims the page doesn't make, such as "best" or "trusted".

**Canonical address** (`canonical`)
- The page names its own address, with the same https and www form the site redirects to. If it names another page on the same site, ask whether this page is a copy of that one. If it is, the address is right: leave it and say that the finding is expected. If it isn't, for example because every page names the homepage, it needs its own. If it names another site, ask whether the business moved before changing it.

**Headings** (`headingStructure`)
- One main heading that says what the page is about, section headings under it and no skipped steps down.
- Change the level, not the words or the look. If a heading was picked for its size, keep the size with styling.
- If the page has no section headings to use, new ones need wording the owner picks.
- Tell the coding agent which step is skipped, such as "an h2 followed directly by an h4 in the main content", and let it read the page itself.

**Language** (`language`)
- Set the page's language on the `html` element, to the language the page is written in.

**Slow response** (`responseTime`)
- One measurement can be a bad moment. Scan again after 10 minutes before asking for work.
- If it's still slow, the usual cause is a page built from scratch on every visit. Page caching at the host or platform comes first. It's for public pages only, never cart, checkout, account or signed-in pages.
