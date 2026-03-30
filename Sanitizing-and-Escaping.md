# Sanitizing and Escaping

This document explains how `rwp::sanitize()` and `rwp::escape()` work and which typed helpers ReactWP exposes around common WordPress sanitizing and escaping functions.

## Overview

ReactWP exposes two public PHP helpers:

- `rwp::sanitize()`
- `rwp::escape()`

These helpers wrap common WordPress sanitizing and escaping functions behind a single typed API.

Their goal is to make code more consistent across the project without removing WordPress behavior.

## Main files

The public helpers are exposed in:

- `src/mu-plugins/plugins/reactwp/template/init.php`

The utility implementations live in:

- `src/mu-plugins/plugins/reactwp/template/inc/utils.php`

## `rwp::sanitize()`

The public helper is:

```php
rwp::sanitize($type, $args = [])
```

It dispatches the request to one of the `ReactWP\Utils\Sanitize` methods depending on `$type`.

If the type is unknown or the args are invalid, it returns `null`.

## Basic sanitize examples

```php
rwp::sanitize('text_field', ['value' => $_GET['q'] ?? '']);
rwp::sanitize('email', ['value' => $email]);
rwp::sanitize('url', ['value' => $url]);
rwp::sanitize('html', ['value' => $html]);
```

## Supported sanitize types

The current public sanitize types are:

- `email`
- `file_name`
- `hex_color`
- `hex_color_no_hash`
- `html_class`
- `key`
- `meta`
- `mime_type`
- `option`
- `sql_orderby`
- `term`
- `term_field`
- `text_field`
- `textarea_field`
- `slug`
- `title`
- `title_for_query`
- `title_with_dashes`
- `user`
- `url`
- `html`
- `post_content`

## `rwp::escape()`

The public helper is:

```php
rwp::escape($type, $value, $args = [])
```

It dispatches the request to one of the `ReactWP\Utils\Escape` methods depending on `$type`.

If the type is unknown, it returns `null`.

## Basic escape examples

```php
rwp::escape('html', $title);
rwp::escape('attr', $label);
rwp::escape('url', $image_url);
rwp::escape('js', $value);
```

## Supported escape types

The current public escape types are:

- `html`
- `js`
- `url`
- `url_raw`
- `xml`
- `attr`
- `textarea`
- `html__`
- `html_x`
- `attr__`
- `attr_x`

## Why use these wrappers

These helpers are useful because they:

- centralize common WordPress sanitizing and escaping patterns
- make intent explicit through the type name
- keep calling code shorter and more consistent

They are especially helpful in framework code and repeated theme logic.

## Sanitizing vs escaping

The difference remains the standard WordPress one:

- sanitize values when receiving or normalizing data
- escape values when outputting them

ReactWP does not change that rule.

It only gives you a shared API around it.

## Best practices

### Sanitize early

Normalize untrusted input before using it in business logic.

### Escape at output

Escape values as close as possible to the place where they are rendered.

### Use the narrowest type that matches the intent

Examples:

- use `text_field` for general text input
- use `url` for URLs
- use `attr` for HTML attribute output
- use `html` only when HTML is intentionally allowed

## Summary

ReactWP exposes typed sanitizing and escaping wrappers through:

- `rwp::sanitize()`
- `rwp::escape()`

They provide a consistent public API over common WordPress helpers while keeping the standard sanitize-first and escape-on-output discipline.

In short:

- sanitize incoming values
- escape outgoing values
- use the ReactWP wrappers when you want a shared project-level API
