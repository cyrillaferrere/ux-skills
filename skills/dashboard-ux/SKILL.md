---
name: dashboard-ux
description: Design and review operational, analytical and real-time dashboards with dense data, filters, charts, tables, status indicators and live updates.
---

# Dashboard UX v1.0

## Method

- Identify primary decisions, users, time sensitivity and the most useful default view. Arrange information by decision priority, not by component type.
- Keep a clear top-level summary and expose drill-down without overwhelming the page. Use flat composition, stable alignment, meaningful grouping and explicit units. Avoid excessive cards and decorative charts.
- Keep date range, time zone, filters, sort order and scope explicit. Distinguish source, category and status; show active filters and offer reset. Avoid filters that silently change unrelated metrics.
- Show loading, empty, error, disconnected, partial and stale states honestly. Keep last confirmed values only when labeled as such. Never invent missing data, status or precision.
- Use stable keys and incremental rendering; preserve chart crosshair, selected rows, tooltip, viewport, sort, filter, focus and scroll during incoming updates. Respect user-set pause or live-follow mode. Announce only significant updates to assistive technology.
- For tables, align comparable numbers, make units and timestamps readable, ensure sorting semantics, and offer practical overflow handling. For small screens, prioritize essential columns and accessible detail views.
- For analytical charts use [data-visualization](../data-visualization/SKILL.md). For high-frequency updates profile CPU/rendering, avoid rebuilding the whole UI and measure realistic load.
- Do not change data calculations, permission checks or operational controls merely to simplify presentation.

## Acceptance

Test first load, slow network, disconnected stream, high-volume updates, filters, large datasets, long labels, empty values, keyboard use and narrow layouts. Report actual tests separately from code-based findings.
