## Entry Point

The main SCSS entry file is:

- `src/themes/reactwp/scss/default.scss`

## Structure

The default theme SCSS is organized into:

- `inc/` for permanent base rules and runtime-safe CSS
- `templates/` for page-level or screen-level styles that can be imported on demand

The main entry currently composes:

- `inc/_base.scss`

## What Lives Where

Typical responsibilities are:

- `inc/_base.scss`: resets, shell sizing, smooth-scroll states, and the CSS that should remain even if you remove the starter visuals
- `templates/*`: screen or page styles that can be imported directly from the matching React template

## Starter Visual Pack

The shipped `Default` and `NotFound` page visuals are grouped into:

- `src/themes/reactwp/scss/templates/reactwp.scss`

That file is imported directly by:

- `src/themes/reactwp/js/templates/Default.jsx`
- `src/themes/reactwp/js/templates/NotFound.jsx`

So if a project wants to remove or replace the shipped starter look, it can edit or delete one screen stylesheet without touching the permanent base entry.

## Critical Shell Styling

ReactWP also prints a small amount of critical shell CSS inline from:

- `src/themes/reactwp/template/functions.php`

That inline CSS exists to style:

- the page background
- `#loader`
- the shell containers needed before the compiled stylesheet is available

The rest of the theme styling comes from the compiled stylesheet asset.

## Output

Theme CSS is compiled as a real stylesheet asset, not only injected through JavaScript.

That makes the theme easier to cache, inspect, and reason about.

The default output path is:

- `dist/wp-content/themes/reactwp/assets/css/reactwp.min.css`

## Recommended Approach

- Keep the permanent reset and runtime CSS in `scss/inc/_base.scss`
- Keep starter-only colors and utility visuals out of the permanent base
- Keep page or screen-specific styles in `scss/templates/`
- Import screen styles from the React template that owns them when you want them to stay easy to remove
- Import new global partials through `default.scss`
- Avoid mixing runtime orchestration concerns into SCSS organization

This keeps styles easier to grow without turning the theme into one oversized stylesheet.