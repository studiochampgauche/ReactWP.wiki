# Admin Setup

This document explains the admin-side setup added by the ReactWP mu-plugin, including options pages, framework field groups, and dynamic menu location registration.

## Overview

ReactWP's mu-plugin does more than expose helper functions.

It also sets up admin-side configuration used by the framework.

This includes:

- options pages
- language configuration
- theme location configuration
- media group configuration
- React template field setup

## Main file

The admin setup currently lives in:

- `src/mu-plugins/plugins/reactwp/template/inc/admin.php`

## Options pages

ReactWP currently adds two ACF options pages:

- `Site settings`
- `Theme settings`

These are intended to hold framework-level and project-level configuration values.

## Languages

The admin setup creates a `langs` repeater field on the Site Settings page.

Each language entry currently contains fields such as:

- `name`
- `code`

These values are later used by other parts of the framework, including:

- menu location labels
- SEO field generation
- multilingual content conventions

## Theme locations

The admin setup creates a `theme_locations` repeater on the Site Settings page.

Each theme location stores:

- a `slug`
- one or more language-aware names such as `name_fr` or `name_en`

These values are then used to call:

- `register_nav_menus(...)`

This means menu locations can be managed through options instead of being hardcoded only in PHP.

## Media groups configuration

The admin setup also creates:

- a global options field to choose which post types should receive the Media Groups field
- the actual `media_groups` field group for matching contexts

This applies to:

- posts
- pages
- users
- taxonomies
- selected custom post types

This is one of the bridges between the admin and the route-aware asset system.

## React template configuration

The admin setup also creates:

- a global options field to choose which post types should receive the React Template field
- the actual `react_template` field group for matching contexts

This lets the framework store frontend template intent directly in content contexts.

## Why this matters

These admin-side field groups are important because they feed several other systems:

- routes
- assets
- templates
- menus
- SEO

In other words, the admin setup is one of the configuration layers that makes the rest of ReactWP possible.

## Best practices

### Keep option values intentional

These options affect framework behavior, not only content display.

### Keep slugs stable

Theme location slugs and similar settings should remain predictable to avoid breaking templates and menus.

### Treat admin setup as framework configuration

These fields are closer to application setup than simple content editing.

## Summary

The ReactWP mu-plugin provides an admin configuration layer through ACF options pages and local field groups.

It currently handles:

- site settings
- theme settings
- language configuration
- theme location registration
- media group configuration
- React template configuration

In short:

- `ADMIN-SETUP.md` documents the framework configuration layer behind several other ReactWP systems
