# Hooks

This document explains the main hooks exposed or relied on by ReactWP and where they fit into the framework.

## Overview

ReactWP exposes a small set of custom framework hooks and also relies on a few important native WordPress and ACF hooks.

The custom hooks are the main public extension points when you want to:

- change global frontend config
- register critical assets
- allow custom REST routes
- modify server-rendered SEO tags

## Main files

The hooks documented here are mainly defined or consumed in:

- `src/mu-plugins/plugins/reactwp/template/init.php`
- `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`
- `src/themes/reactwp/template/functions.php`
- `src/plugins/reactwp-seo/template/init.php`
- `src/plugins/reactwp-seo/template/inc/render.php`

## Custom ReactWP hooks

The main custom ReactWP hooks currently exposed are:

- `rwp_system`
- `rwp_critical_fonts`
- `rwp_critical_medias`
- `rwp_allowed_rest_routes`
- `rwp_wp_head`

## `rwp_system`

This filter lets you modify the frontend `SYSTEM` object before it is localized to JavaScript.

It is applied in:

- `src/mu-plugins/plugins/reactwp/template/init.php`

The default values currently include:

- `public`
- `baseUrl`
- `homeUrl`
- `adminUrl`
- `ajaxUrl`
- `restUrl`

Example:

```php
add_filter('rwp_system', function($system){

    $system['myCustomValue'] = 'hello';

    return $system;

});
```

## `rwp_critical_fonts`

This filter lets you declare critical font groups for the frontend loader.

It is applied when building:

- `CRITICAL_ASSETS.fonts`

Typical use:

```php
add_filter('rwp_critical_fonts', function($fonts){

    $fonts['home'][] = 'normal 400 1rem "My Font Family"';

    return $fonts;

});
```

For more detail, see:

- [`ASSETS`](https://github.com/studiochampgauche/ReactWP/wiki/Assets)
- [`LOADER`](https://github.com/studiochampgauche/ReactWP/wiki/Loader)

## `rwp_critical_medias`

This filter lets you declare critical media groups for the frontend loader.

It is applied when building:

- `CRITICAL_ASSETS.medias`

Typical use:

```php
add_filter('rwp_critical_medias', function($medias){

    $medias['home'][] = [
        'type' => 'image',
        'src' => '/wp-content/uploads/hero.jpg',
        'target' => '#hero .inner-img .img'
    ];

    return $medias;

});
```

For more detail, see:

- [`ASSETS`](https://github.com/studiochampgauche/ReactWP/wiki/Assets)
- [`LOADER`](https://github.com/studiochampgauche/ReactWP/wiki/Loader)

## `rwp_allowed_rest_routes`

This filter lets you allow specific REST routes when ReactWP restricts API access.

It is used in:

- `src/mu-plugins/plugins/reactwp/template/init.php`

and extended in:

- `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`

ReactWP currently adds:

- `/reactwp/v1/route`

Example:

```php
add_filter('rwp_allowed_rest_routes', function($routes){

    $routes[] = '/my-plugin/v1/data';

    return $routes;

});
```

This hook is especially important if you add custom REST endpoints that need to stay accessible in a project using ReactWP's REST restrictions.

## `rwp_wp_head`

This filter lets you modify the associative array of server-rendered head tags before they are printed.

It is applied in:

- `src/plugins/reactwp-seo/template/inc/render.php`

The ReactWP SEO plugin itself uses this filter to register its default tags.

You can use it to:

- add a new tag
- replace an existing tag
- remove a tag with `unset(...)`

Example:

```php
add_filter('rwp_wp_head', function($wp_heads){

    $wp_heads['custom_meta'] = '<meta name="my-meta" content="hello">';

    unset($wp_heads['favicon']);

    return $wp_heads;

});
```

For more detail, see:

- [`SEO`](https://github.com/studiochampgauche/ReactWP/wiki/SEO)

## Important native hooks used by ReactWP

ReactWP also relies on several WordPress and ACF hooks that are useful to know when extending the framework.

These are not custom ReactWP hooks, but they are part of the framework's behavior.

## `wp_robots`

Used by the SEO plugin to define indexing behavior.

This is the right place to extend robots directives in your project.

Example:

```php
add_filter('wp_robots', function($robots){

    $robots['max-snippet'] = 'large';

    return $robots;

});
```

## `rest_authentication_errors`

Used by ReactWP to restrict REST access unless the requested route is allowed.

This is one of the key places where ReactWP controls REST policy.

## `acf/format_value`

Used by ReactWP to apply field replacements to ACF values in PHP.

## `acf/settings/rest_api_format`

Used by ReactWP to force standard ACF REST formatting.

## `acf/rest/format_value_for_rest`

Used by ReactWP to apply field replacements to ACF values returned through REST.

## Best practices

### Prefer custom ReactWP hooks when they exist

If ReactWP already exposes a dedicated hook such as `rwp_wp_head` or `rwp_critical_medias`, use that before editing framework internals directly.

### Keep hook usage focused

A hook should usually solve one extension need clearly instead of becoming a place for unrelated business logic.

### Document project-level hook usage

If a project relies heavily on a few custom filter implementations, it is worth documenting them for future maintainers.

## Summary

The main custom ReactWP hooks are:

- `rwp_system`
- `rwp_critical_fonts`
- `rwp_critical_medias`
- `rwp_allowed_rest_routes`
- `rwp_wp_head`

These are the main framework extension points for frontend config, assets, REST access, and server-side SEO tag output.
