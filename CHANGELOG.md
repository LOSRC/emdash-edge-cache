# Changelog

Every change a deploy tool should be able to require bumps the version (see "Releasing" in the
README). Sites pin a commit; the version is what a tool compares.

## 0.1.5

- `createGateway` takes an optional second argument, `{ preCache }`: a hook that sees each request
  before the cache, as it came in (tracking parameters still on), with the Worker's `env` and
  `ctx`. It returns a `Response` to serve (a `www` to apex redirect, say) or nothing to let the
  request through to `Site`. A response it returns is served as it is: the gateway is uncached, so
  it is never stored, and `Site` is not asked. Exports `GatewayOptions`, `PreCacheHook` and
  `PreCacheResult` types from `/worker`. A site that passes no options behaves exactly as before.

## 0.1.4

- Supports EmDash 1.7.x: the `emdash` peer range is now `>=1.2.0 <1.8.0`. No behaviour changes.
  Checked against 1.7.0's Cloudflare entry, cache tags and image endpoint:
  - `createScheduledHandler()` with no options, which `Site` is given, still purges through the
    configured cache provider (`invalidateContentTags`, unchanged from 1.6.0). The new
    `EmDashWorker` default entrypoint and `invalidateViaDefaultEntrypoint` (#5152) are for sites
    whose default export is EmDash's own Worker; a site behind this package's gateway keeps
    passing EmDash's `scheduled` to `Site`, as before.
  - The menu and settings tags (`cache/chrome-tags.ts`) and the media tag are unchanged.
  - 1.7.0's `/_image` changes are for Node (`@astrojs/node`); the Cloudflare image endpoint is
    not what the middleware relies on, and it still switches the cache off on `/_image` and
    `/_emdash`.
  - 1.7.0 keeps a route's `Cache-Control` off non-HTML responses rendered for an editor (#5091);
    the middleware already treats an editor's render as private.

## 0.1.3

- Supports EmDash 1.6.x: the `emdash` peer range is now `>=1.2.0 <1.7.0`. No behaviour changes.
  Checked against 1.6.0's own image endpoint, media caching and scheduled handler:
  - The year-long route-cache entries 1.6.0 gives media (`/_image` and
    `/_emdash/api/media/file/*`, tagged `emdash:media:<key>`) are still cancelled by the
    middleware. `Site` still gives a 200 `/_image` an hour at the edge, untagged. Taking 1.6.0's
    year is a separate decision.
  - The `/_image` 301 to the canonical query goes out `private, no-store`, edge `no-store`, and
    its target (with tracking parameters put back) resolves to a 200.
  - A 404 with a cache hint (a 60-second rule or `getEmDashEntry`'s collection tag) stays uncached.
  - `runScheduled` awaits the cron's wait for upcoming scheduled content (up to 70 s in 1.6.0), so
    a cron invocation can last that long.
- The middleware tests cover a route that sets its own hint after the middleware switched the
  cache off.

## 0.1.2

- `Site` marks a 200 with no edge header `no-store`. With the cache provider configured every
  rendered route has one, so this is a site without the provider: it is now not cached at all,
  rather than leaving its never-cached and private pages to Workers Cache's own rules.
  Static files and prerendered pages served through the Worker (only with `run_worker_first`)
  also have no edge header, so they too are no longer kept by Workers Cache.

## 0.1.1

- A `/_image` 304 is no longer kept at the edge: only a 200 gets the hour, anything else is
  `no-store`. What Workers Cache does with a body-less 304 on a key it has not stored is not
  documented.
- The README's `allowBuilds` key is the one pnpm 11.28.4 accepts.
- CI runs typecheck, tests and build on pull requests and main.

## 0.1.0

- First release: gateway, `Site` entrypoint, outer middleware, route rules, page cache.
