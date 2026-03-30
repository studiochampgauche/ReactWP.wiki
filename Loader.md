# Loader

This document explains how the ReactWP loader works, from boot-time loading to route-aware critical assets, media caching, DOM injection, and animation customization.

## Overview

The ReactWP loader is responsible for more than showing a preloader overlay.

It coordinates:

- route-aware critical asset loading
- font loading
- image, video, and audio preloading
- media caching
- media injection into the DOM after render
- initial loader animation
- transition-time asset preparation

In short, the loader is the technical layer that prepares the visual state of a page before the experience is revealed.

## Responsibilities

The loader has 4 main jobs:

- determine which critical assets belong to the active route
- preload those assets before they are needed visually
- display critical medias inside their final DOM targets
- manage the initial loader animation lifecycle

It does not own the route itself.

The route is owned by:

- `CURRENT_ROUTE` at boot
- `RouteContext` at runtime

The loader reacts to the current route and prepares the page accordingly.

## Main files

The main loader-related files are:

- `src/themes/reactwp/js/inc/Loader.js`
- `src/themes/reactwp/js/inc/Cache.js`
- `src/themes/reactwp/js/App.jsx`
- `src/themes/reactwp/js/inc/PageTransition.js`
- `src/themes/reactwp/template/functions.php`
- `src/mu-plugins/plugins/reactwp/template/init.php`

## Loader lifecycle

The loader works differently on the first page load and during client-side navigation.

## First load

On first load:

1. WordPress injects `CURRENT_ROUTE`
2. React boots
3. `Loader.setRoute(CURRENT_ROUTE)` sets the initial loader route
4. `Loader.download()` starts loading critical fonts and medias
5. `Loader.init()` runs the preloader animation
6. `Loader.display()` is triggered after the route render lifecycle
7. `window.loader.isLoaded` becomes `true`
8. the loader animation completes and the page becomes interactable

The initial setup currently happens in:

- `src/themes/reactwp/js/App.jsx`

## Client-side navigation

During a client-side route change:

1. `PageTransition` blocks navigation
2. the next route is fetched via REST
3. `Loader.setRoute(newRouteData)` updates the active loader route
4. `Loader.download()` preloads the critical assets of the next route
5. the leave animation runs
6. `blocker.proceed()` lets React render the new page
7. `Loader.display()` injects medias into the new DOM
8. the enter animation runs
9. scroll and viewport are released

This logic is currently driven by:

- `src/themes/reactwp/js/inc/PageTransition.js`

## Runtime state

The loader stores technical runtime state in `window.loader`.

Typical fields include:

- `isLoaded`
- `fonts`
- `medias`
- `download`
- `display`
- `init`

This object is not a business source of truth. It only tracks the technical state of the loading pipeline.

## Route awareness

The loader is route-aware.

It stores the current active route internally:

```js
Loader.setRoute(route);
```

Then resolves the route through:

```js
Loader.route()
```

If no internal route is set, it falls back to `CURRENT_ROUTE`.

The loader uses the route mainly to determine which critical asset groups should be loaded.

## Critical assets

Critical assets are exposed to the frontend through `CRITICAL_ASSETS`.

This object is injected by PHP in:

- `src/mu-plugins/plugins/reactwp/template/init.php`

It currently looks like this conceptually:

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
}
```

These values come from WordPress filters:

- `rwp_critical_medias`
- `rwp_critical_fonts`

The theme currently declares them in:

- `src/themes/reactwp/template/functions.php`

## Media groups

The loader uses `route.mediaGroups` to know which asset groups to load.

At the moment, `Loader.getMediaGroups()` expects `mediaGroups` to be a comma-separated string.

Example:

```js
'home,hero'
```

This becomes:

```js
['home', 'hero']
```

If `fontsPerPage` or `mediasPerPage` is enabled, the loader only loads the groups present in the current route.

If disabled, it loads the whole `CRITICAL_ASSETS.fonts` or `CRITICAL_ASSETS.medias` map.

## Fonts

Font loading is handled by:

```js
Loader.fonts()
```

The process is:

1. resolve the active route groups
2. build the route-specific font map
3. flatten the font entries
4. call `document.fonts.load(font)` for each entry
5. wait for all promises using `Promise.allSettled`

If no fonts exist, or if `document.fonts` is unavailable, the method resolves immediately.

Font loading is route-based, but tolerant:

- missing groups do not break the pipeline
- failed font loads do not reject the whole loader

## Medias

Media loading is handled by:

```js
Loader.medias()
```

This method does not display media directly.

Instead, it:

- resolves the route-specific media map
- preloads each critical media item
- preloads any child `sources`
- stores a `cachedSrc` on each media object
- resolves with the full media map

The result of `Loader.medias()` is later used by `Loader.display()`.

## Preload vs display

This is one of the most important distinctions in the loader system.

### Preload

Preload means:

- fetch the media
- cache it
- convert it to a blob URL when needed
- confirm that the media is ready enough to use

This happens in:

```js
Loader.preloadMedia(...)
```

### Display

Display means:

- find the final DOM target
- create the final `<img>`, `<video>`, `<audio>`, or `<picture>`
- apply props
- inject the element into the page

This happens in:

```js
Loader.display()
```

This separation is intentional.

The loader can prepare media before the next page is shown, but it should only inject them after the new DOM actually exists.

## Media caching

Media caching is handled by `RWPCache`.

The cache system has 2 layers:

- memory cache
- Cache Storage

The main media method is:

```js
RWPCache.media(url)
```

Its behavior is:

1. return `null` if no URL exists
2. return the original URL immediately if `asBlob` is disabled
3. return a cached blob URL from memory if already loaded
4. return a pending promise if the same media is already loading
5. otherwise:
   - check Cache Storage
   - fetch from network if missing
   - cache the response
   - convert the response to a blob URL
   - store that blob URL in memory

This means the loader avoids redundant network fetches during the session and can also reuse browser cache storage across reloads.

## JSON caching

Route fetches use:

```js
RWPCache.json(url)
```

This method behaves similarly to `RWPCache.media()` but stores parsed JSON instead of blob URLs.

It is used by route transitions to fetch the next route payload.

## Media preload details

The preload logic differs slightly by media type.

### Images

For images, the loader:

- creates a temporary `Image`
- sets `onload` and `onerror`
- assigns `item.cachedSrc`
- sets `mediaElement.src = item.cachedSrc`
- resolves immediately if `complete` is already true

### Video and audio

For video and audio, the loader:

- creates a temporary element
- enables `playsInline` for video
- sets `preload = 'auto'`
- sets `onloadeddata` and `onerror`
- assigns `item.cachedSrc`
- sets `src`
- calls `load()`
- resolves immediately if `readyState >= 2`

This makes route transitions more reliable because medias are already ready enough when the display phase begins.

## Media display details

The display phase happens in:

```js
Loader.display()
```

This method waits for `window.loader.medias` and then renders the final DOM elements.

The display process is:

1. resolve the media map from the loader promise
2. flatten all route media entries
3. resolve each `target`
4. create the final media element
5. apply its props
6. inject it into the DOM
7. resolve when all media entries have been processed

It also handles empty states safely:

- no `window.loader.medias`
- no media map
- media groups with empty arrays
- missing targets
- unsupported media types

## Targets

Each media item can define a `target`.

A target can be:

- a selector string
- an array of selector strings
- a DOM element

If an array is passed, the loader uses the first selector that matches an element.

Example:

```js
target: '#hero .inner-img .img'
```

or:

```js
target: [
    '#hero .inner-img .img',
    '#fallback .inner-img .img'
]
```

This makes route media placement flexible while keeping the media declaration centralized.

## DOM replacement strategy

The loader replaces placeholder elements in the page.

Typical placeholders in the current project include:

- `.inner-img .img`
- `.inner-video .video`
- `.inner-audio .audio`

During page transitions, old rendered medias are removed and placeholder nodes are restored before the next route proceeds.

That cleanup currently happens inside:

- `src/themes/reactwp/js/inc/PageTransition.js`

This is why `Loader.display()` can safely replace those placeholders with fresh route-specific elements.

## Image rendering

For images, the loader creates either:

- an `<img>`
- or a `<picture>` if sources are present

If `sources` exists, each source becomes a `<source>` element and the final `<img>` is appended to a `<picture>`.

For image sources:

- `srcset` is used
- additional props such as `media` can also be passed through

Example media object:

```js
{
    type: 'image',
    alt: 'Hero image',
    src: '/wp-content/uploads/hero.jpg',
    target: '#hero .inner-img .img'
}
```

Example with responsive sources:

```js
{
    type: 'image',
    alt: 'Hero image',
    src: '/wp-content/uploads/hero-desktop.jpg',
    sources: [
        {
            src: '/wp-content/uploads/hero-mobile.jpg',
            media: '(max-width: 768px)'
        }
    ],
    target: '#hero .inner-img .img'
}
```

## Video and audio rendering

For video and audio, the loader creates:

- a `<video>`
- or an `<audio>`

If `sources` exists, it appends `<source>` children.

If no sources are present, it sets the element `src` directly.

After injection, it calls:

```js
mediaElement.load()
```

If `autoplay` is enabled, it also attempts:

```js
mediaElement.play()
```

This is necessary because dynamically inserted media elements do not always autoplay reliably from attributes alone.

## Applying props

The loader uses a generic prop application layer through:

```js
Loader.applyProps(element, props)
```

This method supports:

- plain element properties
- HTML attributes
- booleans
- `className`
- `style` objects
- `dataset` objects

Boolean values are handled specially:

- `true` sets both the element property and the empty HTML attribute
- `false` clears the property and removes the attribute

This is especially important for media props such as:

- `autoplay`
- `muted`
- `loop`
- `controls`

## Important note about booleans

If you want media props like `autoplay`, `muted`, or `loop` to behave correctly, they should be passed as real booleans.

Good:

```js
{
    autoplay: true,
    muted: true,
    loop: true
}
```

Avoid using empty strings to represent booleans in route media declarations, because JavaScript runtime behavior becomes less predictable when those values are applied as element properties.

## Media object format

A critical media entry can contain fields such as:

```js
{
    type: 'image' | 'video' | 'audio',
    src: '/path/to/file',
    target: '#selector',
    sources: [],
    className: '...',
    style: {},
    dataset: {},
    autoplay: true,
    muted: true,
    loop: true,
    controls: true,
    alt: '...'
}
```

Common fields are:

- `type`
- `src`
- `target`
- `sources`

Additional fields are passed through to the final element as props.

## Internal loader state

The loader runtime generally uses these promises:

- `window.loader.fonts`
- `window.loader.medias`
- `window.loader.download`
- `window.loader.display`
- `window.loader.init`

A typical transition pipeline is:

1. `Loader.download()`
2. wait for critical assets to preload
3. change route
4. `Loader.display()`
5. mark `window.loader.isLoaded = true`
6. complete the visual animation

## `Loader.download()`

`Loader.download()` does not display anything.

It only starts:

- `Loader.fonts()`
- `Loader.medias()`

Then it stores:

```js
window.loader.download = Promise.allSettled([
    window.loader.fonts,
    window.loader.medias
]);
```

This means the loader is tolerant:

- a failed asset does not reject the whole route pipeline
- the loader still proceeds as long as the promises settle

## `Loader.display()`

`Loader.display()` is the point where the visual route becomes concrete.

It waits for the media preload promise and then injects the final media elements into the DOM.

At the end of display, the loader marks the system as loaded:

```js
window.loader.isLoaded = true
```

This is the signal used by the loader animation to know when it can finish.

## Initial loader animation

The loader overlay animation is handled through:

```js
Loader.init()
```

By default, the loader:

- waits until `window.loader.isLoaded` becomes `true`
- fades out the loader element
- refreshes `ScrollTrigger`
- unpauses smooth scrolling
- resolves the init promise

The default animation is defined in:

```js
Loader.defaultAnimation(done)
```

## Custom loader animations

The loader animation can be overridden through:

```js
Loader.setAnimation(factory)
```

The factory receives:

- `Loader`
- `gsap`
- `ScrollTrigger`
- `done`

Example:

```js
Loader.setAnimation(({ gsap, done }) => {
    return gsap.to('#loader', {
        duration: 0.5,
        opacity: 0,
        onComplete: done
    });
});
```

The returned animation can be:

- `gsap.timeline()`
- `gsap.to()`
- `gsap.from()`
- `gsap.fromTo()`

The important rule is:

- call `done()` when the loader animation is actually finished

This hook should be set before:

```js
window.loader.init = Loader.init();
```

## Current boot usage

The current boot logic is roughly:

```js
window.loader = {
    isLoaded: false
};

Loader.setRoute(CURRENT_ROUTE);
Loader.download();
window.loader.init = Loader.init();
```

This happens in:

- `src/themes/reactwp/js/App.jsx`

## Relationship with page transitions

The loader is tightly connected to client-side transitions.

During navigation:

- the next route is fetched
- the loader route is updated
- `Loader.download()` runs before the route switch completes
- after the new route is rendered, `Loader.display()` injects route medias
- the enter animation then reveals the page

This makes the loader a bridge between route data and visual readiness.

## Declaring critical fonts

Critical fonts are declared through the PHP filter:

```php
add_filter('rwp_critical_fonts', function($fonts){
    $fonts['home'][] = 'normal 400 1rem "Your Font Family"';
    return $fonts;
});
```

These values are passed directly to:

```js
document.fonts.load(font)
```

So they should match the expected CSS Font Loading API format.

## Declaring critical medias

Critical medias are declared through the PHP filter:

```php
add_filter('rwp_critical_medias', function($medias){

    $medias['home'][] = [
        'type' => 'image',
        'alt' => 'Hero image',
        'src' => '/wp-content/uploads/hero.jpg',
        'target' => '#hero .inner-img .img'
    ];

    $medias['home'][] = [
        'type' => 'video',
        'loop' => true,
        'muted' => true,
        'autoplay' => true,
        'controls' => true,
        'src' => '/wp-content/uploads/video.mp4',
        'target' => '#hero .inner-video .video'
    ];

    return $medias;
});
```

This is currently done in:

- `src/themes/reactwp/template/functions.php`

## Best practices

### Keep route payloads stable

The loader depends on predictable route data, especially for `mediaGroups`.

### Use real booleans for media props

This is especially important for `autoplay`, `muted`, `loop`, and `controls`.

### Keep targets deterministic

A media item can only display if its `target` exists in the DOM after render.

### Separate preload from display

Do not confuse:

- asset preparation
- DOM injection

The loader intentionally separates those phases.

### Use critical assets sparingly

Only place truly route-critical assets in the loader pipeline.

Large numbers of media entries can increase the amount of work before the page becomes interactive.

## Limitations and expectations

At the current stage, the loader expects:

- `mediaGroups` to be available on the route
- `mediaGroups` to be compatible with CSV parsing
- DOM targets to exist when `display()` runs
- critical assets to be declared globally through `CRITICAL_ASSETS`

If any of those assumptions change, the loader contract should be updated accordingly.

## Summary

The ReactWP loader is not just a visual preloader.

It is a route-aware asset orchestration system that:

- reads the active route
- resolves critical asset groups
- loads fonts
- preloads images, videos, and audios
- caches media intelligently
- displays critical medias after render
- coordinates the page reveal through GSAP

In short:

- routes define what is needed
- the cache makes repeated loads cheaper
- the loader prepares and injects assets
- the animation layer decides when the page is visually ready
