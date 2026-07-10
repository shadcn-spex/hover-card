# HOVERCARD: Hover Card Acceptance Tests

## Intent

Acceptance tests for the shadcn/ui `hover-card` package (source: <https://ui.shadcn.com/r/styles/new-york-v4/hover-card.json>, MIT license).
Each item is a Given-When-Then case mapped to GEARS (Given → Where/While, When → When, Then → shall); item numbering continues from the dev file.

## Items

### HOVERCARD-15

Verifies: [HOVERCARD-1](../user/hover-card.md#hovercard-1), [HOVERCARD-9](../dev/hover-card.md#hovercard-9)

Where a `HoverCard` wrapping a `HoverCardTrigger` and a `HoverCardContent` is mounted with no props, when the initial render completes, the DOM shall contain the trigger as an `<a>` element with `data-state="closed"` and `data-slot="hover-card-trigger"`, and shall contain no element with `data-slot="hover-card-content"`.

### HOVERCARD-16

Verifies: [HOVERCARD-2](../user/hover-card.md#hovercard-2), [HOVERCARD-14](../dev/hover-card.md#hovercard-14)

Where the component is mounted with default delays, while the hover card is closed, when the mouse pointer enters the trigger and 700 ms elapse, the DOM shall contain a `data-slot="hover-card-content"` element portaled under `document.body` with `data-state="open"`, and the trigger's `data-state` shall equal `"open"`.
While only 500 ms have elapsed since the pointer entered the trigger, the content element shall not be present in the DOM.

### HOVERCARD-17

Verifies: [HOVERCARD-3](../user/hover-card.md#hovercard-3)

While the hover card is open, when the pointer moves from the trigger onto the content and rests there beyond the close delay, the content shall remain in the DOM with `data-state="open"`.
While the hover card is open, when the pointer leaves both the trigger and the content and 300 ms elapse, the content shall be removed from the DOM and the trigger's `data-state` shall equal `"closed"`.

### HOVERCARD-18

Verifies: [HOVERCARD-4](../user/hover-card.md#hovercard-4)

While the hover card is closed, when `Tab` moves keyboard focus onto the trigger and the open delay (default 700 ms) elapses, the content shall appear in the DOM with `data-state="open"`.
While the hover card is open and the trigger is focused, when `Tab` moves keyboard focus off the trigger and the close delay (default 300 ms) elapses, the content shall be removed from the DOM.

### HOVERCARD-19

Verifies: [HOVERCARD-4](../user/hover-card.md#hovercard-4)

Where the trigger renders its default link element with `href="/preview"`, while the trigger has keyboard focus, when `Enter` is pressed, the trigger link shall emit a `click` event and navigation to `/preview` shall be initiated.

### HOVERCARD-20

Verifies: [HOVERCARD-4](../user/hover-card.md#hovercard-4), [HOVERCARD-5](../user/hover-card.md#hovercard-5)

While the hover card is open, when `Escape` is pressed, the content shall be removed from the DOM and the trigger's `data-state` shall equal `"closed"`.
While the hover card is open, when a pointer-down occurs on an element outside both the trigger and the content, the content shall be removed from the DOM.
While the hover card is open, when a pointer-down occurs inside the content, the content shall remain in the DOM with `data-state="open"`.

### HOVERCARD-21

Verifies: [HOVERCARD-6](../user/hover-card.md#hovercard-6)

Where the component is mounted, when the trigger element is inspected, it shall carry none of the attributes `aria-haspopup`, `aria-expanded`, or `aria-controls`.
While the hover card is open, when `Tab` is pressed with focus on the trigger, the active element shall not be inside the content element (the hover card closes instead).

### HOVERCARD-22

Verifies: [HOVERCARD-7](../user/hover-card.md#hovercard-7), [HOVERCARD-10](../dev/hover-card.md#hovercard-10)

Where `HoverCardContent` receives no positioning props and unobstructed viewport space exists below the trigger, while the hover card is open, the content shall carry `data-side="bottom"` and `data-align="center"`, and the gap between the trigger's bottom edge and the content's top edge shall equal 4 px.
Where `HoverCardContent` receives `side="right"` and unobstructed space exists to the right of the trigger, while the hover card is open, the content shall carry `data-side="right"`.

### HOVERCARD-23

Verifies: [HOVERCARD-8](../user/hover-card.md#hovercard-8)

Where `HoverCard` is mounted with `defaultOpen` and no `open` prop, when the initial render completes, the content shall be present in the DOM with `data-state="open"`.
Where `HoverCard` is mounted with `open={false}` and an `onOpenChange` spy, when the pointer hovers the trigger beyond the open delay, the content shall remain absent from the DOM and the spy shall have been called with `true`.
Where `HoverCard` is mounted with `open={true}`, when the initial render completes without any interaction, the content shall be present in the DOM with `data-state="open"`.

### HOVERCARD-24

Verifies: [HOVERCARD-11](../dev/hover-card.md#hovercard-11), [HOVERCARD-12](../dev/hover-card.md#hovercard-12)

While the hover card is open with no `className` supplied, the content element's class list shall include `z-50`, `w-64`, `rounded-md`, `border`, `bg-popover`, `p-4`, `text-popover-foreground`, `shadow-md`, and `origin-(--radix-hover-card-content-transform-origin)`.
Where `HoverCardContent` receives `className="w-80"`, while the hover card is open, the content element's class list shall include `w-80` and shall not include `w-64`.
