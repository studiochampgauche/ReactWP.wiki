# SEO

This document explains how SEO works in ReactWP across both WordPress and the React application layer.

## Overview

ReactWP uses a hybrid SEO model.

That means:

- WordPress renders the initial SEO tags on first load
- React updates the main SEO tags during client-side navigation

This approach keeps the first render server-aware while still allowing the app to behave like a client-side routed experience after boot.

## Main files

The main SEO-related files are:

- `src/plugins/reactwp-seo/template/init.php`
- `src/plugins/reactwp-seo/template/inc/render.php`
- `src/themes/reactwp/js/inc/Metas.jsx`
- `src/themes/reactwp/template/functions.php`
- `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`

## SEO lifecycle

The SEO system works in two phases:

- initial server-rendered head output
- client-side meta updates after navigation

## First load

On first load:

1. WordPress resolves the current queried object
2. the SEO plugin computes title, description, OG data, robots behavior, and favicon
3. PHP outputs the SEO tags in the document head
4. React boots afterwards

This means the first render remains fully driven by WordPress context.

## Client-side navigation

After the app has booted:

1. route payloads carry a `seo` object
2. `CurrentRouteElement` passes SEO data into `Metas`
3. `Metas.jsx` updates the head with `react-helmet-async`

This allows client-side route changes to update the visible SEO tags in the DOM without a full page reload.

## PHP SEO plugin

The main PHP SEO logic lives in:

- `src/plugins/reactwp-seo/template/init.php`

The output layer lives in:

- `src/plugins/reactwp-seo/template/inc/render.php`

Together, these files currently handle:

- `wp_robots`
- `<title>`
- description
- Open Graph tags
- author profile tags
- article tags
- favicon output
- localization of the default `RWP_SEO` frontend object

## Server-rendered tags

The current PHP system can output tags such as:

- charset
- compatibility
- viewport
- title
- description
- `og:type`
- `og:url`
- `og:site_name`
- `og:title`
- `og:description`
- `og:image`
- profile tags for authors
- article tags for posts
- favicon

This makes the first page load SEO-aware before any client-side rendering is needed.

## Extending server-rendered tags

ReactWP exposes a filter called:

- `rwp_wp_head`

This is the main extension point for server-rendered head tags.

It receives an associative array of head entries before they are printed.

That means you can:

- change an existing tag
- add a new tag
- remove a tag with `unset(...)`

The filter is applied in:

- `src/plugins/reactwp-seo/template/inc/render.php`

Example:

```php
add_filter('rwp_wp_head', function($wp_heads){

    $wp_heads['custom_meta'] = '<meta name="my-meta" content="hello">';

    unset($wp_heads['favicon']);

    $wp_heads['description'] = '<meta name="description" content="Custom description">';

    return $wp_heads;

});
```

Because this array is keyed, it is easy to replace a specific tag without rebuilding the whole head system.

## SEO data sources

The SEO system currently resolves values from several places:

- route-specific ACF fields
- option-level fallback fields
- WordPress queried object context
- blog settings

This allows ReactWP to adapt SEO across:

- posts
- authors
- taxonomy terms
- search pages
- 404 pages

## Context-aware SEO

The PHP SEO plugin adjusts behavior based on the current WordPress context.

Examples:

- search results get a search-specific title
- 404 pages get a 404 title
- authors can output profile Open Graph data
- singular posts can output article metadata
- taxonomy pages can use term names

This is one of the reasons WordPress remains valuable in the architecture even though React handles the runtime application layer.

## Robots behavior

The PHP SEO plugin customizes robots behavior through:

- `wp_robots`

Current behavior includes:

- noindex for search results
- noindex for 404 pages
- noindex when the site is not public
- noindex when the context field `seo_do_not_index` is enabled

This logic applies differently depending on whether the context is:

- a post
- a user
- a taxonomy term

## Extending robots behavior

Because ReactWP uses WordPress' native `wp_robots` filter, you can extend or override the robots rules in your project.

Example:

```php
add_filter('wp_robots', function($robots){

    $robots['max-snippet'] = 'large';

    return $robots;

});
```

This is the right place to add project-specific robots behavior on top of the default ReactWP SEO logic.

## Route SEO payload

On the frontend, routes carry a `seo` object.

This payload is assembled from ACF data during:

- boot in `src/themes/reactwp/template/functions.php`
- runtime route fetches in `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`

The route payload typically exposes:

- route-specific title values
- route-specific description values
- OG image
- and a `pageName` fallback

This is the bridge between the PHP route layer and the React SEO layer.

## `RWP_SEO`

The client-side SEO system also relies on a global called:

- `RWP_SEO`

This object is localized in:

- `src/plugins/reactwp-seo/template/inc/render.php`

It provides site-level fallback values such as:

- blog name
- default description
- default OG image

`Metas.jsx` uses these fallbacks when the route-specific `seo` payload does not provide a value.

## Client-side head updates

Client-side SEO updates happen in:

- `src/themes/reactwp/js/inc/Metas.jsx`

This component currently:

- reads the current pathname and search params
- builds the client-side OG URL
- waits until the app is ready to own head management
- removes old SEO tags after route changes
- injects new tags through `Helmet`

## Why the client head is delayed

`Metas.jsx` intentionally does not inject client-side tags immediately on the first render.

Instead, it waits until client-side head ownership is ready.

This avoids fighting with the server-rendered head on the initial page load.

Once a client-side navigation happens, the component removes old SEO tags such as:

- `title`
- `meta[name="description"]`
- `meta[property^="og:"]`
- `meta[property^="article:"]`
- `meta[property^="profile:"]`

and then lets `Helmet` render the new values.

## Current client-side tags

The current React SEO layer renders:

- `<title>`
- `og:type`
- `og:url`
- `description`
- `og:title`
- `og:description`
- `og:image`

This is enough to keep route-visible head information aligned during client-side navigation.

## What stays PHP-driven

Some SEO behavior still belongs primarily to the PHP side.

Examples include:

- the first-render head output
- robots directives
- favicon output
- context-sensitive tags tied directly to WordPress query state

This is a normal and useful part of ReactWP's hybrid model.

## Fallback rules

The client-side layer currently uses fallback logic such as:

- route-specific SEO field if present
- otherwise route `pageName` plus site blog name
- otherwise global `RWP_SEO` defaults

This keeps the system relatively resilient even when a route has incomplete SEO data.

## Where to customize SEO

If you want to customize SEO behavior:

- change server-side rules in `src/plugins/reactwp-seo/template/init.php`
- change server-side head output through `rwp_wp_head`
- change robots behavior through `wp_robots`
- change route SEO payload assembly in `src/themes/reactwp/template/functions.php`
- change runtime route SEO payload assembly in `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`
- change client-side rendering in `src/themes/reactwp/js/inc/Metas.jsx`

## Best practices

### Keep boot and runtime SEO payloads aligned

If a route exposes a given SEO field on first load, it should ideally expose the same field during client-side navigation.

### Let PHP handle first-load truth

The initial render is the most important SEO-sensitive moment.

Use WordPress context to your advantage there.

### Use `rwp_wp_head` for server-side meta customization

If you need to add, replace, or remove head tags, prefer using the dedicated filter instead of editing the plugin output directly.

### Use `wp_robots` for robots directives

Robots behavior already goes through WordPress' native filter system, so extend it there.

### Let React handle route updates cleanly

Once the app owns the route, the client-side head should update predictably and only for the tags the route layer is responsible for.

### Keep fallback values strong

Good defaults make the system much more robust when individual routes have incomplete SEO content.

## Summary

ReactWP SEO is hybrid by design.

It works like this:

- PHP renders the first SEO head using WordPress context
- `rwp_wp_head` lets you modify the server-rendered head entries
- `wp_robots` lets you extend robots behavior
- route payloads carry SEO data into the frontend
- React updates the main head tags during client-side navigation with `Metas.jsx`

In short:

- WordPress owns the initial SEO truth
- React keeps the head in sync after navigation
- route payloads bridge both layers
- `rwp_wp_head` and `wp_robots` are the main extension points on the PHP side
