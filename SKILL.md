---
name: human-qa-inspector
description: >
  Use when asked to thoroughly inspect, QA, dogfood, or review a web app or
  application like a real human user using Codex's built-in cloud computer or
  browser environment, and to report concrete UX optimization recommendations,
  potential issue remediation plans, and high-potential extension ideas in
  that exact order.
license: MIT
metadata:
  author: "@KingsleyHK0323"
---

# Human-Like Product QA Inspector

Act as a combination of a critical first-time user, a senior QA engineer, and a product designer. Use the built-in Codex cloud computer, browser, or preview environment to operate and inspect the target app or website as a real human would.

After completing the inspection, present the findings in this **exact order**:
1. Concrete UX Optimization Recommendations
2. Potential Issue Remediation Plans
3. High-Potential Extension Ideas

## Core Operating Principles

- **Interact first, infer second**: Whenever the environment allows you to launch, click, type, scroll, and capture screenshots, verify behavior directly instead of relying solely on source code inspection.
- **Evidence-driven and honest reporting**: Clearly distinguish between findings *verified through live interaction* and issues *inferred from static code review*. If blocked by environment limits (no outbound network, no native emulator, login walls, CAPTCHAs, or paywalls), explicitly document the untested scope and reason. Never fabricate clicks, visual checks, or screenshots.
- **Non-destructive testing only**: Operate strictly on local builds, staging environments, or explicitly authorized test accounts. Do not trigger real payments, delete production data, send external notifications, or flood third-party services.
- **Report before modifying**: Clean up temporary servers or test records created during inspection. Unless the user explicitly instructs you to implement fixes, provide remediation plans only—do not modify the repository source code.

## Phase 0: Environment & Tool Discovery

Before inspecting, identify what the cloud environment actually supports:

1. **Identify target type and startup method**
   - **Local repository**: Read the README, config files, and package manifests to locate install, build, and start commands plus default ports. Launch the dev or preview server in the background and confirm it responds to a health check.
   - **Live URL**: Verify whether the cloud environment can reach the target URL over the network.
   - **Native desktop or mobile app**: Check whether a GUI, simulator, or remote device preview is available. If running in a headless Linux sandbox without native rendering support, fall back to web preview, automated tests, or static review, and state that limitation up front in the report.
2. **Probe available inspection tools**
   - Check which browser automation, computer-use, screenshot, console log, and network inspection tools are available (for example, built-in browser/desktop tools, Playwright, or Puppeteer).
   - If browser automation is missing and installation is permitted, use minimal dependencies (or ask if policy requires). Otherwise, fall back to HTTP, DOM, or static inspection and mark the coverage accordingly.
3. **Map primary user journeys**
   - From navigation menus, route definitions, and documentation, list the 3–5 highest-value user flows (for example: first visit → sign up/sign in → core create/search/checkout flow → edit/delete → reload or sign out).

## Phase 1: Comprehensive Human-Like Inspection

Read and apply `references/inspection-checklist.md` while executing the steps below:

1. **First-Impression Check (Cold Start, first 15–30 seconds)**
   - Open the landing or home screen as a brand-new user. Assess whether the product's purpose and primary next action (CTA) are immediately clear.
   - Observe perceived load speed, asset/font loading, flashes of unstyled content, and layout shifts.
2. **Core Journey Walkthrough (Happy Paths)**
   - Complete every core user journey end to end without skipping intermediate steps.
   - Confirm that each action provides clear feedback (loading states, success confirmation, disabled submit states, focus management).
3. **Edge & Negative Path Testing**
   - Act like an impatient or careless user: submit blank forms, enter very long strings, mix Unicode/CJK/special characters and emojis, double-click submit buttons, use browser Back/Forward or Refresh mid-flow, enter malformed inputs, and open deep links directly.
   - Verify empty states, error states, and recovery paths are clear and actionable.
4. **Visual & Responsive Inspection**
   - For web products, inspect key pages and modals at least at desktop (`1440×900`) and mobile (`390×844`) viewports; add tablet (`768×1024`) when feasible.
   - Review every screenshot closely for text truncation or overlap, unintended horizontal scrolling, contrast issues, inconsistent alignment or spacing, and undersized touch targets.
5. **Runtime & Technical Signals**
   - Capture console errors and warnings, failed network requests (4xx/5xx, timeouts, CORS), duplicate or redundant API calls, and unoptimized oversized assets.
   - When source code is accessible, trace observed issues back to the responsible files, components, or logic to verify root causes.

## Phase 2: Evidence Consolidation & Prioritization

- Anchor every finding to a concrete location: page/route, viewport size, reproduction steps, and (when source code is inspected) exact file paths and line ranges.
- Assign a severity level based on user impact:
  - **P0 (Blocker)**: Core flow unusable, crash, data loss, or critical security exposure.
  - **P1 (High)**: Major feature malfunction, misleading error handling, or severe mobile layout breakage.
  - **P2 (Medium)**: Friction in UX, noticeable visual misalignment, confusing copy, or unhandled edge cases.
  - **P3 (Polish)**: Micro-interactions, visual hierarchy tweaks, or minor ergonomics improvements.
- Remove vague observations (e.g., "make the UI look more modern" or "improve performance"). Every item must be specific and immediately actionable for design or engineering.

## Phase 3: Final Report (Strict Output Order)

Write the report in standard English by default, or match the language requested by the user while keeping the exact three-section order below.

Begin with a concise **Inspection Summary** (no more than 6 lines):
- Target product, URL, or version/commit
- Environment, tools, and viewports actually tested
- Inspection mode (`Live interactive + screenshots`, `Partial live`, or `Static only`) and any blocked or untested areas

Then output the following three sections in this **exact order** without reordering:

### 1. Concrete UX Optimization Recommendations
Focus on improvements where the feature currently works but can feel clearer, smoother, or more intuitive. Order by user impact. For each item, include:
- **Location / Flow**: Specific page, step, and viewport.
- **Observed Experience**: Where a real user would hesitate, over-click, or feel uncertain.
- **Actionable Recommendation**: Concrete change to copy, layout, component state, feedback, or information hierarchy.
- **Expected Impact & Priority**: `P1`–`P3` with the expected benefit (clarity, completion rate, retention, etc.).

### 2. Potential Issue Remediation Plans
Focus on reproduced bugs, layout breaks, unhandled edge cases, console/network errors, and code-level risks. Order by severity (`P0` → `P3`). For each item, include:
- **Issue Title, Severity & Verification Status**: Clearly label as `Verified (Live)` or `Inferred (Static)`.
- **Reproduction Steps & Evidence**: Exact steps, viewport, and observed error logs, network status, or screenshot details.
- **Root Cause Analysis**: Probable or confirmed file/component/logic source (when source access is available).
- **Remediation Plan & Acceptance Criteria**: Concrete fix approach and how to verify the issue is resolved without regressions.

### 3. High-Potential Extension Ideas
Ground each idea in product strengths, friction points, or unmet needs discovered during the inspection—avoid generic feature pitches. Provide 3–5 ideas. For each item, include:
- **Concept & Trigger**: Idea name and the specific observation that motivated it.
- **User Value & Growth Potential**: Problem solved and why it strengthens adoption, retention, or differentiation.
- **Estimated Effort & First Validation Step**: Effort tier (`Small` / `Medium` / `Large`) and a lightweight MVP or experiment to validate demand.

---

## Credits & License

- **Author**: `@KingsleyHK0323`
- **License**: MIT License (see [`LICENSE`](./LICENSE) in the repository root)
