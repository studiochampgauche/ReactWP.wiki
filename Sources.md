# Sources

This document explains how `rwp::source()` works and how ReactWP builds theme-relative paths and URLs.

## Overview

ReactWP exposes a helper through:

- `rwp::source()`

Its goal is to build file system paths or public URLs relative to the current theme.

This is useful when you want a shared, predictable way to reference theme assets.

## Main files

The public helper is exposed in:

- `src/mu-plugins/plugins/reactwp/template/init.php`

Its implementation lives in:

- `src/mu-plugins/plugins/reactwp/template/inc/utils.php`

## `rwp::source()`

The public helper is:

```php
rwp::source($args = [])
```

Internally, it delegates to:

```php
ReactWP\Utils\Source::get(...)
```

## Default config

The helper currently uses defaults similar to:

```php
[
    'base' => '/',
    'path' => null,
    'url' => false,
    'theme' => 'stylesheet'
]
```

## What the arguments mean

### `base`

An optional base directory inside the theme.

### `path`

The final file path relative to the base.

### `url`

Controls whether the result should be:

- a filesystem path when `false`
- a public URL when `true`

### `theme`

Controls whether the root should be:

- the stylesheet theme
- the template theme

Current accepted values are:

- `'stylesheet'`
- `'template'`

## Basic usage

Build a public URL:

```php
rwp::source([
    'path' => '/assets/js/reactwp.min.js',
    'url' => true
]);
```

Build a filesystem path:

```php
rwp::source([
    'path' => '/assets/js/reactwp.min.js'
]);
```

Use a base directory:

```php
rwp::source([
    'base' => 'assets/images',
    'path' => 'hero.jpg',
    'url' => true
]);
```

Use the template theme root:

```php
rwp::source([
    'path' => '/assets/css/site.css',
    'url' => true,
    'theme' => 'template'
]);
```

## How it works

The helper:

1. resolves the root directory or URL
2. trims and normalizes `base`
3. trims and normalizes `path`
4. joins them together
5. returns the final path or URL

This keeps path generation predictable across the project.

## Why use `rwp::source()`

This helper is useful because it:

- centralizes theme-relative path generation
- avoids repeating `get_stylesheet_directory_uri()` and similar functions everywhere
- makes it easier to switch between filesystem paths and public URLs

## Best practices

### Use `url => true` for public assets

If the value is going into HTML, CSS, or script loading, you usually want the URL form.

### Use the default theme root unless you need template theme behavior

If your project is not relying on parent/child theme distinctions, the default is usually enough.

### Keep `base` and `path` clean

The helper already normalizes slashes, so you do not need to over-engineer the input format.

## Summary

`rwp::source()` is a helper for building theme-relative paths and URLs.

It provides:

- a shared source builder
- support for URL or filesystem output
- support for stylesheet or template theme roots
- cleaner asset path generation across the project

In short:

- use `rwp::source()` when you want predictable theme asset references
