# Project Structure

This document explains how the ReactWP project is organized and what each main directory is responsible for.

## Overview

ReactWP is organized around a source-first structure.

Most of your work happens in:

- `src/`
- `configs/`

The built WordPress site is generated into:

- `dist/`

This separation helps keep source code, build tooling, and built output clearly separated.

## Root directories

The main root directories are:

- `configs/`
- `dist/`
- `src/`

There are also documentation files at the root such as:

- `README.md`
- `ROUTES.md`
- `LOADER.md`
- `PAGE-TRANSITIONS.md`
- and other system docs

## `configs/`

This directory contains the build tooling.

It is responsible for:

- installing frontend build dependencies
- running Webpack
- building the theme
- building plugins
- building mu-plugins
- preparing the project for development or production

Important file:

- `configs/package.json`

Typical commands:

- `npm install`
- `npm run get:core`
- `npm run build`
- `npm run watch`
- `npm run prod`

## `dist/`

This directory is the built WordPress installation.

It is generated from:

- WordPress core
- theme source from `src/themes/`
- plugin source from `src/plugins/`
- mu-plugin source from `src/mu-plugins/`

You should usually think of `dist/` as build output, not as the main place to author framework code.

## `src/`

This is the main source directory.

It contains four major areas:

- `src/core/`
- `src/mu-plugins/`
- `src/plugins/`
- `src/themes/`

## `src/core/`

This directory contains base WordPress core-related files that are copied into the built installation.

Examples include:

- `.htaccess`
- `wp-config.php`
- `wp-config-sample.php`

This is the place for base installation-level files that belong to the WordPress project itself.

## `src/mu-plugins/`

This directory contains must-use plugin code.

In ReactWP, this area is a strong candidate for framework-level WordPress logic that should always be active.

Current structure includes:

- `src/mu-plugins/configs/`
- `src/mu-plugins/plugins/`

Notable file:

- `src/mu-plugins/configs/load.php`

Notable plugin area:

- `src/mu-plugins/plugins/reactwp/`

This is where key framework behavior such as route REST logic currently lives.

## `src/plugins/`

This directory contains regular WordPress plugins.

These plugins are a good place for modular features that you may want to keep separated by responsibility.

Current plugin examples include:

- `reactwp-accept-svg`
- `reactwp-acf-local-json`
- `reactwp-backend`
- `reactwp-frontend`
- `reactwp-images`
- `reactwp-seo`

Each plugin generally follows a consistent internal structure with folders such as:

- `js/`
- `scss/`
- `medias/`
- `template/`

## `src/themes/`

This directory contains WordPress themes.

The main project theme is currently:

- `src/themes/reactwp/`

This is where the hybrid React + WordPress theme logic lives.

## `src/themes/reactwp/`

This is the main application theme.

Its main areas include:

- `js/`
- `scss/`
- `medias/`
- `template/`

## `src/themes/reactwp/js/`

This is the core frontend runtime layer of the theme.

It contains:

- `App.jsx`
- `templates/`
- `inc/`

This is where you will find:

- the React app boot
- route rendering
- loader logic
- page transitions
- cache logic
- SEO metas logic
- smooth scrolling integration

## `src/themes/reactwp/js/inc/`

This folder contains important runtime modules such as:

- `Loader.js`
- `Cache.js`
- `PageTransition.js`
- `PageTransitionAnimation.js`
- `Metas.jsx`

This is one of the most important folders in the whole project if you want to understand how ReactWP behaves at runtime.

## `src/themes/reactwp/js/templates/`

This folder contains React page templates.

Templates are mapped in `App.jsx` and rendered according to the route payload.

Current examples include:

- `Default.jsx`
- `NotFound.jsx`

## `src/themes/reactwp/scss/`

This folder contains the theme stylesheets.

It includes:

- shared styling
- template styling
- project visuals

This is where the visual layer of the theme is typically authored.

## `src/themes/reactwp/medias/`

This folder is where theme-level media assets can live.

These can include project-specific images, videos, and other static frontend assets used by the theme.

## `src/themes/reactwp/template/`

This folder contains the PHP theme logic.

One of the most important files here is:

- `src/themes/reactwp/template/functions.php`

This file currently handles important responsibilities such as:

- enqueueing scripts
- building the initial route payload
- localizing `CURRENT_ROUTE`
- localizing route-aware values to the frontend
- declaring critical assets

## How the pieces relate

At a high level:

- `src/core/` defines base WordPress installation files
- `src/mu-plugins/` contains framework-level WordPress logic
- `src/plugins/` contains modular WordPress features
- `src/themes/reactwp/` contains the hybrid theme and React application
- `configs/` builds everything
- `dist/` contains the final built site

## Where to work for common tasks

If you want to:

- change route payloads: edit `src/themes/reactwp/template/functions.php` and `src/mu-plugins/plugins/reactwp/template/inc/routes/rest.php`
- change templates: edit `src/themes/reactwp/js/templates/` and `src/themes/reactwp/js/App.jsx`
- change loader behavior: edit `src/themes/reactwp/js/inc/Loader.js`
- change page transitions: edit `src/themes/reactwp/js/inc/PageTransition.js` and `src/themes/reactwp/js/inc/PageTransitionAnimation.js`
- change SEO: edit `src/plugins/reactwp-seo/template/init.php` and `src/themes/reactwp/js/inc/Metas.jsx`
- change build behavior: edit `configs/`

## Summary

ReactWP is structured around a clear split:

- source code in `src/`
- build tooling in `configs/`
- built WordPress output in `dist/`

Within `src/`:

- `core` handles installation-level files
- `mu-plugins` handles framework-level WordPress logic
- `plugins` handle modular features
- `themes/reactwp` handles the main hybrid application theme
