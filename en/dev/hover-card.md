# HOVERCARD: Hover Card Implementation

## Intent

Implementation requirements for the shadcn/ui `hover-card` component, pinned to the registry source <https://ui.shadcn.com/r/styles/new-york-v4/hover-card.json> (MIT license, Copyright (c) 2023 shadcn).
The component is a thin styled wrapper over the Radix UI Hover Card primitive [[1]]; item numbering continues from the user file.

## Items

### HOVERCARD-9

The module shall export exactly three components, each wrapping the corresponding part of `HoverCardPrimitive` (the `HoverCard` namespace of the `radix-ui` package) and setting the listed `data-slot` value:

| Export | Wraps | `data-slot` |
| --- | --- | --- |
| `HoverCard` | `HoverCardPrimitive.Root` | `hover-card` |
| `HoverCardTrigger` | `HoverCardPrimitive.Trigger` | `hover-card-trigger` |
| `HoverCardContent` | `HoverCardPrimitive.Portal` wrapping `HoverCardPrimitive.Content` | `hover-card-portal` on the portal, `hover-card-content` on the content |

Each wrapper shall spread all remaining props onto its wrapped primitive.

Note: `Root` renders no DOM element of its own, so `data-slot="hover-card"` is a prop pass-through rather than a rendered attribute; `hover-card-trigger` and `hover-card-content` are observable in the DOM.

### HOVERCARD-10

`HoverCardContent` shall apply the default prop values `align="center"` and `sideOffset={4}`, and shall forward caller-supplied values for these props when provided.
Each wrapper shall accept the full prop surface of its Radix primitive (`React.ComponentProps<typeof HoverCardPrimitive.*>`), including `openDelay`, `closeDelay`, `open`, `defaultOpen`, and `onOpenChange` on the root, and `asChild` on the trigger and content [[1]].

### HOVERCARD-11

The component shall define no `cva` variant or size axes.
`HoverCardContent` shall compose its class attribute via `cn(<static class list>, className)` so that consumer-supplied classes are merged last and override conflicting utilities; the static class list shall be exactly:

```text
z-50 w-64 origin-(--radix-hover-card-content-transform-origin) rounded-md border bg-popover p-4 text-popover-foreground shadow-md outline-hidden data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=closed]:zoom-out-95 data-[state=open]:animate-in data-[state=open]:fade-in-0 data-[state=open]:zoom-in-95
```

### HOVERCARD-12

The content class list shall consume exactly the following semantic theme tokens:

| Class | Theme token |
| --- | --- |
| `bg-popover` | `--popover` |
| `text-popover-foreground` | `--popover-foreground` |
| `border` | `--border` |
| `rounded-md` | `--radius` |

The content shall take its transform origin from the Radix-provided CSS variable `--radix-hover-card-content-transform-origin`.

### HOVERCARD-13

The component shall declare exactly one npm dependency, `radix-ui`, and no registry dependencies (the registry item declares no `registryDependencies`).
The module shall import `cn` from `@/lib/utils` and shall begin with the `"use client"` directive.

### HOVERCARD-14

Where `HoverCardTrigger` or `HoverCardContent` is rendered outside a `HoverCard` root, the composition shall be invalid; both parts shall be rendered as descendants of `HoverCard`.
`HoverCardContent` shall render its content inside a Radix portal whose default container is `document.body` [[1]].
Where `asChild` is set on `HoverCardTrigger` or `HoverCardContent`, the wrapper shall render its child element in place of the default element while preserving the behavior, `data-slot`, and `data-state` attributes.

## References

[1]: https://www.radix-ui.com/primitives/docs/components/hover-card "Radix UI Primitives — Hover Card"
