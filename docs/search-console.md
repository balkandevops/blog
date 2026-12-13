# Google Search Console

The site already serves a sitemap and robots.txt (Hugo builds both):

- https://www.balkandevops.com/sitemap.xml
- https://www.balkandevops.com/robots.txt

## One time setup

1. Open https://search.google.com/search-console and sign in with your Google account.
2. Add property, pick **Domain**, enter `balkandevops.com` (covers www and the bare domain).
3. Google shows a TXT record. Add it in Cloudflare: DNS, Records, Add record, type TXT, name `@`, paste the value. Proxy setting doesn't apply to TXT.
4. Back in Search Console press Verify. DNS can take a few minutes.
5. Sitemaps, enter `sitemap.xml`, Submit.
6. URL inspection, paste `https://www.balkandevops.com/`, Request indexing. Do the same for /about/ and each post.

If you'd rather use the HTML tag method (URL prefix property), put the token in `config/_default/params.toml` under `[verification]` as `google = "TOKEN"` and redeploy.

## Bing

https://www.bing.com/webmasters can import the property from Search Console in one click.

## dev.to cross posts

When a post is cross posted, set `canonical_url` on dev.to to the blog URL so Google ranks the blog copy, not the dev.to copy.
