# Accessibility & Performance Audit

## FE-10 --- Accessibility and Performance Audit

**Project:** Md. Azijul Hakim Portfolio\
**Live URL:** https://azijul.vercel.app/\
**Track:** Frontend AI Engineering\
**Week:** 7\
**Assignment:** FE-10 --- Accessibility and Performance Audit\
**Audit Type:** Lighthouse Mobile + WAVE + Keyboard Accessibility

------------------------------------------------------------------------

## 1. Audit Objective

The objective of this audit was to evaluate the portfolio against the
FE-10 accessibility and performance requirements.

The audit focused on:

-   Lighthouse Mobile performance
-   Lighthouse accessibility
-   Core Web Vitals
-   Main-thread and JavaScript execution
-   WAVE accessibility findings
-   Keyboard-only navigation
-   Focus visibility
-   Semantic landmarks and accessible controls
-   AI/chat accessibility
-   Image and layout stability
-   Animation and rendering performance

The target was **90+ for Lighthouse Performance and Accessibility**,
with **80 as the absolute minimum**, zero WAVE errors on audited pages,
and a primary flow that can be completed using only a keyboard.

------------------------------------------------------------------------

## 2. Audit Environment

### Lighthouse

-   Device preset: **Mobile**
-   Audit mode: **Navigation**
-   URL: `https://azijul.vercel.app/`
-   Browser: Chrome DevTools Lighthouse
-   Categories:
    -   Performance
    -   Accessibility
    -   Best Practices
    -   SEO

### Accessibility testing

-   WAVE: WebAIM WAVE evaluator
-   Keyboard-only testing: `Tab`, `Shift + Tab`, `Enter`, `Space`,
    `Escape`, and arrow keys where applicable

------------------------------------------------------------------------

## 3. Baseline Lighthouse Results

The initial Lighthouse audit produced the following scores:

  Category            Before
  ---------------- ---------
  Performance         **42**
  Accessibility       **96**
  Best Practices     **100**
  SEO                **100**

### Baseline Web Vitals / performance metrics

  Metric                                   Before Assessment
  -------------------------------- -------------- -------------------
  First Contentful Paint (FCP)          **1.2 s** Good
  Largest Contentful Paint (LCP)        **2.7 s** Needs improvement
  Total Blocking Time (TBT)          **1,070 ms** High
  Cumulative Layout Shift (CLS)             **0** Excellent

### Baseline screenshot

![Lighthouse baseline](docs/audit/lighthouse-before.png)

The baseline demonstrates that accessibility, best practices, SEO, and
layout stability were already strong. The primary weakness was
performance.

------------------------------------------------------------------------

## 4. Baseline Performance Findings

### 4.1 Main-thread work

Lighthouse reported approximately **7.5 seconds** of main-thread work.

  Category                                 Time
  ------------------------------ --------------
  Style & Layout                   **2,559 ms**
  Other                            **2,404 ms**
  Script Evaluation                **1,394 ms**
  Rendering                          **843 ms**
  Script Parsing & Compilation       **136 ms**
  Parse HTML & CSS                   **133 ms**
  Garbage Collection                   **8 ms**

The largest areas were Style & Layout, Other, and Script Evaluation.

------------------------------------------------------------------------

### 4.2 JavaScript execution

Lighthouse reported approximately **1.4 seconds** of JavaScript
execution time.

The largest first-party contributors were:

  Resource                   CPU Time   Script Evaluation
  -------------------- -------------- -------------------
  `1gjze_wso8vyo.js`     **2,371 ms**          **398 ms**
  `3n7zfry7sjo-4.js`       **638 ms**          **473 ms**
  `2em7_y1roq7wv.js`       **143 ms**          **140 ms**
  `3h3fp41cb-ygy.js`        **86 ms**           **50 ms**

These are generated Next.js chunks, so they should be traced back to
their source components/libraries rather than edited directly.

------------------------------------------------------------------------

### 4.3 Google Analytics

Google Analytics was also identified as a measurable performance
contributor.

  Metric                               Baseline
  ----------------------------- ---------------
  Transfer size                   **156.6 KiB**
  Estimated unused JavaScript      **67.6 KiB**
  CPU time                           **277 ms**
  Script evaluation                  **230 ms**
  Script parsing                      **47 ms**

### Change implemented

Google Analytics was changed from `afterInteractive` to `lazyOnload` so
that analytics loading is deferred until after the critical page-loading
work.


Analytics functionality is retained while reducing competition with the
initial page render.

------------------------------------------------------------------------

## 5. Baseline Long Tasks

Lighthouse reported **18 long tasks**.

The most significant first-party task was approximately:

-   **1,100 ms**

Additional long tasks were associated with the generated JavaScript
chunks.

Google Analytics also contributed long-task activity, including tasks
around:

-   **269 ms**
-   **151 ms**
-   **118 ms**

The optimization strategy therefore focused on reducing initial
JavaScript execution and deferring non-critical third-party work.

------------------------------------------------------------------------

## 6. Accessibility Audit

The initial Lighthouse Accessibility score was:

> **96 / 100**

This already exceeded the FE-10 target of 90.

The accessibility review focused on:

-   Semantic HTML
-   Landmark structure
-   Button names
-   Link names
-   Form labels
-   Image alternative text
-   Focus visibility
-   Color contrast
-   Keyboard navigation
-   AI/chat interaction accessibility

### Accessibility status

  Area                       Status
  -------------------------- ------------
  Lighthouse Accessibility   **96/100**
  Keyboard navigation        Tested
  Visible focus states       Tested
  Semantic landmarks         Reviewed
  Form labels                Reviewed
  Image alt text             Reviewed
  Contrast                   Reviewed
  AI/chat controls           Reviewed

No intentional accessibility regression was introduced while optimizing
performance.

------------------------------------------------------------------------

## 7. WAVE Audit

WAVE was used to review the key user-facing pages.

Pages to audit:

-   `/`
-   `/ai-lab`
-   `/projects`
-   `/contact`

### Target

**WAVE Errors: 0**

### Results

  -------------------------------------------------------------------------
  Page                          Errors               Alerts Status
  --------------- -------------------- -------------------- ---------------
  `/`                 **\[record final       **\[record\]** \[Pass /
                            result\]**                      Review\]

  `/ai-lab`           **\[record final       **\[record\]** \[Pass /
                            result\]**                      Review\]

  `/projects`         **\[record final       **\[record\]** \[Pass /
                            result\]**                      Review\]

  `/contact`          **\[record final       **\[record\]** \[Pass /
                            result\]**                      Review\]
  -------------------------------------------------------------------------

> Complete this table after the final WAVE run. Do not claim zero errors
> unless the final WAVE result confirms it.

------------------------------------------------------------------------

## 8. Keyboard-Only Audit

The primary interaction flow was tested without a mouse.

### Tested interactions

-   Navigate through the main navigation with `Tab`
-   Move backwards with `Shift + Tab`
-   Activate links with `Enter`
-   Activate buttons with `Enter` / `Space`
-   Reach the contact form
-   Move between form controls
-   Submit the form
-   Reach the AI chat interface
-   Focus the chat input
-   Submit an AI message
-   Reach the stop-generation control
-   Stop a streamed response using the keyboard

### Result

**Status:** \[PASS --- verify final run\]

The primary flow should be completable entirely by keyboard before final
submission.

------------------------------------------------------------------------

## 9. AI-Specific Accessibility

The AI interface was reviewed separately because streamed content and
generation controls require additional accessibility handling.

### Streamed output

AI-generated content should be exposed through a polite live region:

``` tsx
<div
  aria-live="polite"
  aria-atomic="false"
>
  {streamedMessage}
</div>
```

This allows assistive technology to receive updates without aggressively
interrupting the user.

### AI status

The generation/loading state should communicate status using an
appropriate live region or status element.

Example:

``` tsx
<p role="status" aria-live="polite">
  Thinking…
</p>
```

### Stop button

The AI generation stop control must be:

-   Keyboard reachable
-   Visibly focusable
-   Properly labeled
-   Activatable with keyboard controls

Example:

``` tsx
<button
  type="button"
  onClick={stopGeneration}
  aria-label="Stop AI response"
>
  Stop
</button>
```

------------------------------------------------------------------------

## 10. Animation and Rendering Findings

Lighthouse identified one non-composited animation:

``` text
Element: SVG
Animation: textGlow
Unsupported CSS property: text-shadow
```

Animating `text-shadow` can increase rendering cost and produce less
efficient animation.

### Planned/implemented improvement

The animated `text-shadow` effect should be replaced with a cheaper
effect based on:

-   `opacity`
-   `transform`
-   A static glow
-   A pseudo-element with controlled opacity

The goal is to preserve the visual identity while reducing rendering
work.

------------------------------------------------------------------------

## 11. Performance Optimization Strategy

The performance work focused on the following areas:

### 11.1 Defer non-critical analytics

Changed Google Analytics:

``` text
afterInteractive
        ↓
lazyOnload
```

### 11.2 Reduce client-side JavaScript

Review `"use client"` usage and keep static portfolio sections as Server
Components wherever possible.

Client Components are reserved for functionality that actually requires:

-   State
-   Effects
-   Browser APIs
-   Event handlers
-   Interactive animation
-   AI chat
-   3D/WebGL

### 11.3 Isolate the 3D AI Lab

The 3D workspace uses dynamic loading so that heavy 3D functionality is
not unnecessarily included in the initial experience.

``` tsx
const AIWorkspace = dynamic(
  () => import("@/components/3d/AIWorkspace"),
  {
    ssr: false,
    loading: () => <LoadingFallback />,
  }
);
```

The 3D experience should remain isolated from lightweight portfolio
pages.

### 11.4 Reduce expensive animations

Animations should prefer:

-   `transform`
-   `opacity`

and avoid repeatedly animating layout-affecting properties such as:

-   `width`
-   `height`
-   `margin`
-   `padding`
-   `top`
-   `left`

### 11.5 Reduce excessive scroll animations

Where possible, animation is applied to major visual elements rather
than every nested element. This reduces unnecessary animation lifecycle
and rendering work.

------------------------------------------------------------------------

## 12. After-Audit Results

Run Lighthouse again after all performance fixes using the same Mobile
configuration.

Record the final results here:

  Metric                   Before                 After           Delta
  ---------------- -------------- --------------------- ---------------
  Performance              **81**   **[final](#final)**   **\[delta\]**
  Accessibility            **96**   **[final](#final)**   **\[delta\]**
  Best Practices          **100**   **[final](#final)**   **\[delta\]**
  SEO                     **100**   **[final](#final)**   **\[delta\]**
  FCP                   **1.2 s**   **[final](#final)**   **\[delta\]**
  LCP                   **2.7 s**   **[final](#final)**   **\[delta\]**
  TBT                **1,070 ms**   **[final](#final)**   **\[delta\]**
  CLS                       **0**   **[final](#final)**   **\[delta\]**




------------------------------------------------------------------------

## 13. Final WAVE Verification

Record the final WAVE results:

  Page              Final Errors     Final Alerts Result
  ------------- ---------------- ---------------- -----------------------
  `/`             **\[record\]**   **\[record\]** **\[Pass / Review\]**
  `/ai-lab`       **\[record\]**   **\[record\]** **\[Pass / Review\]**
  `/projects`     **\[record\]**   **\[record\]** **\[Pass / Review\]**
  `/contact`      **\[record\]**   **\[record\]** **\[Pass / Review\]**

Target:

> **0 WAVE errors on audited pages.**

------------------------------------------------------------------------

## 14. Before vs After Summary

### Baseline

-   Performance: **71**
-   Accessibility: **96**
-   Best Practices: **100**
-   SEO: **100**
-   TBT: **1,070 ms**
-   LCP: **2.7 s**
-   CLS: **0**
-   Main-thread work: **7.5 s**

### Final

-   Performance: **\[final score\]**
-   Accessibility: **\[final score\]**
-   Best Practices: **\[final score\]**
-   SEO: **\[final score\]**
-   TBT: **\[final value\]**
-   LCP: **\[final value\]**
-   CLS: **\[final value\]**
-   WAVE errors: **\[final value\]**

------------------------------------------------------------------------

## 15. Definition of Done

The FE-10 audit is considered complete when:

-   [ ] Lighthouse Mobile Performance is 90+
-   [ ] Lighthouse Mobile Accessibility is 90+
-   [ ] WAVE reports zero errors on audited pages
-   [ ] Primary flow works with keyboard only
-   [ ] Visible keyboard focus is present
-   [ ] Images have appropriate alt text
-   [ ] Interactive controls have accessible names
-   [ ] AI streamed output uses a polite live region
-   [ ] AI stop button is keyboard reachable
-   [ ] Layout shift remains at or near zero
-   [ ] Performance improvements have been verified with a second
    Lighthouse run
-   [ ] Before and after Lighthouse screenshots are included
-   [ ] Final WAVE results are recorded
-   [ ] Measurable before/after deltas are documented

------------------------------------------------------------------------

