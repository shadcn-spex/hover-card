# HOVERCARD: Hover Card

## Intent

This package pins the user-visible behavioral contract of the official shadcn/ui `hover-card` component [[1]], which wraps the Radix UI Hover Card primitive [[2]].
Source of truth: <https://ui.shadcn.com/r/styles/new-york-v4/hover-card.json>.
The upstream component is distributed under the MIT license, Copyright (c) 2023 shadcn.
A hover card lets sighted users preview content behind a link by hovering or focusing its trigger [[2]].

## Items

### HOVERCARD-1

Where a `HoverCard` root wraps a `HoverCardTrigger` and a `HoverCardContent`, the component shall render the trigger in the document as a link (`<a>`) element by default, carrying a `data-state` attribute whose value is `"open"` or `"closed"` according to the open state [[2]].
Where `forceMount` is not set, while the hover card is closed, the component shall not render the content element in the DOM.

### HOVERCARD-2

While the hover card is closed, when the mouse pointer enters the trigger and remains over it for the open delay (`openDelay` prop on `HoverCard`, default 700 ms [[2]]), the hover card shall open: the content element shall appear in the document with `data-state="open"`, and the trigger's `data-state` shall become `"open"`.
While the pointer has been over the trigger for less than the open delay, the content element shall not appear.

### HOVERCARD-3

While the hover card is open, when the pointer leaves both the trigger and the content and stays outside them for the close delay (`closeDelay` prop on `HoverCard`, default 300 ms [[2]]), the hover card shall close: the content element shall be removed from the DOM and the trigger's `data-state` shall become `"closed"`.
While the hover card is open, when the pointer moves from the trigger onto the content, the hover card shall remain open.

### HOVERCARD-4

The component shall implement the following keyboard behavior [[2]]:

| Key | Precondition | Observable outcome (shall) |
| --- | --- | --- |
| `Tab` / `Shift+Tab` | While the hover card is closed, when keyboard focus moves onto the trigger and the open delay elapses | The hover card shall open (content rendered with `data-state="open"`). |
| `Tab` / `Shift+Tab` | While the hover card is open, when keyboard focus moves off the trigger and the close delay elapses | The hover card shall close (content removed from the DOM). |
| `Enter` | Where the trigger renders its default link element with an `href`, while the trigger has keyboard focus | The trigger link shall be activated: the link emits a `click` event and navigation to its `href` is initiated. |
| `Escape` | While the hover card is open | The hover card shall close (content removed from the DOM, trigger `data-state="closed"`). |

### HOVERCARD-5

While the hover card is open, when a pointer-down occurs outside both the trigger and the content, the hover card shall close and the content shall be removed from the DOM.
While the hover card is open, when a pointer-down occurs inside the content, the hover card shall remain open.

### HOVERCARD-6

The hover card is a visual-only enhancement intended for sighted users; its content is not exposed to keyboard or screen-reader navigation [[2]].
The trigger shall not carry `aria-haspopup`, `aria-expanded`, or `aria-controls` attributes; the open state shall be exposed only through the `data-state` attributes on the trigger and content.
While the hover card is open, when keyboard focus moves off the trigger, the content shall not receive keyboard focus (the hover card closes instead, per [HOVERCARD-4](#hovercard-4)).

### HOVERCARD-7

Where no positioning props are set on `HoverCardContent`, while the hover card is open, the content shall render below the trigger with a 4 px gap, centered on the trigger, and shall carry `data-side="bottom"` and `data-align="center"`.
Where `side`, `align`, `sideOffset`, or `alignOffset` are set on `HoverCardContent`, while the hover card is open, the content shall render at the requested placement, and `data-side` / `data-align` shall reflect the placement actually rendered.
Where the requested placement would collide with the viewport boundary, while the hover card is open, the content shall shift or flip to remain fully visible, and `data-side` / `data-align` shall reflect the adjusted placement [[2]].
While the hover card is open, the content shall render as a 16 rem-wide panel with the popover background and foreground colors, a border, rounded corners, a drop shadow, and 1 rem padding, animating in with a fade-and-zoom keyed to `data-state="open"` and a directional slide keyed to `data-side`; while closing, it shall animate out with the corresponding `data-state="closed"` animation.

### HOVERCARD-8

Where the `defaultOpen` prop is set on `HoverCard` and `open` is not, the hover card shall render initially open and shall thereafter change state in response to the interactions in [HOVERCARD-2](#hovercard-2) through [HOVERCARD-5](#hovercard-5) (uncontrolled).
Where the `open` prop is provided on `HoverCard`, the rendered open state shall follow the prop value exclusively; when an interaction that would change the state occurs, the rendered state shall not change until the prop changes.
Where an `onOpenChange` handler is provided on `HoverCard`, when an interaction or elapsed delay would change the open state, the component shall call `onOpenChange` with the new boolean value.

## References

[1]: https://ui.shadcn.com/docs/components/radix/hover-card "shadcn/ui — Hover Card"
[2]: https://www.radix-ui.com/primitives/docs/components/hover-card "Radix UI Primitives — Hover Card"
