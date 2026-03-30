# Cache

This document explains how caching works in ReactWP, including route payload caching, media caching, memory reuse, pending request deduplication, and cache invalidation.

## Overview

ReactWP uses a dedicated cache layer called `RWPCache`.

It is responsible for caching:

- route payloads fetched through REST
- media files used by the loader

The goal is to make repeated navigations and asset reuse cheaper without forcing every system to deal with raw `fetch(...)` behavior directly.

In short, `RWPCache` is the shared runtime cache used by both routing and media loading.

## Main file

The main cache file is:

- `src/themes/reactwp/js/inc/Cache.js`

## Responsibilities

The cache layer has 5 main jobs:

- avoid repeated network requests for the same JSON route payloads
- avoid repeated network requests for the same media files
- reuse already in-flight requests instead of starting duplicates
- expose a small API for cache invalidation
- convert cached media responses into reusable blob URLs when needed

## Cache types

ReactWP currently uses 2 different cache categories:

- JSON cache
- media cache

Both are backed by:

- in-memory maps for fast runtime reuse
- the browser Cache Storage API for persistent response reuse

## Internal runtime maps

`RWPCache` currently stores:

- `mediaMemory`
- `mediaPending`
- `jsonMemory`
- `jsonPending`

Each map has a specific role.

### `mediaMemory`

Stores resolved media values already available in memory.

When `asBlob` is enabled, this value is usually a blob URL created with:

```js
URL.createObjectURL(...)
```

### `mediaPending`

Stores media promises that are currently loading.

This prevents ReactWP from fetching the same media file multiple times in parallel.

### `jsonMemory`

Stores already resolved JSON route payloads in memory.

This makes repeated route fetches during the same session very fast.

### `jsonPending`

Stores JSON promises that are currently loading.

Like `mediaPending`, this avoids duplicate in-flight requests.

## `RWPCache.media()`

The main media method is:

```js
RWPCache.media(url, {
    asBlob = true,
    useCache = true
} = {})
```

It returns a promise that resolves to either:

- a blob URL
- the original URL
- or `null` if no URL was provided

## Media flow

The media flow is:

1. return `null` if `url` is missing
2. return the original URL immediately if `asBlob` is `false`
3. return an in-memory value if `mediaMemory` already has the URL
4. return the existing promise if `mediaPending` already has the URL
5. otherwise start a new async load

If a new load starts, ReactWP:

- optionally checks Cache Storage first
- fetches the media if not already cached
- stores the response in Cache Storage if caching is enabled
- converts the response to a blob
- creates an object URL
- stores that object URL in `mediaMemory`
- resolves the promise with that blob URL

## `asBlob`

The `asBlob` option controls whether a media URL should be converted into a blob URL.

### `asBlob: true`

ReactWP:

- fetches the file
- converts it to a blob
- creates an object URL
- returns the blob URL

### `asBlob: false`

ReactWP skips blob conversion and simply returns the original URL.

This is useful when:

- blob URLs are not needed
- the original URL is preferred
- a caller wants to opt out of that behavior

## `useCache`

The `useCache` option controls whether Cache Storage should be used.

### `useCache: true`

ReactWP:

- checks the browser cache bucket first
- reuses a cached response if available
- fetches and stores it if missing

### `useCache: false`

ReactWP:

- skips Cache Storage lookup
- fetches directly from the network

This can be useful when a caller explicitly wants a fresh response.

## Media error handling

If a media fetch fails:

- ReactWP logs a warning
- the original URL is returned as a fallback

This means the media pipeline stays tolerant and does not completely break the page because of a single failed fetch.

## `RWPCache.json()`

The main JSON method is:

```js
RWPCache.json(url, {
    useCache = true
} = {})
```

It returns a promise that resolves to either:

- a parsed JSON object
- or `null` if the request fails

## JSON flow

The JSON flow is:

1. return `null` if `url` is missing
2. return the in-memory value if `jsonMemory` already has the URL
3. return the existing promise if `jsonPending` already has the URL
4. otherwise start a new async load

If a new load starts, ReactWP:

- optionally checks Cache Storage first
- fetches the JSON if missing
- stores the response in Cache Storage if caching is enabled
- parses the response with `response.json()`
- stores the parsed data in `jsonMemory`
- resolves the promise with that object

## JSON error handling

If a JSON fetch fails:

- ReactWP logs a warning
- the method resolves to `null`

This keeps the caller in control of how a missing route or failed request should be handled.

## Pending request deduplication

One of the most important parts of `RWPCache` is pending request reuse.

If multiple parts of the app ask for the same URL before the first request has finished:

- only one request is started
- the same promise is returned to all callers

This is true for:

- medias through `mediaPending`
- JSON through `jsonPending`

This helps avoid:

- duplicate network traffic
- duplicated parsing work
- inconsistent race conditions between callers

## Relationship with routes

Route transitions rely on:

```js
RWPCache.json(...)
```

This is used to fetch the next route payload during navigation.

Because of that, revisiting a route can be significantly cheaper if the payload is already in memory or Cache Storage.

This is especially useful for:

- repeated back-and-forth navigation
- quick route previews
- transition-heavy browsing sessions

## Relationship with the loader

The loader relies on:

```js
RWPCache.media(...)
```

This is used when critical images, videos, and audios are preloaded.

Because medias can be reused between routes or across repeated navigations, the cache helps reduce:

- repeated downloads
- transition delay
- unnecessary asset work

## Blob URL lifecycle

When a media response is converted into a blob, ReactWP creates an object URL.

That object URL lives in memory until it is revoked.

ReactWP exposes:

```js
RWPCache.revoke(url)
```

This method:

- looks up the cached blob URL for the original source URL
- revokes it with `URL.revokeObjectURL(...)`
- removes it from `mediaMemory`

This is useful when you explicitly want to release memory for a previously cached media resource.

## `RWPCache.delete()`

ReactWP also exposes:

```js
RWPCache.delete(url)
```

Its purpose is to invalidate one URL across the cache system.

It clears:

- media memory
- JSON memory
- pending maps
- matching entries in Cache Storage

Use this when one known URL should no longer be trusted.

## `RWPCache.clear()`

For full invalidation, ReactWP exposes:

```js
RWPCache.clear()
```

Its purpose is to clear all runtime cache state.

It:

- revokes all stored blob URLs
- clears all in-memory maps
- clears both media and JSON Cache Storage buckets

Use this when the entire cache should be reset.

## Cache Storage

ReactWP uses the browser Cache Storage API under the hood.

This means:

- the cache is browser-side
- it is separate from PHP object caching
- it survives beyond a single JavaScript execution context depending on browser behavior

In other words, ReactWP's cache is a frontend runtime cache, not a WordPress backend cache.

## Best practices

### Cache route payloads by default

Route payloads are a good fit for caching because they are reused often during client-side navigation.

### Use media caching for critical assets

The loader benefits most when medias are cached and reused across transitions.

### Invalidate intentionally

If content changes frequently and stale data becomes a concern, call `delete()` or `clear()` deliberately instead of disabling the cache system completely.

### Keep the cache layer generic

`RWPCache` should remain a generic utility for JSON and media reuse.

Business rules about when data should be considered stale should stay outside the cache implementation itself.

## Important notes

### `RWPCache` is a frontend cache

It does not replace:

- WordPress transients
- server caching
- CDN caching
- browser HTTP caching rules

It is an application-level runtime cache inside the React layer.

### Memory and Cache Storage are separate

An item can be:

- present in memory
- present in Cache Storage
- present in both
- or in neither

ReactWP uses both layers together for performance.

### Blob URLs are not the original URLs

When `asBlob` is enabled, the returned media value is no longer the original file URL.

It becomes a blob URL created in the browser.

### `useCache: false` does not disable in-memory behavior already in progress

If a request is already pending or already stored in memory, that result can still be reused.

The option mainly affects whether Cache Storage lookup and storage should be used for a fresh load.

## Summary

ReactWP's cache layer provides a shared runtime abstraction for both route payloads and medias.

It:

- caches JSON route payloads
- caches media responses
- reuses in-flight requests
- stores resolved values in memory
- optionally persists responses in Cache Storage
- exposes utilities to revoke, delete, and clear cache entries

In short:

- `RWPCache.json()` supports fast route transitions
- `RWPCache.media()` supports faster media reuse
- both help ReactWP behave more like an application than a set of isolated page loads
