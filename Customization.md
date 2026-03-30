# Customization

This document explains where and how ReactWP is meant to be customized, from animations and templates to route payloads, critical assets, and SEO behavior.

## Overview

ReactWP is designed to provide a structured foundation while still leaving room for project-specific behavior.

In practice, customization usually happens in 5 main areas:

- templates
- route payloads
- critical assets
- loader animation
- page transitions

Some customization also happens in:

- SEO behavior
- plugins and mu-plugins
- styling and media organization

## Main customization points

The most common customization files are:

- `src/themes/reactwp/js/App.jsx`
- `src/themes/reactwp/js/templates/`
- `src/themes/reactwp/js/inc/Loader.js`
- `src/themes/reactwp/js/inc/PageTransitionAnimation.js`
- `src/themes/reactwp/template/functions.php`
- `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`
- `src/plugins/reactwp-seo/template/init.php`

## Customize templates

Templates are one of the main extension points.

To customize the rendered page layer:

1. create a React template in `src/themes/reactwp/js/templates/`
2. register it in the `templates` map inside `App.jsx`
3. make sure the route payload returns the correct `template` value

Example:

```js
const templates = {
    Default: lazy(() => import('./templates/Default')),
    Author: lazy(() => import('./templates/Author')),
    Term: lazy(() => import('./templates/Term'))
};
```

For more detail, see:

- [`TEMPLATES`](https://github.com/studiochampgauche/ReactWP/wiki/Templates)

## Customize route payloads

Route payload customization usually happens in two places:

- initial boot payload in `src/themes/reactwp/template/functions.php`
- REST route payload in `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`

These files should stay as aligned as possible so boot and runtime route behavior remain consistent.

Typical route payload customization includes:

- adding or changing `template`
- exposing additional route fields
- adjusting `pageName`
- shaping `seo`
- shaping `mediaGroups`
- exposing more ACF data into `data`

For more detail, see:

- [`ROUTES`](https://github.com/studiochampgauche/ReactWP/wiki/Routes)

## Customize critical assets

Critical assets are declared in PHP and consumed by the loader at runtime.

The main hooks are:

- `rwp_critical_fonts`
- `rwp_critical_medias`

These are typically used in:

- `src/themes/reactwp/template/functions.php`

Example:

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

## Customize the loader animation

The initial loader animation can be overridden through:

- `Loader.setAnimation(factory)`

This is typically registered in:

- `src/themes/reactwp/js/App.jsx`

Example:

```js
Loader.setAnimation(({ gsap, ScrollTrigger, done }) => {
    return gsap.to('#loader', {
        duration: 0.5,
        opacity: 0,
        onStart: () => {
            ScrollTrigger?.refresh();
        },
        onComplete: done
    });
});
```

The factory can return:

- `gsap.to(...)`
- `gsap.from(...)`
- `gsap.fromTo(...)`
- `gsap.timeline(...)`

The important part is:

- call `done()` when the loader animation is actually finished

For more detail, see:

- [`LOADER.md`](https://github.com/studiochampgauche/ReactWP/wiki/Loader)

## Customize page transitions

Page transition animations are customized through:

- `PageTransitionAnimation.setLeave(factory)`
- `PageTransitionAnimation.setEnter(factory)`

This is also typically registered in:

- `src/themes/reactwp/js/App.jsx`

Example:

```js
PageTransitionAnimation
    .setLeave(({ gsap }) => {
        return gsap.to('#viewport', .3, {
            opacity: 0,
            pointerEvents: 'none'
        });
    })
    .setEnter(({ gsap }) => {
        return gsap.fromTo('#viewport',
            {
                opacity: 0
            },
            {
                opacity: 1,
                duration: .3,
                pointerEvents: 'initial'
            }
        );
    });
```

The factory should return a GSAP animation object because ReactWP attaches internal behavior through `eventCallback(...)`.

For more detail, see:

- [`PAGE-TRANSITIONS`](https://github.com/studiochampgauche/ReactWP/wiki/Page-Transitions)

## Customize SEO behavior

SEO is customized at two levels:

- PHP-generated head output
- React client-side meta updates

The main PHP logic lives in:

- `src/plugins/reactwp-seo/template/init.php`

The main React logic lives in:

- `src/themes/reactwp/js/inc/Metas.jsx`

Typical SEO customization includes:

- custom title rules
- custom description rules
- custom OG image rules
- noindex logic
- default option fallbacks

For more detail, see:

- [`SEO`](https://github.com/studiochampgauche/ReactWP/wiki/SEO)

## Customize styles and media placeholders

Visual structure is often project-specific.

That usually means customizing:

- SCSS files in `src/themes/reactwp/scss/`
- React template markup
- media placeholders such as `.inner-img`, `.inner-video`, `.inner-audio`

Because the loader display phase depends on DOM targets, placeholder structure should stay intentional and stable.

## Customize plugins and mu-plugins

ReactWP separates framework-level WordPress logic and feature-level logic.

Typical approaches are:

- use `src/mu-plugins/` for framework-level or always-on logic
- use `src/plugins/` for optional or modular features

This is a good place to extend:

- admin behavior
- backend UI helpers
- SEO features
- media features
- frontend helpers

## Best practices

### Keep boot and runtime route payloads aligned

If you customize the route payload in `functions.php`, make the same change in `rest.php` when appropriate.

### Prefer official extension points over random overrides

Examples:

- use `Loader.setAnimation(...)`
- use `PageTransitionAnimation.setLeave(...)`
- use `PageTransitionAnimation.setEnter(...)`
- use `rwp_critical_medias`
- use `rwp_critical_fonts`

This keeps the project easier to reason about.

### Keep project rules in project files

Site-specific animation choices, asset groups, and template naming should stay in theme or project code instead of being hardcoded deeply inside generic framework utilities.

### Keep names stable

This applies to:

- template names
- media group names
- route shape fields
- DOM target conventions

Stable naming makes the rest of the framework easier to maintain.

## Summary

ReactWP is mainly customized through:

- route payload shaping
- template registration
- critical asset declarations
- loader animation overrides
- page transition overrides
- SEO rules

In short:

- use PHP to shape data
- use React to shape rendering
- use the loader and transition APIs to shape motion
- keep boot and runtime behavior aligned whenever possible
