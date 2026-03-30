# Page Transitions

This document explains how page transitions work in ReactWP, from navigation blocking to route fetching, loader coordination, DOM cleanup, and animation customization.

## Overview

ReactWP page transitions are not only visual animations.

They coordinate:

- route interception
- next-route fetching
- critical asset preloading
- old media cleanup
- route switching
- media display on the new page
- enter and leave animations
- scroll release timing

In short, the page transition system is the layer that keeps navigation feeling controlled while the next route is being prepared.

## Main files

The main transition-related files are:

- `src/themes/reactwp/js/inc/PageTransition.js`
- `src/themes/reactwp/js/inc/PageTransitionAnimation.js`
- `src/themes/reactwp/js/inc/Loader.js`
- `src/themes/reactwp/js/inc/Cache.js`
- `src/themes/reactwp/js/App.jsx`

## Responsibilities

The page transition system has 5 main jobs:

- intercept client-side navigation
- resolve the next route before rendering it
- run the leave animation and cleanup logic
- let React switch to the new route when the pipeline is ready
- run the enter animation after the new page has been displayed

It does not fetch HTML from the server or re-render WordPress templates.

Instead, it works with:

- the route payload returned by REST
- the active route stored in `RouteContext`
- the loader pipeline that prepares critical assets

## Transition lifecycle

ReactWP transitions follow a route-aware sequence.

At a high level, the lifecycle is:

1. a navigation is blocked
2. the next route is fetched
3. the loader starts preloading critical assets for that route
4. the leave animation runs
5. the current page is cleaned up
6. `blocker.proceed()` allows React Router to switch the page
7. the new page renders
8. `Loader.display()` injects critical medias into the new DOM
9. the enter animation runs
10. scroll is released again

## Navigation blocking

Navigation blocking is handled through React Router:

- `useBlocker(true)`

This gives `PageTransition` control over when the route is allowed to proceed.

The blocking logic lives in:

- `src/themes/reactwp/js/inc/PageTransition.js`

## Same-path navigation

If the next navigation points to the same pathname as the current page, ReactWP does not run a full page transition.

Instead:

- if a hash exists, it scrolls to that anchor
- otherwise it stops there and does not trigger a new transition cycle

This avoids unnecessary route fetches and page re-renders for same-page anchor navigation.

## Next route fetching

When a route is blocked, ReactWP fetches the next route payload with:

```js
RWPCache.json(
    `${SYSTEM.restUrl}reactwp/v1/route?view=${encodeURIComponent(blocker.location.pathname)}`
)
```

This means:

- the next route is resolved before `blocker.proceed()`
- the response is cached through `RWPCache.json()`
- page transitions work with structured route data, not just URLs

The result is stored in:

- `newRouteData`

Then ReactWP does:

```js
Loader.setRoute(newRouteData);
setCurrentRoute(newRouteData);
window.loader.download = Loader.download();
```

This prepares the next route and starts preloading its critical assets before the route switch is allowed to finish.

## Leave phase

The leave phase is the moment where the current page animates out before the new route is shown.

ReactWP runs it through:

```js
PageTransitionAnimation.leave(...)
```

The returned GSAP animation is then extended with a wrapped `onComplete` callback using `eventCallback('onComplete', ...)`.

That wrapped completion is where ReactWP performs the technical transition work.

## Cleanup phase

When the leave animation completes, ReactWP currently performs the following cleanup:

- kills the GSAP animation instance
- pauses smooth scrolling
- scrolls back to the top
- restores image placeholders
- pauses and resets videos
- pauses and resets audios
- restores media placeholders before the next route proceeds

This cleanup is important because the next route will call `Loader.display()` and replace those placeholders with new route-specific medias.

The current placeholder strategy uses wrappers such as:

- `.inner-img`
- `.inner-video`
- `.inner-audio`

and resets them back to:

- `<div class="img"></div>`
- `<div class="video"></div>`
- `<div class="audio"></div>`

## Proceed phase

After the leave animation and cleanup are done, ReactWP does not proceed immediately.

It first waits for the loader preload pipeline:

```js
window.loader.download.then(() => blocker.proceed());
```

This means:

- the route switch waits for critical assets to finish preloading
- the next page is only revealed after its route-specific assets have already been prepared

This is one of the reasons transitions feel more controlled than a plain route change.

## Render and display phase

Once `blocker.proceed()` runs, React Router renders the new route.

After the new pathname is active, `PageTransition` triggers:

```js
window.loader.display = Loader.display();
```

This is intentionally separate from `Loader.download()`.

The distinction is:

- `download()` prepares assets before the route switch
- `display()` injects them after the new DOM exists

This matters because media targets do not exist until the next route has actually rendered.

## Enter phase

After `Loader.display()` resolves, ReactWP runs the enter animation:

```js
PageTransitionAnimation.enter(...)
```

Like the leave animation, the returned GSAP animation has its completion callback wrapped through `eventCallback('onComplete', ...)`.

When the enter animation completes, ReactWP currently:

- kills the animation instance
- refreshes `ScrollTrigger`
- unpauses smooth scrolling on the next frame

This is the final step of the transition cycle.

## First load behavior

The enter transition does not run on the initial page load.

`PageTransition` keeps a local `firstLoad` state and skips the enter phase the first time the pathname effect runs.

This exists because the initial reveal is handled by the loader itself through:

- `Loader.init()`

So the responsibilities are separated like this:

- first page reveal: loader animation
- later page reveals: enter transition

## Link interception

`PageTransition` also attaches click listeners to links during the pathname effect.

The goal is to:

- detect internal navigation
- ignore modified clicks such as Ctrl, Shift, Alt, or Meta
- ignore links with `target`
- preserve hash support
- route internal links through React Router with `navigate(...)`

This allows transitions to remain active even when navigation starts from regular anchor elements.

## Animation customization

ReactWP exposes a small customization layer through `PageTransitionAnimation`.

The current API is:

- `PageTransitionAnimation.setLeave(factory)`
- `PageTransitionAnimation.setEnter(factory)`

These factories are typically registered in:

- `src/themes/reactwp/js/App.jsx`

## `PageTransitionAnimation`

The transition animation manager lives in:

- `src/themes/reactwp/js/inc/PageTransitionAnimation.js`

It stores two optional factories:

- `leaveFactory`
- `enterFactory`

If no custom factory is set, ReactWP uses:

- `defaultLeave()`
- `defaultEnter()`

## Default animations

The current defaults are:

### Leave

```js
gsap.to('#viewport', .2, {
    opacity: 0,
    pointerEvents: 'none'
});
```

### Enter

```js
gsap.to('#viewport', .2, {
    opacity: 1,
    pointerEvents: 'initial'
});
```

These defaults are intentionally small and can be replaced project by project.

## Custom animation factories

A custom leave or enter animation factory receives a context object that includes:

- `gsap`
- `ScrollTrigger`
- transition-specific values such as `location` or `blocker`

Example:

```js
PageTransitionAnimation
    .setLeave(({ gsap }) => {
        return gsap.to('#viewport', .35, {
            opacity: 0,
            y: 30,
            pointerEvents: 'none'
        });
    })
    .setEnter(({ gsap }) => {
        return gsap.fromTo('#viewport',
            {
                opacity: 0,
                y: 30
            },
            {
                opacity: 1,
                y: 0,
                duration: .35,
                pointerEvents: 'initial'
            }
        );
    });
```

## Supported return values

A factory can return any GSAP animation object that supports `eventCallback(...)`.

In practice, this means it can return:

- `gsap.to(...)`
- `gsap.from(...)`
- `gsap.fromTo(...)`
- `gsap.timeline(...)`

ReactWP then wraps the animation's `onComplete` callback to attach the internal transition logic.

Because of that, a custom factory should return a valid GSAP animation instance.

## Where to register custom transitions

The usual place to register custom transition factories is before the app starts using `PageTransition`.

In the current project, this is done in:

- `src/themes/reactwp/js/App.jsx`

Example:

```js
PageTransitionAnimation
    .setLeave(({ gsap }) => {
        return gsap.to('#viewport', .2, {
            opacity: 0,
            pointerEvents: 'none'
        });
    })
    .setEnter(({ gsap }) => {
        return gsap.to('#viewport', .2, {
            opacity: 1,
            pointerEvents: 'initial'
        });
    });
```

## Relationship with the loader

The page transition system is tightly connected to the loader, but they do not have the same role.

The page transition system:

- decides when navigation can proceed
- orchestrates leave and enter timing
- resets the current page before the route switch

The loader:

- reads the route that should be prepared
- preloads fonts and medias
- injects the final medias into the new DOM
- controls the initial loader reveal

In other words:

- page transitions control navigation timing
- the loader controls asset readiness

Both systems work together during route changes.

## Relationship with route state

The page transition system does not own route data permanently.

It works with:

- `RouteContext`
- `RWPCache.json(...)`
- `Loader.setRoute(...)`

During a blocked navigation, it fetches the next route, updates the current route state, and then allows React Router to proceed when the transition pipeline is ready.

## Important notes

### Leave and enter are not pure visuals

In ReactWP, page transition animations are part of a broader technical pipeline.

The leave animation is tied to:

- cleanup
- preload waiting
- route proceed timing

The enter animation is tied to:

- display completion
- `ScrollTrigger.refresh()`
- smooth scroll release

### `Loader.display()` must happen after render

The display phase cannot safely happen before the new route is rendered.

That is why `Loader.display()` is triggered in the pathname effect, not directly after `Loader.download()`.

### First load uses the loader, not the enter transition

The initial page reveal belongs to `Loader.init()`.

The enter transition is reserved for later client-side navigations.

### Custom transitions should stay compatible with GSAP callbacks

Because ReactWP wraps `onComplete` through `eventCallback(...)`, custom transition factories should return GSAP animation objects and not plain values.

## Summary

ReactWP page transitions are built around a controlled sequence:

- block navigation
- fetch the next route
- preload critical assets
- animate the current page out
- clean up current medias
- proceed to the next route
- display medias in the new DOM
- animate the new page in
- release scroll again

In short:

- `PageTransition` controls navigation timing
- `PageTransitionAnimation` controls the visual motion layer
- `Loader` prepares and displays route-specific assets
- all three work together to make route changes feel deliberate and stable
