---
name: catalog-perf-a11y-audit
description: Audit a local web catalog or product-list URL for performance and accessibility. Use when asked to take a full-page screenshot, count products, inspect console/network/perf signals, identify pagination/image/request issues, and file a GitHub issue with findings.
---

# Catalog Perf A11y Audit

## Overview

Perform a quick, repeatable audit of a local catalog page: capture evidence, collect basic performance signals, and file a GitHub issue with prioritized findings.

## Workflow

### 1. Inputs and setup

- Expect a single URL for a local web server that renders a list/grid of products.
- Use the playwright-skill for browser automation and screenshots.
- If the product card selector is ambiguous, ask for a CSS selector or data-testid.

### 2. Capture evidence

- Take a full-page screenshot and save it to a predictable path (e.g., `/tmp/catalog-audit-full.png`).
- Count the number of products displayed:
  - Prefer a repeated product card selector (`[data-testid*=product]`, `.product`, `.product-card`, `article`, `.card`).
  - Validate by checking each item contains a title, price, and image.
- Record the product count in the findings.

### 3. Console, network, performance

Use Playwright instrumentation to mirror DevTools:

- **Console errors**: capture `page.on('console')` entries with type `error` and `page.on('pageerror')`.
- **Network requests**: count `request` events, and separately count failed responses (status >= 400).
- **Load timing**: capture the `performance.getEntriesByType('navigation')` duration. If missing, measure elapsed time from `page.goto` start to `load`.

### 4. Performance issues to assess

- **Pagination/infinite scroll**: if all products load at once with no pagination, note the risk.
- **Image optimization**: flag large images, missing `loading="lazy"`, or missing `srcset`/`sizes` when many thumbnails are visible.
- **Unnecessary requests**: flag repeated requests for the same asset, large vendor bundles, or third-party calls not needed for a local catalog.

### 5. Accessibility issues to assess

- **Missing alt text**: any product image without `alt` or with empty `alt`.
- **Color contrast**: visually inspect for low-contrast text (light gray on white, pastel on light backgrounds). If unsure, call out as suspected.
- **Vague labels**: buttons/links labeled "Click here", icon-only buttons without accessible name, or repeated identical labels with no context.

### 6. File the GitHub issue

Create a GitHub issue titled **"Catalog performance and accessibility issues"** with:

- **Screenshots attached** (full-page screenshot at minimum).
- **List of specific problems** found, grouped by Performance and Accessibility.
- **Severity**: Medium.
- **Labels**: `performance`, `accessibility`, `enhancement`.

Use the configured GitHub tooling for the repo (auto-config is assumed). Include metrics: product count, total requests, failed requests, and load time.

## References

- See `references/audit-template.md` for a concise checklist and issue template.
