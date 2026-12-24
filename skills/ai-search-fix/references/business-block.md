# The basic business block

One small block of structured data on the homepage that says who the business is. It's a starting point that can be extended later, not a full description of the business.

## 1. Collect the facts

Use only what a visitor can see on the homepage. The scan doesn't return contact details, so read the homepage yourself if you can open web pages. If you can't, ask the owner to paste the name, address and phone number as the homepage shows them.

| Fact | Take it from |
| --- | --- |
| Name | The business name as the homepage shows it |
| Homepage address | The site's own https address |
| Phone | Visible text or a call link |
| Street address | Visible text |
| Country | The address, if it makes the country plain, marked as your reading. Otherwise the owner. It gives the phone number its country code and the address its two-letter country |
| Profile links | Links on the homepage to the business's own pages on Google, Facebook, Instagram, LinkedIn, Yelp and similar. Use the link itself. Never build one from a name or handle |

Nothing else goes in: no opening hours, services, areas served, prices, founding date, reviews or star ratings, even when the page shows them.

## 2. Ask the owner to confirm

Show the facts as a list, each with where on the homepage you saw it. Show profile links as full addresses. If you worked something out, such as a region or postal code, mark it as your reading. Then ask:

- Is each one right, and is the phone number your permanent one, not one from an ad or a call-tracking service?
- Which country are you in, if the list doesn't already show it?
- Do customers come to this address, do you go to them, or are you mainly an online shop?
- If customers don't come to it: do you want the street address in the markup? It may be a home address.

If the homepage shows two different values, show both and ask which is right. If the owner says they are two real locations, use `Organization` with no street address, and with a phone number only if it covers both. Leave any markup for the locations alone, and say that marking up each location is a separate job.

If a fact the owner gives isn't visible on the homepage, leave it out and say it can go in once the page shows it. Country is the exception.

**Stop here until they answer.** Their yes covers the facts they saw and nothing added later. If only one optional fact is still open, such as the phone number, leave it out and say so. A bare "yes" doesn't answer the address questions, so ask those again. If they ask for a blank template, give one with every value plainly marked as missing.

## 3. Choose the type

Use the first that fits:

- `Organization` when there is more than one location.
- `LocalBusiness` when customers come to the business or it goes to them, and the block has a confirmed street address. Google requires an address for this type.
- `OnlineStore` when the owner says the business is mainly an online shop.
- `Organization` for everything else, including a local business that keeps its address out. It isn't wrong for one, and the label below stays the same if the address is added later.

If the type is `LocalBusiness` and the homepage makes a narrower one plain, such as Bakery or Plumber, offer that one. Use it only if the owner agrees and it's a real schema.org type. Write it on its own, `"@type": "Bakery"`, spelled exactly as schema.org does. The scan counts every schema.org type under `LocalBusiness`.

## 4. Label it

The block's `@id` is the site's root address followed by `#business`: `https://example.com/#business`. Use the address the site settles on, with or without www, and keep the slash before the `#`. If the homepage is at an address such as /en/, the label still uses the root, and it's the same in every language.

The label stays the same whatever the type is, so a later change can add to this block or narrow its type without creating a second business.

## 5. Write it

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "@id": "https://example.com/#business",
  "name": "Example Bakery",
  "url": "https://example.com/",
  "telephone": "+1-217-555-0100",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "1 Example Street",
    "addressLocality": "Springfield",
    "addressRegion": "IL",
    "postalCode": "62701",
    "addressCountry": "US"
  },
  "sameAs": ["https://www.facebook.com/examplebakery"]
}
</script>
```

Leave out any line with no confirmed fact, and never leave a placeholder in a finished block. Each fact is plain text on one line, and any `<` in it is written as `\u003c`. Check that the finished block is valid JSON before you give it to the owner.

If the homepage links to no profiles, the block still helps, but the business identity check will keep failing because it looks for at least one. Say so, and leave profile links out of the prompt's "Done when". The owner can add links to their real profiles to the homepage first.

## 6. Add these to the prompt's rules

- Look for business markup that's already there: in the page, in the shared layout and in anything a platform or SEO plugin adds.
- If there's already a block about this business, add the missing confirmed facts to that block, where it's produced. If it disagrees with a confirmed fact, correct that value and report it. Keep its type and its `@id`. If its type isn't one of schema.org's `Organization` or `LocalBusiness` types, the identity check doesn't count it, so add `LocalBusiness` or `Organization` beside it, whichever fits the choice in section 3. If it has no `@id`, add the one above. If its `@id` is only a fragment such as `#business`, write out the full address and update anything that refers to it. Don't add a second block. If that block comes from a layout shared by every page, change it there.
- If the business is described only in microdata or RDFa, only inside another item such as a WebSite's publisher, or only by a script that runs later, report it and don't add a block beside it. (Tell the owner that the identity check reads only a JSON-LD item of its own in the server's HTML: a separate block, or an entry in an `@graph` list, which can stay where it is. With their yes, the prompt moves the markup into one, keeps any other details it had, and leaves only a reference to its `@id` in the old place.)
- If the owner has more than one location, a block for one location isn't the business block. Leave it as it is.
- If several blocks describe the business, add to the one that has the address. If it isn't clear which one that is, change nothing and report them.
- Put the block in the HTML the server sends for the homepage, not in a script that runs later.
- If the page builds the block from data, escape `<` as `\u003c`.
