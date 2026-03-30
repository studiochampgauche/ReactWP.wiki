# Content Queries

This document explains how `rwp::cpt()` works and how ReactWP wraps `WP_Query` for post and custom post type queries.

## Overview

ReactWP exposes a query helper through:

- `rwp::cpt()`

Its goal is to make content queries easier to write while still returning a standard `WP_Query` object.

This helper is useful for:

- posts
- pages
- custom post types
- multi-post-type queries

## Main files

The query helper is exposed in:

- `src/mu-plugins/plugins/reactwp/template/init.php`

Its implementation lives in:

- `src/mu-plugins/plugins/reactwp/template/inc/utils.php`

## `rwp::cpt()`

The public helper is:

```php
rwp::cpt($post_type = 'post', $args = [])
```

Internally, it delegates to:

```php
ReactWP\Utils\CustomPostType::get(...)
```

That method returns:

- `new WP_Query($configs)`

## Basic usage

Query a single post type:

```php
rwp::cpt('project');
```

Query a post type with custom args:

```php
rwp::cpt('project', [
    'posts_per_page' => 6,
    'paged' => 1
]);
```

Query multiple post types:

```php
rwp::cpt(['post', 'page'], [
    'post_status' => ['publish', 'draft']
]);
```

## Defaults

The helper supports shared defaults through:

- `ReactWP\Utils\CustomPostType::default(...)`

Defaults are merged with the provided query args using `wp_parse_args(...)`.

In the current project, defaults are set in:

- `src/themes/reactwp/template/functions.php`

Current examples include:

- `posts_per_page => -1`
- `paged => 1`

This means `rwp::cpt()` can inherit common query conventions across the whole project.

## How the merge works

The helper:

1. starts from the current shared defaults
2. merges user-provided args on top
3. sets `post_type` if a post type was provided
4. returns a `WP_Query`

This keeps the helper simple while still being flexible.

## Why use `rwp::cpt()` instead of `new WP_Query(...)`

The helper is useful because it:

- centralizes shared query defaults
- gives the project one recognizable query entry point
- reduces repetition in templates and framework code

It does not remove WordPress flexibility.

It simply wraps it in a project-friendly pattern.

## Return value

The helper returns a normal `WP_Query` instance.

That means you can still use standard WordPress query behavior such as:

- `$query->have_posts()`
- `$query->the_post()`
- `$query->posts`
- `wp_reset_postdata()`

## Best practices

### Use shared defaults for global project behavior

If most queries should share the same pagination or ordering conventions, define them once through the defaults system.

### Keep query intent explicit

Even with a helper, query arguments should remain readable and intentional.

### Use arrays for multi-type queries

If the query should target more than one post type, pass an array as the first argument.

## Summary

`rwp::cpt()` is a lightweight wrapper around `WP_Query`.

It provides:

- a shared public query helper
- support for default query configs
- support for single or multiple post types
- standard `WP_Query` return behavior

In short:

- use `rwp::cpt()` when you want ReactWP's shared query conventions
- use the returned query exactly like a normal WordPress query
