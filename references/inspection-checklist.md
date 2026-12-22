# Human-Like Product Inspection Checklist

## First Impression & Navigation
- Does the initial viewport immediately communicate what the product does and highlight a primary CTA?
- Is the navigation structure intuitive, with no dead links, 404s, misleading labels, or dead-end screens?
- Are terminology, button verbs, and tone consistent across screens?

## Core Interactions & Feedback
- Do submit, save, and delete actions provide immediate feedback and guard against accidental double submissions?
- Do async operations display clear loading indicators, and do failures explain what happened with a retry option?
- Is form validation timely and specific (identifying which field failed and how to fix it)?
- Does refreshing the page or opening a copied URL in a new tab preserve state cleanly or redirect safely?

## Edge Cases & Resilience
- Are empty states (first-time use, zero search results, cleared lists) helpful and action-oriented?
- Do long strings, CJK/Unicode text, emojis, or special characters break cards, tables, or buttons?
- Are destructive actions and unsaved-form exits protected by confirmation prompts?
- Does the app degrade gracefully on unauthorized access, expired sessions, or dropped connections?

## Visual Quality, Responsiveness & Accessibility
- Across desktop and mobile widths: check for horizontal overflow, truncated text, overlapping elements, and clipped modals.
- Check image aspect ratios, sharpness, and contrast ratios across light/dark surfaces.
- Confirm mobile touch targets are comfortable to tap and on-screen inputs remain visible with a virtual keyboard open.
- Basic accessibility: keyboard navigation (`Tab`, `Enter`, `Esc`), visible focus indicators, form labels, and image alt text.

## Runtime & Technical Health
- Console: check for uncaught exceptions, hydration mismatches, React/framework warnings, or noisy logs.
- Network: check for failed requests, slow blocking assets, duplicate API calls, or leaked sensitive fields in responses.
- Perceived smoothness: check for jank during scrolling, tab switching, modal transitions, or large list rendering.
