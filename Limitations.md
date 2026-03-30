# Known Limitations

This document lists current limitations and intentional tradeoffs in ReactWP so expectations stay clear and realistic.

## Overview

ReactWP already has a strong foundation, but some parts are still intentionally simple or still evolving.

That is normal for an actively developing framework.

This page is not meant to be negative.

Its goal is to make the current boundaries visible.

## Current limitations

### Template registry is manual

Templates are currently registered manually in:

- `src/themes/reactwp/js/App.jsx`

This means:

- template files are not auto-discovered
- adding a template requires both a file and a registry entry

### Client-side head ownership starts after boot

The first page load SEO is server-driven and the client-side head only takes over after the app is ready.

This is intentional, but it also means the initial SEO lifecycle and later SEO lifecycle are not identical.

### Route extensions still require touching multiple layers

Adding a route type is powerful, but not yet abstracted into a single extension API.

It currently requires coordinating:

- PHP boot payload
- REST route resolution
- template mapping
- SEO behavior
- sometimes assets and placeholders

### Critical asset declarations are global

Critical assets are declared globally and then filtered by route groups.

This is effective, but it also means:

- naming conventions matter
- route group discipline matters
- asset organization is still a project-level responsibility

### `window.loader` is a technical runtime object

This works well for the current loader pipeline, but it still expects users to understand the distinction between:

- technical loading state
- route business state

### First load and later transitions are not the same pipeline

The first reveal is owned by the loader.

Later page reveals are owned by page transitions.

This is coherent, but it means the animation lifecycle is intentionally split.

## What this means in practice

ReactWP is already suitable for serious custom work, but it still rewards developers who are comfortable understanding:

- PHP
- WordPress context
- React
- route payloads
- loader timing

It is not trying to hide every internal concept yet.

## Summary

ReactWP's main current limitations are mostly about standardization and discoverability, not lack of architectural direction.

In short:

- the framework is already capable
- some extension patterns are still manual
- documentation and conventions are what turn the current architecture into a smoother product experience
