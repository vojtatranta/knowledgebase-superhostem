# Finish the knowledge base host migration

The content changes in this repository do not implement an HTTP redirect.
GitHub Pages serves the old hostname and cannot configure per-host HTTP 301/308
responses through HTML or a `_redirects` file.

## Dependency: move the main site's upstream first

The sibling `superhostem` application's
`app/knowledge-base/[[...path]]/route.ts` fetches from
`https://knowledgebase.superhostem.cz/knowledge-base/…`.
Redirecting that host to www before changing the proxy creates a fetch loop.

1. Publish the same `_site` artifact on a separate origin hostname that will
   continue serving files with HTTP 200. Keep that origin out of the sitemap and
   retain the existing www canonical URLs in its HTML.
2. Change `UPSTREAM_ORIGIN` in the main application's route to that origin.
   Deploy and verify Czech, English, Vietnamese, CSS, images, and embedded pages.
3. Route the old hostname through a host capable of permanent HTTP redirects.
   Preserve paths and query strings. Keep the redirect for at least a year.

## Redirect rules

Apply in this order, only on `knowledgebase.superhostem.cz`:

| Old path | HTTP 301 destination |
| --- | --- |
| `/`, `/index.html` | `https://www.superhostem.cz/knowledge-base/html/index.html` |
| `/html/<rest>` | `https://www.superhostem.cz/knowledge-base/html/<rest>` |
| `/knowledge-base/<rest>` | `https://www.superhostem.cz/knowledge-base/<rest>` |

Preserve language paths (`en/`, `vn/`) and query parameters. Do not send all
articles to the homepage or redirect missing articles to unrelated content.

## Deployment verification

For the guide and its EN/VI versions, request the old URL without following
redirects: expect 301 and the exact corresponding www Location. Follow redirects:
expect the final page to return 200, without a loop, with one www canonical and
reciprocal cs/en/vi/x-default annotations. Verify that the main proxy still returns
HTML and assets rather than an error page. Run `python3 scripts/audit-seo.py`
after deployment.

Submit the canonical sitemap in Search Console, inspect old and new article URLs,
and compare Google's selected canonical and indexing status. Repository checks
cannot establish Google's selected canonical or prove a ranking recovery.
