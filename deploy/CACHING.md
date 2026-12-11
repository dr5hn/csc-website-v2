# Public website caching

`nginx.conf` serves the exported website. `cloudflare-cache-rule.json` is the
matching rule in zone `2b351b00eb151e8b47c42bc4f12c0e4f`, cache ruleset
`7ee750e0c5cf4caa816e77757475595e`. It applies only to the listed public page
URLs on `countrystatecity.in`, for GET/HEAD without a query or Authorization
header. Add a newly published page to that list when it should be cached.
The existing export-tool bypass rules stay in place.

HTML uses a 60-second freshness lifetime in browsers and Cloudflare. Cloudflare
may serve a stale copy during background revalidation for five minutes, or
when the origin fails for up to one day. The Cloudflare rule respects these
origin headers; it does not force private or non-cacheable responses into cache.
Errors from 400 through 599 must not be cached. Hashed assets keep their existing
long cache lifetime.

Normal content deployments do not need a purge token: after 60 seconds, the next
request triggers revalidation. During revalidation it can receive the previous
page. Failed revalidation can keep the previous page available under the stale
limits above. A new deployment's assets must remain compatible with cached HTML;
the deployment workflow retains the previous release's hashed `_next` assets.

The website access log includes `rt`, `cf_peer`, and `cf_ray` to correlate an
origin response with a Cloudflare timeout. A 200 in that log alone does not prove
that the client received the response.

Nginx configuration is installed separately from content deployments. Compare
the live file before installing, retain a backup, run `nginx -t`, and use a
graceful reload. Check the origin's `Cloudflare-CDN-Cache-Control` header before
enabling the matching edge rule. Verify public MISS/HIT and post-expiry
revalidation, plus query, Authorization, unknown-page and other-host exclusions.
To roll back, disable only `csc_public_static_html`, restore the saved nginx
configuration, test it, and reload. Existing cached HTML expires after one minute.

References: [CDN cache headers](https://developers.cloudflare.com/cache/concepts/cdn-cache-control/)
and [origin cache control](https://developers.cloudflare.com/cache/concepts/cache-control/).
