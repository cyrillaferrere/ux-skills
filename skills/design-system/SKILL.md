---
name: design-system
description: Establish or refine design tokens, typography, spacing, color, component APIs and variants for consistent maintainable interfaces.
---

# Design System v1.0

## Method

- Inventory existing tokens, styles, components, variants and duplicated patterns. Reuse the product's brand and conventions; do not replace them with a generic aesthetic.
- Separate primitive values (palette, spacing scale, type scale, radii, elevation) from semantic tokens (surface, content, action, border, focus, status) and component aliases only when useful.
- Make hierarchy explicit through typography, spacing and layout before adding color or effects. Use a coherent scale without forcing all layouts into identical boxes.
- Specify component anatomy, accessible names, variants, sizes, states and interaction contracts. Document when each component is appropriate and when not to use it.
- Provide light/dark or high-contrast variants only as needed. Ensure meaningful contrast in every state and avoid color-only distinctions.
- Centralize reusable values and logic without premature abstractions. Prefer CSS variables and existing project conventions. Avoid adding dependencies solely for trivial styling.
- Establish migration strategy and a small set of representative screens for regression checks.

## Deliverables

Token inventory, component matrix, design rationale, usage examples, accessibility notes, migration plan and a list of unresolved decisions. See [DESIGN template](../../templates/DESIGN.md).
