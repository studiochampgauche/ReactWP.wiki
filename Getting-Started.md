# Getting Started

This document explains how to get ReactWP running locally and how to understand the project quickly when opening it for the first time.

## Overview

ReactWP is a hybrid WordPress + React foundation.

At a high level:

- WordPress provides the content and server context
- React provides the application layer and runtime route handling
- Webpack builds the project into `dist/`

If you are opening the project for the first time, the main goal is to:

1. install the build dependencies
2. download and prepare WordPress core
3. build the project
4. understand where the main pieces live

## Requirements

You will typically need:

- Node.js for local only (Tested with version 20.12.2 to 24.14.0)
- PHP 8.1+
- ACF License Key
- The Polylang Plugin if you want a multilingual website
- A local server such as Laragon, MAMP, Valet, or similar

ReactWP currently expects a WordPress-style local setup where the built site can live inside `dist/`.

## Installation Guide
1. Clone the repo or [download it directly](https://github.com/studiochampgauche/ReactWP/archive/refs/heads/master.zip);
2. From src > core, duplicate the wp-config-sample.php to wp-config.php and setup it;
3. Navigate to the configs directory;
4. Install cores, node modules and build the app with npm `run get:core && npm i --legacy-peer-deps && npm run watch`;
5. Manage your local URL to point to the `dist` directory
6. Setup your backend by adding `/wp-admin` to your url;
7. Start working!

> [!IMPORTANT]  
> You need to active the SEO plugin if you conserve our default theme. Otherwise, you’ll get an issue about “RWP_SEO is not defined” from JavaScript.

## Project layout

The main folders are:

- `configs/`
- `src/`
- `dist/`

Their roles are:

- `configs/` contains the build tooling
- `src/` contains the source code of the framework and project pieces
- `dist/` becomes the built WordPress installation

For a more detailed breakdown, see:

- [`PROJECT-STRUCTURE`](https://github.com/studiochampgauche/ReactWP/wiki/Project-Structure)

## Install dependencies

From the `configs/` directory:

```bash
npm install --legacy-peer-deps
```

This installs the Webpack, Babel, React, GSAP, Sass, and related build dependencies used by the project.

## Prepare WordPress core

ReactWP provides a helper script to download WordPress core and prepare the base `dist/` directory:

```bash
npm run get:core
```

This script currently:

- downloads the latest WordPress core zip
- creates `dist/`
- extracts WordPress into `dist/`
- removes some default plugins and themes
- downloads ACF Pro into `dist/wp-content/mu-plugins`

Because of that, this step requires network access.

## Build the project

To build the project in development mode:

```bash
npm run build
```
This builds the theme, plugins, and mu-plugins into the `dist/` WordPress installation.

You can also build specific parts only:

```bash
npm run build:themes
npm run build:plugins
npm run build:mu-plugins
```

## Watch mode

For development, you can keep the build running in watch mode:

```bash
npm run watch
```

You can also watch specific parts only:

```bash
npm run watch:themes
npm run watch:plugins
npm run watch:mu-plugins
```

## Production build

For a production-oriented build:

```bash
npm run prod
```

You can also build only specific layers:

```bash
npm run prod:themes
npm run prod:plugins
npm run prod:mu-plugins
```

## What happens at runtime

ReactWP starts with a PHP-generated route payload and then hands control to React.

At a high level:

1. WordPress resolves the current route
2. PHP injects `CURRENT_ROUTE`
3. the React app boots
4. the loader prepares critical assets
5. `RouteContext` becomes the runtime route source of truth
6. future routes are fetched through REST during client-side navigation

If you want to understand this flow in depth, read:

- [`ROUTES`](https://github.com/studiochampgauche/ReactWP/wiki/Routes)
- [`LOADER`](https://github.com/studiochampgauche/ReactWP/wiki/Loader)
- [`PAGE-TRANSITIONS`](https://github.com/studiochampgauche/ReactWP/wiki/Page-Transitions)

## First files to read

If you want the quickest possible mental model of the project, start with:

1. `src/themes/reactwp/js/App.jsx`
2. `src/themes/reactwp/template/functions.php`
3. `src/themes/reactwp/js/inc/PageTransition.js`
4. `src/themes/reactwp/js/inc/Loader.js`
5. `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`

These files explain most of the boot, route, loader, and transition behavior.

## First concepts to understand

The most important concepts in ReactWP are:

- `CURRENT_ROUTE`
- `RouteContext`
- `CRITICAL_ASSETS`
- `Loader`
- `window.loader`
- `PageTransition`
- `RWPCache`

You do not need to understand every plugin or utility first.

If you understand those concepts, the rest of the system becomes much easier to navigate.

## Typical development workflow

A common workflow looks like this:

1. edit PHP, JS, SCSS, templates, or plugin code in `src/`
2. keep Webpack running with `npm run watch`
3. load the built WordPress site from `dist/`
4. adjust route payloads, templates, assets, transitions, or SEO as needed

## Where common changes happen

Typical changes usually happen in:

- `src/themes/reactwp/js/` for React and frontend runtime logic
- `src/themes/reactwp/template/` for theme PHP and route boot payloads
- `src/mu-plugins/plugins/reactwp/` for framework-level WordPress logic
- `src/plugins/` for modular feature plugins
- `src/themes/reactwp/scss/` for styling

## Recommended reading order

If you are new to the project, this order works well:

1. [`PROJECT-STRUCTURE`](https://github.com/studiochampgauche/ReactWP/wiki/Project-Structure)
2. [`ROUTES`](https://github.com/studiochampgauche/ReactWP/wiki/Routes)
3. [`LOADER`](https://github.com/studiochampgauche/ReactWP/wiki/Loader)
4. [`PAGE-TRANSITIONS`](https://github.com/studiochampgauche/ReactWP/wiki/Page-Transitions)
5. [`TEMPLATES`](https://github.com/studiochampgauche/ReactWP/wiki/Templates)
6. [`SEO`](https://github.com/studiochampgauche/ReactWP/wiki/SEO)
7. [`CUSTOMIZATION`](https://github.com/studiochampgauche/ReactWP/wiki/Customization)

## Troubleshooting mindset

When something feels unclear, it usually helps to ask:

- is this a PHP boot concern?
- is this a route payload concern?
- is this a React rendering concern?
- is this a loader concern?
- is this a transition concern?

That separation is one of the main things ReactWP is trying to make clearer over time.

## Summary

To get started with ReactWP:

1. install dependencies from `configs/`
2. run `npm run get:core`
3. build with `npm run build` or develop with `npm run watch`
4. start reading from `App.jsx`, `functions.php`, `PageTransition.js`, and `Loader.js`

In short:

- `configs/` builds the project
- `src/` contains the source
- `dist/` is the built WordPress site
- the key systems to learn first are routes, loader, transitions, templates, and SEO