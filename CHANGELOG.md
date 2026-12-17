# Changelog

Every change a deploy tool should be able to require bumps the version (see "Releasing" in the
README). Sites pin a commit; the version is what a tool compares.

## 0.1.7

- Supports Astro 7.5.x: the `astro` peer range is now `>=7.3.5 <7.6.0`. No behaviour changes.
  The `@astrojs/cloudflare` range stays `>=14.3.3 <14.5.0`: it already takes 14.4.11, the newest
  14.x, and 15.0 needs its own check. Checked by comparing the published builds of Astro 7.4.14
  with 7.5.2 (and `@astrojs/runtime` 0.1.3 with 0.1.4), and `@astrojs/cloudflare` 14.4.6 with
  14.4.11:
  - Astro's route cache (`core/cache`: the seeded rule, `cache.set(false)`, the hints and when the
    provider writes its headers) is unchanged apart from the in-memory provider, which now runs
    one background revalidation per key. Cloudflare sites use the adapter's provider, not that one.
  - The adapter's cache provider and the `Cloudflare-CDN-Cache-Control` it writes are unchanged
    from 14.4.6 to 14.4.11. Its changes are a dev-only route match, the prerender preview's
    `CLOUDFLARE_ENV` and the remote-image allow-list check.
  - Middleware order and the context the middleware reads (`url`, `cookies`, `cache`, `locals`)
    are unchanged.
  - Astro's own image endpoint now answers a remote image it cannot fetch with a 403, 404 or 502
    instead of its old error. The package already gives any non-200 from `/_image` no edge
    lifetime.
  - The server-island route prefix is configurable in 7.5 (`serverIslands.routePrefix`); the
    default is still `/_server-islands/`. The package has no rule of its own for islands: the
    default rules (`/` and `/[slug]`) never match them, since the prefix has at least one segment
    before the island's name. A site rule written under a custom prefix would cache them.
  - The manifest is portable in 7.5: its directories and module keys are relative and resolved
    from `import.meta.url`, with a fallback for workerd. It touches nothing the package reads, and
    the route-cache config passes through it unchanged, but it is the 7.5 change most likely to
    affect a site's Worker build, so a site's after-deploy checks are the real test.
  - The rest of 7.5 (content storage, incremental builds, CSP hashes for renderer scripts, error
    page streaming) does not touch what the package relies on.
  - Not run: no site has been built on Astro 7.5 with this package yet. The package's own tests
    don't import Astro, so they pass on any version.

## 0.1.6

- Supports EmDash 1.8.x: the `emdash` peer range is now `>=1.2.0 <1.9.0`. No behaviour changes.
  Checked against 1.8.0's middleware, cache tags, Cloudflare entry and image endpoint:
  - 1.8.0 adds a response baseline (#5371): a signed-in response, or one that sets an EmDash auth
    or session cookie, goes out `private, no-store` without shared-cache headers, and EmDash's
    route-cache opt-out (unchanged from 1.7.1) now catches the cookie-setting ones through that
    header too. The package's middleware is registered outside EmDash's, so it runs after the
    baseline and nothing rewrites what it sets. It stays stricter in one place: EmDash leaves a
    signed-in `/_image` public, as the same for every viewer, and the package still marks it
    private.
  - The `__Host-` cookie names (#5371) don't reach the middleware: it knows a signed-in visitor by
    `locals.user`, and the one cookie it reads by name, `emdash-edit-mode`, is not renamed. The
    `_preview` and `_edit` parameters are unchanged.
  - A Redirects row's destination now keeps the request's query string when it has none of its
    own. The gateway strips tracking parameters before `Site` and puts them back on the redirect
    without doubling them, so `/old?page=2&utm_source=x` lands on `/new?page=2&utm_source=x`
    (before, `/new?utm_source=x`). Redirects are still never cached.
  - The menu and settings tags (`cache/chrome-tags.ts`) and the media tag are unchanged. Purges
    on the request path now go in batches of 100 tags (#5473); the cron's purge is unchanged.
  - `@emdash-cms/cloudflare`'s Worker entry, `createScheduledHandler()` and its cache provider are
    unchanged from 1.7.1.
  - `/_image` (#5480): `@emdash-cms/cloudflare` now treats `@astrojs/cloudflare/image-service-binding`
    as the stock service, so a site on it gets the canonical-query 301, which the package has
    handled since 0.1.3. The middleware still switches the cache off on `/_image` and `/_emdash`.
  - 1.8.0's manual invalidation (`emdash cache invalidate`, #5473) purges through the request's
    cache provider inside `Site`, like an editor's publish.
  - Not covered: 1.8.0 is built against Astro 7.5 and `@astrojs/cloudflare` 15, both outside this
    package's ranges. EmDash itself still accepts the older ones, so a site can take 1.8.0 on
    Astro 7.3 to 7.4 and the adapter 14.3 to 14.4, as Cradle's sites do; moving to Astro 7.5 or
    the adapter 15 needs its own check and widening.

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
