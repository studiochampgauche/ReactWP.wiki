# Menus

This document explains how `rwp::menu()` works, how menu defaults behave, and how ReactWP handles theme locations through the admin setup.

## Overview

ReactWP exposes a menu helper through:

- `rwp::menu()`

It wraps WordPress menu rendering while adding project-level defaults and a small helper for mobile menu markup.

## Main files

The menu helper is exposed in:

- `src/mu-plugins/plugins/reactwp/template/init.php`

Its implementation lives in:

- `src/mu-plugins/plugins/reactwp/template/inc/utils.php`

Theme location setup is handled in:

- `src/mu-plugins/plugins/reactwp/template/inc/admin.php`

## `rwp::menu()`

The public helper is:

```php
rwp::menu($theme_location = null, $args = [])
```

Internally, it delegates to:

```php
ReactWP\Utils\Menu::get(...)
```

That method wraps:

- `wp_nav_menu(...)`

## Default behavior

The menu helper has a built-in default:

- `'echo' => false`

This means `rwp::menu()` returns markup by default instead of printing it immediately.

In the current project, additional defaults are also set in:

- `src/themes/reactwp/template/functions.php`

Current examples include:

- `container => null`
- `items_wrap => '<ul>%3$s</ul>'`

## Basic usage

Render a menu by theme location:

```php
echo rwp::menu('main_menu');
```

Pass additional WordPress menu args:

```php
echo rwp::menu('main_menu', [
    'menu_class' => 'main-nav'
]);
```

## `mobile_bars`

ReactWP adds a custom helper option called:

- `mobile_bars`

If this option is provided and greater than `0`, the helper appends a hamburger-style markup block after the menu items.

Example:

```php
echo rwp::menu('main_menu', [
    'mobile_bars' => 3
]);
```

This produces extra markup similar to:

```html
<div class="ham-menu">
    <div class="inner">
        <span></span>
        <span></span>
        <span></span>
    </div>
</div>
```

## Theme locations

ReactWP does not hardcode all theme locations directly in code.

Instead, it can register theme locations from admin-side option data.

This behavior lives in:

- `src/mu-plugins/plugins/reactwp/template/inc/admin.php`

The admin setup creates:

- a Site Settings options page
- a repeater field for theme locations

Those values are then used to call:

- `register_nav_menus(...)`

This means menu locations can be partially managed through the admin configuration layer.

## Language-aware location names

The admin setup also uses configured languages to create per-language menu location names such as:

- `name_fr`
- `name_en`

At runtime, the current language constant `CL` is used to choose the correct label for registered menus.

## Best practices

### Keep location slugs stable

Because templates and theme code may rely on theme location slugs, those slugs should remain predictable.

### Use `echo rwp::menu(...)` intentionally

Since the helper returns markup by default, remember to echo it when rendering.

### Use `mobile_bars` only when the markup convention is desired

This helper is convenient, but it should match the project's frontend structure.

## Summary

`rwp::menu()` is a wrapper around `wp_nav_menu(...)` with ReactWP defaults and a small helper for mobile menu markup.

It works together with the admin setup to support:

- theme locations
- language-aware menu labels
- stable markup defaults

In short:

- use `rwp::menu()` for project-friendly menu rendering
- use the admin configuration to manage theme locations
