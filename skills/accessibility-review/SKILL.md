---
name: accessibility-review
description: Review web accessibility, keyboard navigation, focus, semantics, forms, contrast, reduced motion, touch targets, responsive reflow and screen reader behavior.
---

# Accessibility Review v1.0

Use WCAG 2.2 AA as a general review target unless the project specifies another standard. This is a practical checklist, not a certification or legal determination.

## Method

- Inspect headings, landmarks, labels, accessible names, alternative text and native control semantics. Prefer native HTML to custom ARIA widgets. Check meaningful reading and focus order.
- Use only a keyboard: verify Tab/Shift+Tab, activation, dismissal, visible focus, and modal focus management. Do not trap focus outside a true modal; restore focus after closing it.
- Verify contrast using actual foreground/background colors and relevant states. For WCAG AA, normal text generally needs 4.5:1 and large text 3:1; relevant non-text controls generally need 3:1. Check exceptions in the standard.
- Do not communicate status with color alone. Errors must identify the issue and provide actionable correction; associate errors with inputs.
- Check responsive reflow, zoom, text spacing, reduced-motion preferences and accessible target sizes. WCAG 2.2 AA Target Size (Minimum) is 24×24 CSS px, subject to exceptions; larger targets are preferable where practical.
- Verify status announcements and live-region restraint, especially for streams and rapidly refreshing content. Check accessible alternatives for charts and gestures.
- Use automated checks as a starting point, then manual keyboard and assistive-technology testing. Do not claim conformance solely from an automated score.

## Report

For each finding record page/component, evidence, user impact, related WCAG criterion if confirmed, severity, fix and retest. Distinguish measured contrast, tested behavior and inferred issues. See [references](../../references/README.md).
