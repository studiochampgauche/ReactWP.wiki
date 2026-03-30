# Recipes

This document contains small practical examples for common ReactWP tasks.

## Overview

The goal of this page is to show quick snippets you can reuse when working with ReactWP.

These recipes are intentionally short and focused.

## Add a custom server-rendered meta tag

Use `rwp_wp_head`:

```php
add_filter('rwp_wp_head', function($wp_heads){

    $wp_heads['custom_meta'] = '<meta name="my-meta" content="hello">';

    return $wp_heads;

});
```

## Remove a server-rendered head tag

```php
add_filter('rwp_wp_head', function($wp_heads){

    unset($wp_heads['favicon']);

    return $wp_heads;

});
```

## Extend robots directives

Use `wp_robots`:

```php
add_filter('wp_robots', function($robots){

    $robots['max-snippet'] = 'large';

    return $robots;

});
```

## Add a custom frontend system value

Use `rwp_system`:

```php
add_filter('rwp_system', function($system){

    $system['apiVersion'] = 'v1';

    return $system;

});
```

## Declare a critical font group

```php
add_filter('rwp_critical_fonts', function($fonts){

    $fonts['home'][] = 'normal 400 1rem "My Font Family"';

    return $fonts;

});
```

## Declare a critical image

```php
add_filter('rwp_critical_medias', function($medias){

    $medias['home'][] = [
        'type' => 'image',
        'src' => '/wp-content/uploads/hero.jpg',
        'alt' => 'Hero image',
        'target' => '#hero .inner-img .img'
    ];

    return $medias;

});
```

## Declare a critical video

```php
add_filter('rwp_critical_medias', function($medias){

    $medias['home'][] = [
        'type' => 'video',
        'src' => '/wp-content/uploads/intro.mp4',
        'target' => '#hero .inner-video .video',
        'autoplay' => true,
        'muted' => true,
        'loop' => true
    ];

    return $medias;

});
```

## Allow a custom REST route

```php
add_filter('rwp_allowed_rest_routes', function($routes){

    $routes[] = '/my-plugin/v1/data';

    return $routes;

});
```

## Read a field from a post

```php
$title = rwp::field('page_title', $post_id);
```

## Read an option field

```php
$langs = rwp::field('langs', 'option');
```

## Add field replacements

```php
\ReactWP\Utils\Field::replace(
    ['{SITE_NAME}', '{Y}'],
    ['ReactWP', date('Y')]
);
```

## Query a custom post type

```php
$projects = rwp::cpt('project', [
    'posts_per_page' => 6
]);
```

## Query multiple post types

```php
$items = rwp::cpt(['post', 'page'], [
    'post_status' => ['publish', 'draft']
]);
```

## Render a menu

```php
echo rwp::menu('main_menu');
```

## Render a menu with mobile bars

```php
echo rwp::menu('main_menu', [
    'mobile_bars' => 3
]);
```

## Build a theme asset URL

```php
$script_url = rwp::source([
    'path' => '/assets/js/reactwp.min.js',
    'url' => true
]);
```

## Sanitize a request value

```php
$query = rwp::sanitize('text_field', [
    'value' => $_GET['q'] ?? ''
]);
```

## Escape a URL for output

```php
echo rwp::escape('url', $image_url);
```

## Register a custom loader animation

In `App.jsx`:

```js
Loader.setAnimation(({ gsap, done }) => {
    return gsap.to('#loader', {
        duration: 0.5,
        opacity: 0,
        onComplete: done
    });
});
```

## Register custom page transition animations

In `App.jsx`:

```js
PageTransitionAnimation
    .setLeave(({ gsap }) => {
        return gsap.to('#viewport', .25, {
            opacity: 0,
            pointerEvents: 'none'
        });
    })
    .setEnter(({ gsap }) => {
        return gsap.to('#viewport', .25, {
            opacity: 1,
            pointerEvents: 'initial'
        });
    });
```

## Add a new template

In `App.jsx`:

```js
const templates = {
    Default: lazy(() => import('./templates/Default')),
    Author: lazy(() => import('./templates/Author'))
};
```

Then make sure the route payload returns:

```js
template: 'Author'
```

## Summary

Use this page as a quick-reference layer when you already know the architecture and just want working patterns.

For deeper explanations, see:

- [`HOOKS`](https://github.com/studiochampgauche/ReactWP/wiki/Hooks)
- [`ROUTES`](https://github.com/studiochampgauche/ReactWP/wiki/Routes)
- [`LOADER`](https://github.com/studiochampgauche/ReactWP/wiki/Loader)
- [`PAGE-TRANSITIONS`](https://github.com/studiochampgauche/ReactWP/wiki/Page-Transitions)
- [`PHP-API`](https://github.com/studiochampgauche/ReactWP/wiki/PHP-API)
- [`SEO`](https://github.com/studiochampgauche/ReactWP/wiki/SEO)
