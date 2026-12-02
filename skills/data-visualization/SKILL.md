---
name: data-visualization
description: Select and audit charts, tables and quantitative encodings for honest comparisons, trends, distributions, financial data, missing values and accessible interpretation.
---

# Data Visualization v1.0

## Method

1. Establish the question, source, denominator, units, aggregation interval, time zone and uncertainty. Distinguish actual, estimated, simulated and forecast data.
2. Choose a chart for the task: line for ordered time trends; bars for category comparison; scatter for relationships; histogram for distribution; table for exact values. Use a pie only for a small meaningful parts-of-whole comparison.
3. Use a zero baseline for magnitude-encoded bars. For lines, a narrower domain can be useful but label it clearly. Avoid arbitrary dual axes, 3D perspective, excessive precision and misleading scales. Clearly explain logarithmic or normalized scales.
4. Keep chronological order and true time spacing where intervals differ. Do not interpolate across missing observations unless justified and visibly identified. Treat zero, missing, stale and suppressed values separately.
5. Make units, legend, axis labels, dates, source and relevant reference lines legible. Never use color alone. Offer exact-value access and an accessible textual or tabular alternative when appropriate.
6. For interactive charts: readable crosshair and tooltip, explicit zoom and reset, stable selection across updates, keyboard access or an equivalent alternative. Avoid animating changes through fictitious intermediate values where precision matters.

## Acceptance

Reconcile plotted values against source data and test axis limits, missing points, extreme ranges, duplicate times, time-zone boundaries, small screens and color-independent interpretation. Record any unverified calculations.
