# PHP API

This document gives an overview of the main PHP helpers exposed by the ReactWP mu-plugin.

## Overview

ReactWP exposes a public PHP facade through:

- `rwp::...`

This alias is created from the main `ReactWP` class and acts as the main public PHP entry point for common helpers.

The goal is to make common WordPress and ACF tasks easier to use across themes, plugins, and framework code.

## Main file

The public PHP API is exposed in:

- `src/mu-plugins/plugins/reactwp/template/init.php`

Most helper implementations live in:

- `src/mu-plugins/plugins/reactwp/template/inc/utils.php`

## Public helpers

The main public helpers currently exposed are:

- `rwp::field()`
- `rwp::cpt()`
- `rwp::menu()`
- `rwp::source()`
- `rwp::sanitize()`
- `rwp::escape()`

## About `rwp::button()`

The facade currently also exposes:

- `rwp::button()`

However, the corresponding utility class is not present in the current codebase.

Because of that, it should not currently be treated as a documented stable helper.

## `rwp::field()`

Use this helper to retrieve ACF field values.

Example:

```php
rwp::field('page_title', $id);
```

It is a wrapper around `get_field(...)` and is also connected to ReactWP's field replacement system.

For more detail, see:

- [`FIELDS-AND-REPLACEMENTS`](https://github.com/studiochampgauche/ReactWP/wiki/fields-and-replacements)

## `rwp::cpt()`

Use this helper to query posts, pages, or custom post types with shared defaults.

Example:

```php
rwp::cpt('project', ['posts_per_page' => 6]);
```

It is a wrapper around `WP_Query`.

For more detail, see:

- [`CONTENT-QUERIES`](https://github.com/studiochampgauche/ReactWP/wiki/Content-Queries)

## `rwp::menu()`

Use this helper to render theme menus with ReactWP defaults and optional helper behavior.

Example:

```php
rwp::menu('main_menu');
```

It is a wrapper around `wp_nav_menu(...)`.

For more detail, see:

- [`MENUS`](https://github.com/studiochampgauche/ReactWP/wiki/Menus)

## `rwp::source()`

Use this helper to build theme-relative paths or URLs.

Example:

```php
rwp::source(['path' => '/assets/js/reactwp.min.js', 'url' => true]);
```

For more detail, see:

- [`SOURCES`](https://github.com/studiochampgauche/ReactWP/wiki/Sources)

## `rwp::sanitize()`

Use this helper to sanitize values through a typed wrapper around common WordPress sanitizers.

Example:

```php
rwp::sanitize('text_field', ['value' => $_GET['q'] ?? '']);
```

For more detail, see:

- [`SANITIZING-AND-ESCAPING`](https://github.com/studiochampgauche/ReactWP/wiki/Sanitizing-and-escaping)

## `rwp::escape()`

Use this helper to escape output through a typed wrapper around common WordPress escaping functions.

Example:

```php
rwp::escape('url', $image_url);
```

For more detail, see:

- [`SANITIZING-AND-ESCAPING`](https://github.com/studiochampgauche/ReactWP/wiki/Sanitizing-and-escaping)

## Related framework behavior

The mu-plugin also provides important PHP-side behavior beyond helper methods.

Notable examples include:

- admin options and field setup
- theme location registration
- first-load project initialization
- REST route access control

These are documented separately because they are framework behaviors, not only helper methods.

See:

- [`ADMIN-SETUP`](https://github.com/studiochampgauche/ReactWP/wiki/Admin-Setup)
- [`FIRST-LOAD`](https://github.com/studiochampgauche/ReactWP/wiki/First-Load)

## Summary

The ReactWP PHP API is centered around the `rwp::...` facade.

It provides shared helpers for:

- field access
- content queries
- menus
- source paths and URLs
- sanitizing
- escaping
