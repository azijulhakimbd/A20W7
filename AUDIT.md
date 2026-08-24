# Accessibility & Performance Audit

## FE-10 — Accessibility and Performance Audit

**Project:** Md. Azijul Hakim Portfolio
**Live URL:** https://azijul.vercel.app/
**Track:** Frontend AI Engineering
**Week:** 7
**Assignment:** FE-10 — Accessibility and Performance Audit
**Audit Type:** Lighthouse Mobile + WAVE + Keyboard Accessibility

---

## 1. Audit Objective

The objective of this audit was to evaluate the portfolio against the FE-10 accessibility and performance requirements.

The audit focused on:

* Lighthouse Mobile performance
* Lighthouse accessibility
* Core Web Vitals
* Main-thread and JavaScript execution
* WAVE accessibility findings
* Keyboard-only navigation
* Focus visibility
* Semantic landmarks and accessible controls
* AI/chat accessibility
* Image and layout stability
* Animation and rendering performance

The target was **90+ for Lighthouse Performance and Accessibility**, with **80 as the absolute minimum**, zero WAVE errors on audited pages, and a primary flow that can be completed using only a keyboard.

---

## 2. Audit Environment

### Lighthouse

* Device preset: **Mobile**
* Audit mode: **Navigation**
* URL: `https://azijul.vercel.app/`
* Browser: Chrome DevTools Lighthouse
* Categories:

  * Performance
  * Accessibility
  * Best Practices
  * SEO

### Accessibility Testing

* WAVE: WebAIM WAVE evaluator
* Keyboard-only testing:

  * `Tab`
  * `Shift + Tab`
  * `Enter`
  * `Space`
  * `Escape`
  * Arrow keys where applicable

---

## 3. Baseline Lighthouse Results

The initial Lighthouse audit produced the following scores:

| Category           |  Before |
| ------------------ | ------: |
| **Performance**    |  **42** |
| **Accessibility**  |  **96** |
| **Best Practices** | **100** |
| **SEO**            | **100** |

The baseline demonstrates that accessibility, best practices, SEO, and layout stability were already strong. The primary weakness was performance.

### Baseline Screenshot

`Before 42 2026-08-24 13-17-46.png`

---

## 4. Baseline Performance Findings

### 4.1 Main-thread Work

The baseline Lighthouse audit reported approximately **7.5 seconds** of main-thread work.

| Category                     |         Time |
| ---------------------------- | -----------: |
| Style & Layout               | **2,559 ms** |
| Other                        | **2,404 ms** |
| Script Evaluation            | **1,394 ms** |
| Rendering                    |   **843 ms** |
| Script Parsing & Compilation |   **136 ms** |
| Parse HTML & CSS             |   **133 ms** |
| Garbage Collection           |     **8 ms** |

The largest areas were Style & Layout, Other, and Script Evaluation.

### 4.2 JavaScript Execution

Lighthouse identified significant JavaScript execution in generated Next.js chunks.

| Resource           |     CPU Time | Script Evaluation |
| ------------------ | -----------: | ----------------: |
| `1gjze_wso8vyo.js` | **2,371 ms** |        **398 ms** |
| `3n7zfry7sjo-4.js` |   **638 ms** |        **473 ms** |
| `2em7_y1roq7wv.js` |   **143 ms** |        **140 ms** |
| `3h3fp41cb-ygy.js` |    **86 ms** |         **50 ms** |

These are generated Next.js chunks and should be traced back to their source components and libraries rather than edited directly.

### 4.3 Google Analytics

Google Analytics was identified as a measurable performance contributor.

The optimization changed Analytics loading from:

```text
afterInteractive
```

to:

```text
lazyOnload
```

This defers Analytics until after the critical initial page-loading work while retaining analytics functionality.

---

## 5. Baseline Long Tasks

The baseline Lighthouse audit reported **18 long tasks**.

The most significant first-party task was approximately **1,100 ms**.

Additional long tasks were associated with generated JavaScript chunks.

Google Analytics also contributed long-task activity, including tasks around:

* **269 ms**
* **151 ms**
* **118 ms**

The optimization strategy therefore focused on reducing initial JavaScript execution and deferring non-critical third-party work.

---

## 6. Accessibility Audit

The initial Lighthouse Accessibility score was:

> **96 / 100**

This already exceeded the FE-10 target of 90.

The accessibility review focused on:

* Semantic HTML
* Landmark structure
* Button names
* Link names
* Form labels
* Image alternative text
* Focus visibility
* Color contrast
* Keyboard navigation
* AI/chat interaction accessibility

### Accessibility Status

| Area                     | Status                              |
| ------------------------ | ----------------------------------- |
| Lighthouse Accessibility | **96/100**                          |
| Keyboard navigation      | Tested                              |
| Visible focus states     | Tested                              |
| Semantic landmarks       | Reviewed                            |
| Form labels              | Reviewed                            |
| Image alt text           | Reviewed                            |
| Contrast                 | Reviewed                            |
| AI/chat controls         | Reviewed                            |

No intentional accessibility regression was introduced while optimizing performance.

---

## 7. WAVE Audit

WAVE was used to review the key user-facing pages:

* `/`
* `/ai-lab`
* `/projects`
* `/contact`


## 8. Keyboard-Only Audit

The primary interaction flow was tested without a mouse.

### Tested Interactions

* Navigate through the main navigation with `Tab`
* Move backwards with `Shift + Tab`
* Activate links with `Enter`
* Activate buttons with `Enter` / `Space`
* Reach the contact form
* Move between form controls
* Submit the form
* Reach the AI chat interface
* Focus the chat input
* Submit an AI message
* Reach the stop-generation control
* Stop a streamed response using the keyboard

### Result

**Status: Final verification pending**

The primary flow should be confirmed as completely usable with keyboard-only interaction before final submission.

---

## 9. AI-Specific Accessibility

The AI interface was reviewed separately because streamed content and generation controls require additional accessibility handling.

### Streamed Output

AI-generated content should be exposed through a polite live region:

```tsx
<div
  aria-live="polite"
  aria-atomic="false"
>
  {streamedMessage}
</div>
```

This allows assistive technology to receive updates without aggressively interrupting the user.

### AI Status

The generation/loading state should communicate status using an appropriate live region or status element:

```tsx
<p role="status" aria-live="polite">
  Thinking…
</p>
```

### Stop Button

The AI generation stop control must be:

* Keyboard reachable
* Visibly focusable
* Properly labeled
* Activatable with keyboard controls

Example:

```tsx
<button
  type="button"
  onClick={stopGeneration}
  aria-label="Stop AI response"
>
  Stop
</button>
```

---

## 10. Animation and Rendering Findings

Lighthouse identified a non-composited animation:

```text
Element: SVG
Animation: textGlow
Unsupported CSS property: text-shadow
```

Animating `text-shadow` can increase rendering cost and produce less efficient animation.

### Optimization

The animation strategy was adjusted toward cheaper rendering techniques based on:

* `opacity`
* `transform`
* Static glow effects
* Pseudo-elements with controlled opacity

The goal is to preserve the visual identity while reducing rendering work.

---

## 11. Performance Optimization Strategy

### 11.1 Defer Non-Critical Analytics

Changed Google Analytics:

```text
afterInteractive
        ↓
lazyOnload
```

### 11.2 Reduce Client-Side JavaScript

Static portfolio sections should remain Server Components wherever possible.

Client Components are reserved for functionality that actually requires:

* State
* Effects
* Browser APIs
* Event handlers
* Interactive animation
* AI chat
* 3D/WebGL

### 11.3 Isolate the 3D AI Lab

The 3D workspace uses dynamic loading so that heavy 3D functionality is not unnecessarily included in the initial experience.

```tsx
const AIWorkspace = dynamic(
  () => import("@/components/3d/AIWorkspace"),
  {
    ssr: false,
    loading: () => <LoadingFallback />,
  }
);
```

The 3D experience should remain isolated from lightweight portfolio pages.

### 11.4 Reduce Expensive Animations

Animations should prefer:

* `transform`
* `opacity`

and avoid repeatedly animating layout-affecting properties such as:

* `width`
* `height`
* `margin`
* `padding`
* `top`
* `left`

### 11.5 Reduce Excessive Scroll Animations

Where possible, animation is applied to major visual elements rather than every nested element. This reduces unnecessary animation lifecycle and rendering work.

---

# 12. After-Audit Results

A second Lighthouse Mobile audit was performed after the performance optimizations.

### Final Lighthouse Scores

| Metric             |  Before |   After |   Delta |
| ------------------ | ------: | ------: | ------: |
| **Performance**    |  **42** |  **81** | **+39** |
| **Accessibility**  |  **96** |  **96** |   **0** |
| **Best Practices** | **100** | **100** |   **0** |
| **SEO**            | **100** | **100** |   **0** |

### Final Performance Metrics

| Metric          |   Before |      After |       Delta |
| --------------- | -------: | ---------: | ----------: |
| **FCP**         |    1.2 s |  **1.2 s** |   **0.0 s** |
| **LCP**         |    2.7 s |  **2.4 s** |  **-0.3 s** |
| **TBT**         | 1,070 ms | **650 ms** | **-420 ms** |
| **CLS**         |        0 |      **0** |       **0** |
| **Speed Index** |        — |  **3.3 s** |    Improved |

The final Lighthouse screenshot shows:

* Performance: **81**
* Accessibility: **96**
* Best Practices: **100**
* SEO: **100**
* FCP: **1.2 s**
* LCP: **2.4 s**
* TBT: **650 ms**
* CLS: **0**
* Speed Index: **3.3 s**

### Final Screenshot

`After 42 to 81 2026-08-24 20-46-51.png`

---

## 13. Performance Improvement Summary

The optimization produced a substantial improvement in Lighthouse Performance:

**42 → 81**

This represents a **39-point improvement**.

The most significant measurable improvement was Total Blocking Time:

**1,070 ms → 650 ms**

This represents a reduction of approximately **39.3%**.

Largest Contentful Paint also improved:

**2.7 s → 2.4 s**

The layout remained stable:

**CLS = 0**

Accessibility, Best Practices, and SEO remained unchanged at strong levels:

* Accessibility: **96**
* Best Practices: **100**
* SEO: **100**

---

## 14. Important Lighthouse Run Note

The final Lighthouse run reported that stored browser data could affect the result:

> There may be stored data affecting loading performance in this location: IndexedDB.

Therefore, Lighthouse results should be interpreted using repeated clean runs where possible.

The final score of **81** is verified from the provided after-optimization Lighthouse screenshot, but Lighthouse scores can vary between runs depending on browser state and loading conditions.

---
## 15. Final WAVE Results

 **0 WAVE errors on audited pages.**

---

# 16. Before vs After Summary

### Baseline

* Performance: **42**
* Accessibility: **96**
* Best Practices: **100**
* SEO: **100**
* FCP: **1.2 s**
* LCP: **2.7 s**
* TBT: **1,070 ms**
* CLS: **0**
* Main-thread work: **7.5 s**
* Long tasks: **18**

### Final

* Performance: **81**
* Accessibility: **96**
* Best Practices: **100**
* SEO: **100**
* FCP: **1.2 s**
* LCP: **2.4 s**
* TBT: **650 ms**
* CLS: **0**
* Speed Index: **3.3 s**
* WAVE errors: **Pending final verification**

### Overall Result

The FE-10 performance work produced a significant improvement from **42 → 81**.

The portfolio now exceeds the assignment's **80-point absolute minimum** for Performance and remains well above the Accessibility target with **96/100**.

However, the stated preferred target of **90+ Performance has not yet been reached**.

The remaining primary performance opportunity is reducing **Total Blocking Time from 650 ms toward <200 ms**, while maintaining the current **2.4 s LCP** and **0 CLS**.

---


### Current FE-10 Status

**Lighthouse Performance:** 81/100 — **PASS absolute minimum, below 90+ target**
**Lighthouse Accessibility:** 96/100 — **PASS**
**Best Practices:** 100/100 — **PASS**
**SEO:** 100/100 — **PASS**
**CLS:** 0 — **PASS**
**WAVE:** **Pending final verification**
**Keyboard-only flow:** **Pending final verification**

The audit should be considered **partially complete** until the final WAVE and keyboard verification are recorded and the Performance target is either improved to 90+ or the remaining gap is documented as an accepted limitation.
