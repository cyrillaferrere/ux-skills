---
name: design-engineering
description: Guide professional web interface design, implementation and review; use for new features, redesigns, dashboard polish, interaction quality, responsive layouts and frontend acceptance.
---

# Design Engineering v1.0

Original library guidance, not an official Apple guide. Read the project instructions first; do not override existing requirements, business rules, permissions, branding or deployment gates.

## Workflow

1. Inspect the existing product, users, task frequency, constraints, data sources, technology and design tokens. Define the outcome and measurable acceptance criteria before changing code.
2. Establish information hierarchy, reading order, density, typography, spacing and visual states. Prefer direct composition to decorative cards. Keep common tasks within easy reach. Reuse existing patterns before adding new ones.
3. Design all relevant states: default, hover, pressed, focus, selected, disabled, loading, empty, error, partial and stale. Do not equate missing data with zero. Preserve selection, scroll and keyboard focus through refresh.
4. Motion must communicate feedback, continuity or change. No delay in critical actions. Prefer restrained, interruptible transitions and reduced-motion alternatives. Read [apple-design](../apple-design/SKILL.md), [emil-design-eng](../emil-design-eng/SKILL.md) and [animation-performance](../animation-performance/SKILL.md) when motion matters.
5. Check accessibility, responsiveness, extreme data and rendering performance. Use the relevant specialist skill instead of applying every skill by default.
6. Make reviewable changes and record rationale, files, tests, observed results and unresolved issues. Never claim a test or measurement not performed. No production deployment unless separately authorized.

## Specialist selection

- [design-system](../design-system/SKILL.md): tokens, typography, components and states.
- [dashboard-ux](../dashboard-ux/SKILL.md): dense operational and analytical interfaces.
- [data-visualization](../data-visualization/SKILL.md): truthful charts and tables.
- [accessibility-review](../accessibility-review/SKILL.md): accessible interaction and content.
- [responsive-ui](../responsive-ui/SKILL.md): adaptive layouts.
- [ux-audit](../ux-audit/SKILL.md): evidence-based assessment and prioritized fixes.

## Acceptance

- User task is clear and existing functionality remains intact.
- Visual hierarchy, interaction states and real-world content are checked.
- Keyboard, focus, reduced motion and responsive layouts are checked.
- No unauthorized access or disclosure; no changes to domain logic outside scope.
- Build, tests and visual checks are documented, including unverified items.
