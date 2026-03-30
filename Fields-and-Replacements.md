# Fields and Replacements

This document explains how `rwp::field()` works and how ReactWP's field replacement system behaves in PHP and REST output.

## Overview

ReactWP uses ACF as a major content source and wraps `get_field(...)` through:

- `rwp::field()`

It also adds a replacement system that can transform strings and arrays by replacing custom tokens.

This makes field access more consistent across:

- PHP templates
- route payload generation
- REST responses
- option values

## Main files

The main field logic lives in:

- `src/mu-plugins/plugins/reactwp/template/inc/utils.php`
- `src/mu-plugins/plugins/reactwp/template/init.php`

## `rwp::field()`

The public helper is:

```php
rwp::field($field, $id = false, $format = true, $escape = false)
```

It delegates to:

```php
ReactWP\Utils\Field::get(...)
```

Internally, it wraps:

```php
get_field($field, $id, $format, $escape)
```

## Basic usage

Examples:

```php
rwp::field('page_title', $post_id);
rwp::field('seo', $post_id);
rwp::field('langs', 'option');
rwp::field('media_groups', 'user_4');
```

This helper is useful for:

- posts
- pages
- custom post types
- users
- taxonomy terms
- options

## IDs and contexts

Typical IDs include:

- a post ID such as `12`
- a user context such as `'user_4'`
- a term context such as `'term_7'`
- the options page context `'option'`

This matches the way ReactWP already builds route payloads for posts, users, and terms.

## `$format`

The `$format` argument is passed to ACF.

Example:

```php
rwp::field('hero_image', $id, true);
rwp::field('hero_image', $id, false);
```

If `$format` is `false`, ReactWP still applies field replacements when a value exists.

That means you can opt out of ACF formatting while still benefiting from token replacement behavior.

## `$escape`

The `$escape` argument is also passed through to ACF's `get_field(...)`.

Use it if your ACF setup expects escaping behavior at field retrieval time.

## Replacement system

ReactWP provides a string replacement system through:

- `ReactWP\Utils\Field::replace()`
- `ReactWP\Utils\Field::remove()`
- `ReactWP\Utils\Field::clear()`
- `ReactWP\Utils\Field::apply_replacement()`

The replacement system is stored in:

- `ReactWP\Utils\Field::$replacements`

## Why replacements exist

This system allows reusable placeholders to be stored in content and resolved later.

Typical use cases include:

- site name tokens
- year tokens
- domain tokens
- globally shared content snippets

In the current project, ReactWP already sets replacements such as:

- `{Y}`
- `{SITE_NAME}`
- `{SITE_DOMAIN}`

## Adding replacements

You can add a single replacement:

```php
\ReactWP\Utils\Field::replace('{SITE_NAME}', 'My Site');
```

Or multiple replacements at once:

```php
\ReactWP\Utils\Field::replace(
    ['{Y}', '{SITE_NAME}'],
    [date('Y'), 'My Site']
);
```

## Removing replacements

You can remove one or more replacements:

```php
\ReactWP\Utils\Field::remove('{SITE_NAME}');
```

```php
\ReactWP\Utils\Field::remove(['{Y}', '{SITE_NAME}']);
```

## Clearing replacements

You can reset the full replacement map with:

```php
\ReactWP\Utils\Field::clear();
```

## Applying replacements manually

You can manually apply replacements to a value:

```php
\ReactWP\Utils\Field::apply_replacement($value);
```

This supports:

- strings
- arrays

For arrays, ReactWP recursively replaces string values inside nested arrays.

## Automatic replacement hooks

ReactWP also applies the replacement system automatically through:

- `acf/format_value`
- `acf/rest/format_value_for_rest`

These hooks are registered in:

- `src/mu-plugins/plugins/reactwp/template/init.php`

This means replacements are not only useful in manual PHP calls.

They also affect:

- ACF values returned in PHP
- ACF values returned through REST formatting

## Best practices

### Use replacements for stable global tokens

Good candidates are values that should stay centralized and reused.

### Keep replacement names explicit

Tokens such as `{SITE_NAME}` are easier to maintain than vague placeholders.

### Avoid turning replacements into business logic

Use replacements for content substitution, not for complex conditional rules.

### Keep context IDs clear

Use the correct field context for posts, users, terms, and options so field lookups stay predictable.

## Summary

ReactWP's field helper is more than a simple `get_field(...)` wrapper.

It provides:

- a consistent public helper through `rwp::field()`
- support for post, user, term, and option contexts
- optional access to formatted or unformatted ACF values
- a reusable replacement system that works in both PHP and REST flows

In short:

- use `rwp::field()` to read ACF values
- use the replacement API to define reusable content tokens
