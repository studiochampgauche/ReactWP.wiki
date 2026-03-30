# Assets

This document explains how ReactWP handles critical assets, including asset groups, route-specific loading, font declarations, media declarations, and the structure expected by the loader.

## Overview

In ReactWP, critical assets are declared ahead of time and grouped by name.

These groups are then selected at runtime based on the active route.

The asset system currently covers:

- critical fonts
- critical medias

This allows each route to describe which assets should be prepared before the page is fully revealed.

In short, the asset system answers this question:

which files should be treated as important for this route before the page becomes visually ready?

## Main files

The main asset-related files are:

- `src/mu-plugins/plugins/reactwp/template/init.php`
- `src/themes/reactwp/template/functions.php`
- `src/themes/reactwp/js/inc/Loader.js`
- `src/themes/reactwp/js/inc/Cache.js`

## Core concepts

The critical asset system is built around 3 concepts:

- global asset declarations
- route-level group selection
- loader-driven preload and display

### Global asset declarations

Assets are declared globally through WordPress filters.

### Route-level group selection

Each route declares which groups it needs through `mediaGroups`.

### Loader-driven preload and display

The loader reads the selected groups and turns them into actual font and media loading work.

## `CRITICAL_ASSETS`

Critical assets are exposed to the frontend through a localized global called:

- `CRITICAL_ASSETS`

It is defined in:

- `src/mu-plugins/plugins/reactwp/template/init.php`

Conceptually, it looks like this:

```js
CRITICAL_ASSETS = {
    medias: {
        home: [...],
        about: [...]
    },
    fonts: {
        home: [...],
        about: [...]
    }
};
```

This object is not built directly in JavaScript.

It is assembled in PHP and then passed to the frontend through `wp_localize_script(...)`.

## Declaring critical fonts

Critical fonts are declared through the WordPress filter:

- `rwp_critical_fonts`

This is typically done in:

- `src/themes/reactwp/template/functions.php`

Example:

```php
add_filter('rwp_critical_fonts', function($fonts){

    $fonts['home'][] = 'normal 400 1rem "My Font Family"';
    $fonts['about'][] = 'italic 700 1rem "My Font Family"';

    return $fonts;

});
```

These strings are passed to:

```js
document.fonts.load(...)
```

So they should follow the format expected by the CSS Font Loading API.

## Declaring critical medias

Critical medias are declared through the WordPress filter:

- `rwp_critical_medias`

This is typically done in:

- `src/themes/reactwp/template/functions.php`

Example:

```php
add_filter('rwp_critical_medias', function($medias){

    $medias['home'][] = [
        'type' => 'image',
        'src' => '/wp-content/uploads/hero.jpg',
        'alt' => 'Hero image',
        'target' => '#hero .inner-img .img'
    ];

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

## Asset groups

Assets are grouped by arbitrary keys such as:

- `home`
- `about`
- `all`
- `hero`

These group names are project conventions.

ReactWP does not impose a strict naming scheme.

What matters is:

- the group exists inside `CRITICAL_ASSETS`
- the current route references that group through `mediaGroups`

## Route selection through `mediaGroups`

Routes declare which critical groups they need through:

- `mediaGroups`

This value is currently injected into the route payload in:

- `src/themes/reactwp/template/functions.php`

At the moment, the expected format is a comma-separated string.

Example:

```js
'home,hero'
```

This is then parsed into:

```js
['home', 'hero']
```

This is why you will sometimes see the term:

- CSV parsing

In this context, it simply means the string is split on commas.

## Fonts per page and medias per page

The loader currently exposes:

- `fontsPerPage`
- `mediasPerPage`

When these flags are enabled, ReactWP only loads the asset groups referenced by the current route.

When disabled, ReactWP loads the full `CRITICAL_ASSETS.fonts` or `CRITICAL_ASSETS.medias` map.

This gives you two possible strategies:

- route-specific critical loading
- global critical loading

## Media object structure

A critical media entry can contain values such as:

```js
{
    type: 'image',
    src: '/wp-content/uploads/hero.jpg',
    target: '#hero .inner-img .img',
    alt: 'Hero image',
    className: 'hero-image',
    style: {
        objectFit: 'cover'
    },
    dataset: {
        role: 'hero'
    }
}
```

The most important fields are:

- `type`
- `src`
- `target`

Optional fields can be used to customize how the final DOM element is created.

## Supported media types

The loader currently supports:

- `image`
- `video`
- `audio`

Any unsupported type will be ignored during display.

## `type`

The `type` field decides which DOM element ReactWP creates.

Examples:

- `image` -> `<img>` or `<picture>`
- `video` -> `<video>`
- `audio` -> `<audio>`

## `src`

The `src` field is the original source URL of the asset.

It is used by:

- the cache layer for preload
- the display layer for the final rendered element

Without `src`, a media item cannot be loaded.

## `target`

The `target` field tells the loader where the media should be injected.

It can be:

- a selector string
- an array of selector strings
- a DOM element

Examples:

```js
target: '#hero .inner-img .img'
```

```js
target: [
    '#hero .inner-img .img',
    '#fallback .inner-img .img'
]
```

If an array is provided, the loader uses the first selector that matches.

## `sources`

The `sources` field allows a media item to define child `<source>` elements.

This is especially useful for:

- responsive images in `<picture>`
- videos with multiple sources
- audios with multiple sources

Example image:

```js
{
    type: 'image',
    src: '/wp-content/uploads/hero-desktop.jpg',
    target: '#hero .inner-img .img',
    sources: [
        {
            src: '/wp-content/uploads/hero-mobile.jpg',
            media: '(max-width: 768px)'
        }
    ]
}
```

Example video:

```js
{
    type: 'video',
    target: '#hero .inner-video .video',
    autoplay: true,
    muted: true,
    loop: true,
    sources: [
        {
            src: '/wp-content/uploads/video.mp4',
            type: 'video/mp4'
        },
        {
            src: '/wp-content/uploads/video.webm',
            type: 'video/webm'
        }
    ]
}
```

## Boolean props

Media props such as:

- `autoplay`
- `muted`
- `loop`
- `controls`

should be passed as real booleans whenever possible.

Good:

```js
{
    autoplay: true,
    muted: true,
    loop: true
}
```

Less reliable:

```js
{
    autoplay: '',
    muted: '',
    loop: ''
}
```

Using real booleans makes the final DOM behavior more predictable, especially for video and audio.

## Additional props

The loader can also apply additional values such as:

- `className`
- `style`
- `dataset`
- `alt`
- `poster`
- `preload`
- `playsInline`

Any compatible prop can be forwarded to the final media element as long as it matches what the loader expects to apply.

## Relationship with the loader

The asset declaration layer does not preload or render anything by itself.

Its job is to define:

- what exists
- how it is grouped
- where it should appear

The loader then uses that declaration to:

- resolve the right groups for the active route
- preload the corresponding assets
- display the medias in the DOM

## Relationship with routes

Routes decide which groups should be used.

The route payload contains:

- `mediaGroups`

That value determines which asset groups are selected for the current page.

This makes assets route-aware without forcing each React template to manually fetch and preload every asset itself.

## Best practices

### Keep groups meaningful

Use group names that describe usage clearly.

Examples:

- `home`
- `contact`
- `author`
- `global`
- `projects`

### Keep critical assets truly critical

Only put assets in this system if they need to be ready before the page reveal.

Do not put every site asset into the critical pipeline.

### Keep targets stable

The loader can only display a media if its target exists after render.

Use consistent placeholder markup when designing templates.

### Prefer real booleans

This is especially important for media playback props.

### Reuse groups when appropriate

If several routes share the same critical assets, let them reference the same asset group instead of duplicating declarations.

## Important notes

### Asset declarations are global

The declaration happens in PHP and is localized into the frontend.

This means the loader can prepare route assets without React templates having to register them at runtime.

### Group selection is route-specific

The same global asset map can be filtered differently depending on the current route.

### Assets and templates are related, but separate

Templates define the DOM placeholders and page structure.

Assets define what should be inserted into those placeholders.

## Summary

ReactWP's asset system is the declaration layer behind critical route-aware loading.

It:

- defines critical font groups
- defines critical media groups
- exposes them through `CRITICAL_ASSETS`
- lets routes select groups through `mediaGroups`
- gives the loader the information it needs to preload and display assets

In short:

- assets describe what is available
- routes describe what is needed
- the loader turns that into visible media on the page
