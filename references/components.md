# Component craft

Use this reference for toasts, drawers or sheets, command menus, dialogs, theme switching, and adjacent UI primitives.

## Shared component standard

Every primitive needs more than its happy-path rendering:

- semantic role and accessible name;
- keyboard and pointer behavior;
- focus entry, containment where required, and focus restoration;
- cancellation and interruption;
- touch and visual-viewport behavior where relevant;
- reduced-motion treatment;
- stacking and portal strategy;
- scroll ownership and body lock;
- content extremes and localization;
- state feedback that does not depend on animation alone.

Prefer a mature accessible primitive for dialog semantics, roving focus, or focus trapping, then design the product-specific behavior on top. A familiar library does not remove the need to verify the composed result.

## Toasts

### Behavior

- Use transitions rather than fixed keyframes for stack position, scale, and gap. New toasts can arrive before older motion finishes, so transforms must retarget from the current state.
- Derive stack position from each toast's index, actual height where needed, and gap. Avoid magic offsets that fail with multiline content.
- Keep the newest or most relevant item visually clear; do not make hidden stack items reachable in an impossible focus order.
- Pause a lifetime while the pointer is over the stack, focus is within an actionable toast, or the document is hidden when that matches product expectations.
- Support dismissal by control and keyboard. Swipe may be an enhancement, never the only dismissal path.

### Swipe dismissal

- Follow the pointer immediately.
- Apply resistance in the non-dismiss direction instead of a hard stop.
- Consider both distance and velocity on release.
- Snap back if neither threshold is met.
- Preserve an undo path for meaningful consequences.

### Accessibility

Choose announcement behavior by urgency. Avoid making every toast an assertive interruption. Actionable toasts need reachable controls, enough lifetime, and focus behavior that does not steal focus unexpectedly.

## Drawers and sheets

### Foundation

Treat a modal drawer as a dialog with a draggable surface, not merely a translated div. Preserve title and description semantics, focus management, portal placement, overlay behavior, and dismissal controls.

### Direct manipulation

- Write the moving transform on the sheet itself. Per-frame inherited CSS custom-property updates can trigger descendant style recalculation.
- Track from gesture origin and maintain pointer offset.
- Apply damping beyond the open boundary.
- Let velocity influence the release target while keeping snap behavior predictable.
- Ignore extra touches during a single-touch drag to prevent jumps.

### Scroll arbitration

Drag the sheet only when its scrollable content is at the relevant boundary. Allow for momentum overscroll and a short stabilization window so fast scrolling does not accidentally turn into dragging.

### Snap points and viewport

- Use fractional or fixed snap points according to the content. Fixed values are useful when a control must remain equally exposed on different screens.
- Use the Visual Viewport API when the software keyboard changes the usable viewport.
- Test a physical phone or platform simulator. Desktop responsive mode does not reproduce touch physics, scroll locking, browser chrome, or keyboard behavior.

Large sheets can reasonably animate longer than small popovers. Timing should reflect travel and platform expectations, not a universal under-300-ms rule.

## Command menus

### Core behavior

- Open immediately from its keyboard shortcut. A high-frequency keyboard path should not wait for an entrance animation.
- Filter as the person types; preserve a clear active item and report result state accessibly.
- Show shortcuts alongside commands when useful.
- Keep the results area at a stable height or otherwise prevent the surrounding surface from jumping between pages and result counts.
- Support Arrow keys, Enter, Escape, and a deliberate loop policy.

### Nested pages

Commands ending in a continuation can open another page of choices. Show breadcrumbs or another visible location cue. Escape and Backspace on an empty query should move up one page; clicking the root crumb should return home.

### Architecture and scale

Compound-component APIs can keep all items mounted in the component tree even when only a few remain in the DOM after filtering. Test with the real command count. For thousands of items, measure allocation, filtering, and rendering; consider virtualization or a data-first architecture if the primitive's model cannot scale.

The component should not decide the global keybinding context for the product. Avoid opening while the person is typing into an incompatible field or when a more specific shortcut owns the event.

## Modals and dialogs

### Stacking

Create a deliberate stacking context or portal layer for application overlays. A very high z-index cannot escape an ancestor stacking context, so solve the layer architecture rather than escalating numbers.

### Focus contract

On open:

1. Save the previously focused element.
2. Move focus to an appropriate first or default control.
3. Keep Tab and Shift+Tab inside the dialog.
4. Make Escape and an explicit close control work unless the task requires a stricter pattern.

On close, restore focus to the opener when it still exists and is usable. A `role="dialog"` does not implement any of this by itself.

### Scroll and viewport

- Lock background scroll without breaking iOS touch behavior.
- Keep the dialog usable at 200% zoom and with the on-screen keyboard open.
- Ensure the close control remains reachable with long content.
- Do not let focusable background elements become reachable while the modal is active.

## Theme switching

### First paint

Resolve a stored or system theme before the first visible paint. When server rendering cannot know the preference, use a small blocking initialization strategy that sets the root attribute or class before content appears. Prevent hydration mismatches by avoiding theme-dependent client rendering until mounted or by rendering a stable placeholder.

Default to the system preference unless product requirements say otherwise. Persist explicit choice and keep tabs synchronized where expected.

### The toggle

Do not transition every color independently during a theme swap. Different durations and unsupported properties create a visible smear. Temporarily disable transitions for the swap, force the new styles to apply, then restore transitions.

Keep native controls aligned with the selected color scheme. Verify images, icons, syntax themes, shadows, and favicons; a theme is broader than background and text colors.

### Verification

Replay initial load with:

- no saved preference;
- a saved preference different from the server default;
- the operating-system theme changed;
- JavaScript delayed;
- reduced motion enabled.

The correct theme should be visible from the first content paint without a hydration warning.
