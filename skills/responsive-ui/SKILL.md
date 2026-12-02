---
name: responsive-ui
description: Design and review adaptive interfaces for desktop, tablet and mobile, including navigation, forms, dense data, touch and layout stability.
---

# Responsive UI v1.0

## Method

- Start from the user's tasks rather than fixed device mockups. Choose breakpoints where content no longer fits; use flexible sizing and container-aware layout where suitable.
- Preserve information hierarchy and navigation on narrow screens. Reflow content, prioritize essential fields and use accessible details or scrolling regions for genuinely two-dimensional data.
- Prefer logical CSS properties, fluid widths, min/max constraints and deliberate text wrapping. Avoid absolute positioning for content that must adapt.
- Reserve media and async-content dimensions to prevent layout shifts. Test long translated labels, missing media, large counts, dynamic text and browser zoom.
- Verify touch, pointer and keyboard interaction, focus visibility, scroll and safe-area behavior. Do not require hover for essential information; provide alternatives for gestures.
- For mobile-specific refinements read [mobile-native](../mobile-native/SKILL.md); for measured layout shift read [fix-layout-shift](../fix-layout-shift/SKILL.md).

## Acceptance

Check representative narrow, medium and wide widths (for example 320, 768 and 1440 CSS px), portrait/landscape, 200% zoom and larger text. Record actual device and browser coverage. Check horizontal overflow, clipped controls, modal height, sticky regions and interaction preservation.
