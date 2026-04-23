## Role

`src/themes/reactwp/js/components/` contains the reusable React building blocks shipped with the starter.

These components are intentionally small. They are not a design system by themselves. Their job is to cover the core patterns ReactWP needs often:

- internal links with route prefetching
- button rendering
- rich text output
- content blocks
- media placeholders
- shell-level header and footer mounting

## Available Components

- `AppLink.jsx`
- `Audio.jsx`
- `Button.jsx`
- `Contents.jsx`
- `Footer.jsx`
- `Header.jsx`
- `Image.jsx`
- `RichText.jsx`
- `Video.jsx`
- `Wrapper.jsx`

## Component Categories

### Navigation and Actions

- `AppLink`
- `Button`

### Content Rendering

- `Contents`
- `RichText`
- `Wrapper`

### Media Placeholders

- `Image`
- `Video`
- `Audio`

### Shell Components

- `Header`
- `Footer`

## `AppLink`

`AppLink` is the base component for internal navigation.

It wraps `react-router-dom`'s `Link`, but also prefetches the next route on hover and focus through the loader runtime.

Use it when:

- you are linking to an internal route
- you want React navigation and transitions
- you want route prefetching

Example:

```jsx
import AppLink from '../components/AppLink';

const Example = () => {
    return <AppLink to="/">Home</AppLink>;
};
```

`to` can be:

- a string path
- a React Router location-like object

## `Button`

`Button` is the main action component.

It chooses the correct underlying element automatically:

- no `to` and no `href` -> renders a `<button>`
- external `href` -> renders a normal `<a>`
- internal `to` or `href` -> renders `AppLink`

Useful props:

- `to`
- `href`
- `text`
- `before`
- `after`
- `variant`
- `className`

Examples:

```jsx
<Button onClick={handleClick}>Open modal</Button>
```

```jsx
<Button to="/contact/" variant="primary">
    Contact us
</Button>
```

```jsx
<Button
    href="https://example.com"
    before="Read"
    after="now"
>
    External article
</Button>
```

Notes:

- `before` and `after` render on each side of the main label
- `text` and `children` are interchangeable, but `children` is usually more natural in JSX

## `Contents`

`Contents` is a convenience content block for common editorial layouts.

It can render:

- an uptitle
- a title
- a subtitle
- text
- a list of buttons

Useful props:

- `uptitle`
- `title`
- `subtitle`
- `text`
- `buttons`
- `titleTag`
- `className`

Example:

```jsx
<Contents
    uptitle="ReactWP"
    title="Project overview"
    subtitle="Start from a clean baseline"
    text="<p>Start by customizing your templates, site settings, and frontend runtime.</p>"
    buttons={[
        {
            text: 'Open home',
            to: '/'
        },
        {
            text: 'Open admin',
            href: '/wp-admin/',
            target: '_blank'
        }
    ]}
/>
```

Button objects are forwarded to `Button.jsx`. In practice, the most useful keys are:

- `text`
- `to`
- `url`
- `target`
- `new_tab`
- `before`
- `after`
- `variant`

## `RichText`

`RichText` is the simplest way to render a stored HTML string.

If `value` is a string, it is rendered with `dangerouslySetInnerHTML`.

If `value` is already a React node, it is rendered directly.

Example:

```jsx
<RichText
    className="copy"
    value="<p>This content comes from WordPress or ACF.</p>"
/>
```

Use it when you explicitly want raw HTML output.

## `Wrapper`

`Wrapper` renders a custom `<rwp-wrap>` element around `value`.

Example:

```jsx
<Wrapper value={text} />
```

This is mainly useful when the project styles or scripts rely on that wrapper element.

If you do not need that custom wrapper behavior, `RichText` is usually the simpler choice.

## `Image`, `Video`, and `Audio`

These components are placeholder containers, not classic media tags with `src` props.

They render the shell expected by the loader runtime:

- `Image` -> `.inner-img > .img`
- `Video` -> `.inner-video > .video`
- `Audio` -> `.inner-audio > .audio`

Example:

```jsx
<Image className="hero-media" />
```

These components make the most sense when your project uses ReactWP's critical or non-critical media pipelines.

They are useful because the loader can swap the placeholder with the real media node later, after preloading.

## `Header`

`Header` is a shell-level component rendered from React, but mounted outside the smoother through a portal.

It accepts:

- `show`
- `className`
- `mountId`

Important behavior:

- if `show` is `false`, it renders nothing
- if `show` is `true`, it portals into the element identified by `mountId`
- default `mountId` is `app-header`
- the mount node should live outside `#pageWrapper` and `#pageContent`

Example:

```jsx
<AppShell
    showHeader={true}
    headerProps={{
        className: 'site-header',
        mountId: 'app-header',
        navigation: runtime.navigation
    }}
>
    {children}
</AppShell>
```

If your header needs menu data, pass it through `headerProps`.

Unlike page templates, `Header` does not receive `navigation` automatically from the runtime.

Typical pattern:

```jsx
<AppShell
    showHeader={true}
    headerProps={{
        className: 'site-header',
        navigation: runtime.navigation,
        site: runtime.site
    }}
>
    {children}
</AppShell>
```

Then inside `Header.jsx`, forward that menu data to your own navigation component:

```jsx
const Header = ({ navigation = {}, ...props }) => {
    return (
        <header {...props}>
            <Navigation navigation={navigation} />
        </header>
    );
};
```

If you use a custom `mountId`, the matching node must exist in the PHP markup:

```php
<div id="my-header-mount"></div>
```

For the shell structure that makes this work, see [Theme Shell and Scroll](./theme-shell-and-scroll.md).

## `Footer`

`Footer` is simpler than `Header`.

It stays in the React tree and renders only when `show` is `true`.

Useful props:

- `show`
- `className`

Example:

```jsx
<AppShell
    showFooter={true}
    footerProps={{
        className: 'site-footer'
    }}
>
    {children}
</AppShell>
```

## Menu Consumption Example

ReactWP passes `navigation` into templates from the runtime shell.

That means a page template can render a menu directly from props:

```jsx
const ExampleTemplate = ({ navigation }) => {
    const items = navigation.primary || [];

    return (
        <nav>
            {items.map((item) => (
                <Button key={item.id} to={item.path}>
                    {item.label}
                </Button>
            ))}
        </nav>
    );
};
```

Each normalized item can include:

- `id`
- `label`
- `title`
- `url`
- `path`
- `target`
- `classes`
- `children`

If you need the full menu flow, see [Content and Menus](./content-and-menus.md).