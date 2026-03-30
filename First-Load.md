# First Load

This document explains the one-time first-load setup behavior provided by the ReactWP mu-plugin.

## Overview

ReactWP currently includes a first-load bootstrap routine.

Its goal is to initialize a newly prepared WordPress installation with a few opinionated defaults so the project starts in a usable state.

This is framework setup behavior, not a frontend route loader feature.

## Main file

The first-load logic lives in:

- `src/mu-plugins/plugins/reactwp/template/inc/firstload.php`

## Trigger condition

The routine checks the option:

- `rwp_firstload`

If this option is below `1`, ReactWP treats the site as not yet initialized and runs the setup routine once.

After that, it updates the option so the process does not repeat on every request.

## What the first-load setup does

The current first-load setup performs several actions:

- deletes default posts and pages
- creates a new home page
- sets the home page as a static front page
- updates the permalink structure
- flushes rewrite rules
- seeds default language options
- seeds a default theme location option

## Default content cleanup

The routine removes default posts and pages by querying:

- `post`
- `page`

with published and draft statuses, then deleting them.

This helps start the project from a cleaner base.

## Home page creation

The routine creates a default page and stores it as the static front page.

It also sets:

- `show_on_front = page`
- `page_on_front = <new page id>`

This establishes a standard project homepage setup immediately.

## Permalink setup

The routine sets the permalink structure to:

```txt
/%postname%/
```

Then it flushes rewrite rules.

This gives the project a cleaner URL structure from the start.

## Default language seed

The routine seeds default language data into the Site Settings options.

The current defaults are:

- English (`en`)
- French (`fr`)

This gives the framework an initial multilingual configuration to work with.

## Default theme location seed

The routine also seeds a default theme location option.

The current default creates a main menu location with localized names such as:

- `Main Menu`
- `Menu principal`

This makes the menu system usable immediately after initialization.

## Why this exists

This routine is useful because it turns a fresh WordPress install into something closer to a ready-to-develop ReactWP project.

It saves time on repetitive setup tasks and gives the framework a predictable starting state.

## Important note

This routine is opinionated.

It is meant as project bootstrap behavior, not as a generic WordPress convention.

If your project needs a different initialization strategy, this is one of the places to review.

## Summary

The ReactWP first-load routine is a one-time project bootstrap step.

It currently:

- cleans default content
- creates a homepage
- configures static front-page behavior
- sets clean permalinks
- seeds default language options
- seeds a default menu location
