# REST API

This document explains how ReactWP uses the WordPress REST API, how access is restricted, and how the current route endpoint works.

## Overview

ReactWP uses the REST API mainly to support client-side navigation.

The most important current endpoint is:

- `/reactwp/v1/route`

This endpoint lets the frontend resolve the next route payload without a full page reload.

At the same time, ReactWP applies its own REST access policy so only allowed routes remain accessible.

## Main files

The main REST-related files are:

- `src/mu-plugins/plugins/reactwp/template/init.php`
- `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`

## REST access policy

ReactWP currently filters:

- `rest_authentication_errors`

to restrict REST access unless the requested route is explicitly allowed.

This logic lives in:

- `src/mu-plugins/plugins/reactwp/template/init.php`

The policy works like this:

1. ReactWP reads the allowed route list through `rwp_allowed_rest_routes`
2. it checks the current request URI
3. if the request matches an allowed route, access is allowed
4. otherwise a `403` error is returned

This makes `rwp_allowed_rest_routes` an important extension point.

## Allowing REST routes

ReactWP uses the filter:

- `rwp_allowed_rest_routes`

to decide which endpoints can remain accessible.

The current route endpoint adds:

- `/reactwp/v1/route`

Example:

```php
add_filter('rwp_allowed_rest_routes', function($routes){

    $routes[] = '/my-plugin/v1/data';

    return $routes;

});
```

If you add your own REST endpoint in a ReactWP project, this is usually one of the places you also need to update.

## Current route endpoint

The current route endpoint is registered in:

- `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`

It exposes:

- namespace: `reactwp/v1`
- route: `/route`
- method: `GET`

The current full URL shape is:

- `/wp-json/reactwp/v1/route?view=/some/path/`

## Request parameter

The endpoint currently expects:

- `view`

This value is sanitized, normalized, and converted into a site-relative path.

Example:

```txt
/about/
```

## Route resolution order

The current route resolver tries contexts in this order:

1. post / page / custom post type
2. author
3. taxonomy term

This logic currently lives in:

- `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`

## Post resolution

ReactWP first attempts to resolve the path into a post using:

```php
url_to_postid($url)
```

If an ID is found, the route is treated as a `WP_Post`.

## Author resolution

If no post is found, ReactWP then checks author paths such as:

- `/author/john/`

and tries to resolve the user by slug.

## Term resolution

If no author is found, ReactWP then checks public taxonomies.

It:

- loops through public taxonomies
- looks up a term by slug
- compares the resolved term path with the requested path

If the paths match, the route is treated as a term route.

## Route response shape

When a route is successfully resolved, the endpoint currently returns a payload like:

```js
{
    id: ...,
    type: ...,
    template: ...,
    pageName: ...,
    path: ...,
    seo: ...,
    mediaGroups: ...,
    data: ...
}
```

Typical fields include:

- `id`
- `type`
- `template`
- `pageName`
- `path`
- `seo`
- `mediaGroups`
- `data`

This matches the route contract used by the frontend.

## Template in REST

The current REST route payload includes:

- `template`

This is important because it keeps the runtime route payload closer to the boot payload shape.

## ACF and REST payload building

Once a route object is resolved, ReactWP reads matching ACF field groups and fields for that context.

It currently:

- filters inactive groups
- filters groups that are not `show_in_rest`
- reads fields with `rwp::field(...)`
- extracts `seo`
- extracts `media_groups`
- extracts `react_template`
- puts the remaining values into `data`

This allows the REST payload to act as the main structured route response for the frontend app.

## Response behavior

If no route can be resolved, the endpoint currently returns:

- `null` with a `404` response

This makes route failure explicit instead of silently returning a malformed payload.

## Relationship with the frontend

The frontend consumes this endpoint through:

- `RWPCache.json(...)`

This is used during page transitions to fetch the next route payload before the route switch completes.

That means this endpoint is a core part of:

- client-side navigation
- route transitions
- template switching
- route-aware SEO updates
- route-aware asset loading

## ACF REST formatting

ReactWP also configures ACF REST behavior through:

- `acf/settings/rest_api_format`
- `acf/rest/format_value_for_rest`

This matters because route payload content should stay consistent between PHP and REST flows.

ReactWP also applies field replacements during REST formatting.

## Best practices

### Keep boot and runtime payloads aligned

If a route field exists in the initial boot payload, it should usually also exist in the REST route payload.

### Be explicit when allowing new REST routes

If you create new endpoints, add them intentionally to `rwp_allowed_rest_routes`.

### Keep the route payload stable

The frontend route system becomes much easier to maintain when the response shape stays predictable.

## Summary

ReactWP uses the REST API mainly as a route payload layer for client-side navigation.

The current key points are:

- REST access is restricted unless routes are allowed
- `/reactwp/v1/route` is the main route endpoint
- routes are resolved in the order post, author, term
- the endpoint returns a structured route payload used by the React app
