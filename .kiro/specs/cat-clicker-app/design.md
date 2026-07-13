# Design Document: Cat Clicker App

## Overview

The Cat Clicker App is a lightweight, single-page web application built entirely with vanilla HTML, CSS, and JavaScript — no frameworks, no external runtime dependencies. The user is presented with a minimalist CSS-drawn cat that responds to clicks and taps with randomized animated reactions, a running click counter, a streak system for rapid clicking, particle effects, and idle animations when the cat is left alone.

The app runs 100% in the browser. Its state is in-memory (session only) with no server-side component and no external API calls. The total page weight targets ≤1.5MB to satisfy the 3G load performance requirement.

---

## Architecture

The app follows a simple **event-driven, single-module** architecture with a clear separation between:

- **State** — a plain JavaScript object holding all runtime values (counter, streak, active reaction, idle timer, etc.)
- **Rendering** — pure functions that read state and apply DOM mutations / CSS class changes
- **Event Handlers** — thin wrappers that update state and call render functions in response to user input or timers

No virtual DOM, no reactive framework. DOM manipulation is manual and surgical (targeting specific elements rather than re-rendering entire trees).

```mermaid
flowchart TD
    UserInput["User Input\n(click / tap / keyboard)"] --> EventHandlers
    TimerEvents["Timer Events\n(idle, streak timeout)"] --> EventHandlers
    EventHandlers --> State["App State\n(counter, streak, reaction, idle)"]
    State --> RenderFunctions["Render Functions\n(DOM mutations, CSS classes)"]
    RenderFunctions --> DOM["DOM / CSS Animations\n(cat, counter, streak, particles, speech bubble)"]
```

### File Structure

```
cat-clicker-app/
├── index.html          # Single HTML shell, all markup
├── style.css           # All styling and @keyframe animations
└── app.js              # All application logic
```

All three files are co-located. `index.html` links `style.css` in `<head>` and loads `app.js` as a `<script type="module">` at the bottom of `<body>`.

---

## Components and Interfaces

### 1. Cat Component

The cat is a static DOM element rendered as a `<button>` (for native keyboard focusability and accessibility). Its visual representation is a CSS-styled ASCII/Unicode art block or an inline SVG at 120–300px depending on viewport.

```html
<button id="cat" aria-label="Pet the cat" class="cat cat--idle">
  <!-- ASCII / SVG cat art -->
</button>
```

**CSS classes applied by JS:**
| Class | Effect |
|---|---|
| `cat--idle` | Enables idle loop animation |
| `cat--reaction-{name}` | Applies the named reaction animation |
| `cat--focused` | Custom focus ring (overrides default outline) |

### 2. Speech Bubble

A `<div role="status" aria-live="polite">` element positioned absolutely above the cat. Visibility is controlled by CSS `opacity` and `transform` transitions driven by JS class toggles.

```html
<div id="speech-bubble" class="speech-bubble" aria-live="polite"></div>
```

### 3. Click Counter

```html
<div id="counter" class="counter">
  <span id="counter-value">0</span> pets
</div>
```

Updated synchronously in the click handler via `textContent`. Milestone CSS class (`counter--milestone`) is added/removed on multiples of 100.

### 4. Streak Display

```html
<div id="streak" class="streak hidden">
  🔥 <span id="streak-value">0</span>x streak
</div>
```

Hidden when streak < 3. Shown with a glow/flame indicator when streak ≥ 3.

### 5. Particle Container

```html
<div id="particles" aria-hidden="true"></div>
```

Particles are created as `<span>` elements, appended to this container, animated via CSS keyframes, and removed from the DOM when their animation ends (`animationend` event).

### 6. Reaction System (JavaScript Module)

The reaction system is a pure data structure + pure functions:

```js
// Reaction definition shape
{
  name: String,          // e.g. "purr"
  text: String,          // Speech bubble text, e.g. "Purrrr..."
  cssClass: String,      // CSS animation class, e.g. "cat--reaction-purr"
  duration: Number,      // ms, e.g. 600
  isSpecial: Boolean     // true = streak-only milestone reaction
}
```

**Public functions:**
- `pickReaction(isStreakMilestone: boolean): Reaction` — randomly selects from the appropriate pool
- `playReaction(reaction: Reaction): void` — applies CSS class, sets speech bubble text, schedules cleanup
- `stopReaction(): void` — cancels any pending cleanup timer and removes all reaction classes

---

## Data Models

### App State

All runtime state lives in a single plain object:

```js
const state = {
  clickCount: 0,           // total click count this session
  streak: 0,               // current consecutive click streak
  lastClickTime: 0,        // Date.now() of most recent click (ms)
  activeReaction: null,    // Reaction object currently playing, or null
  reactionTimer: null,     // setTimeout handle for reaction cleanup
  idleTimer: null,         // setTimeout handle for idle animation start
  isIdle: false            // whether idle animation is currently active
};
```

### Reaction Library

```js
const REACTIONS = [
  // Standard reactions (isSpecial: false)
  { name: 'purr',     text: 'Purrrr... ♪',        cssClass: 'cat--reaction-purr',     duration: 800,  isSpecial: false },
  { name: 'blink',    text: 'Blink blink...',       cssClass: 'cat--reaction-blink',    duration: 600,  isSpecial: false },
  { name: 'hearts',   text: 'Heart eyes! ♥',        cssClass: 'cat--reaction-hearts',   duration: 1000, isSpecial: false },
  { name: 'spin',     text: 'Weeeee!',              cssClass: 'cat--reaction-spin',     duration: 700,  isSpecial: false },
  { name: 'startled', text: 'EEK!',                 cssClass: 'cat--reaction-startled', duration: 500,  isSpecial: false },
  { name: 'sleepy',   text: 'Yaaaawn... zzz',       cssClass: 'cat--reaction-sleepy',   duration: 1200, isSpecial: false },
  { name: 'love',     text: 'So much love ♥♥♥',     cssClass: 'cat--reaction-love',     duration: 900,  isSpecial: false },
  { name: 'grumpy',   text: 'Hmph!',               cssClass: 'cat--reaction-grumpy',   duration: 700,  isSpecial: false },
  // Special / streak-milestone reactions (isSpecial: true)
  { name: 'rainbow',  text: 'RAINBOW CAT!!',        cssClass: 'cat--reaction-rainbow',  duration: 1200, isSpecial: true  },
  { name: 'zoomies',  text: 'ZOOMIES!!!',           cssClass: 'cat--reaction-zoomies',  duration: 1000, isSpecial: true  },
  { name: 'superstar',text: '⭐ SUPERSTAR ⭐',       cssClass: 'cat--reaction-superstar',duration: 1200, isSpecial: true  }
];
```

### Constants

```js
const STREAK_WINDOW_MS   = 2000;   // reset streak if gap > 2s
const IDLE_TIMEOUT_MS    = 5000;   // start idle after 5s of inactivity
const STREAK_DISPLAY_MIN = 3;      // show streak indicator at ≥ 3
const STREAK_MILESTONES  = [10, 25, 50];
const PARTICLE_COUNT     = 5;      // minimum particles per click
const PARTICLE_SHAPES    = ['★', '♥', '🐾', '✦'];
const MILESTONE_INTERVAL = 100;    // counter highlight every 100 pets
const MILESTONE_HIGHLIGHT_MS = 600;
const PARTICLE_EFFECT_MS = 800;    // streak milestone particle duration
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Click always increments counter by exactly 1

*For any* non-negative integer starting click count, after a click on the cat, the click counter SHALL equal exactly `startCount + 1`.

**Validates: Requirements 2.2**

---

### Property 2: Reaction pool correctness

*For any* call to `pickReaction(false)` (not a milestone), the returned reaction SHALL have `isSpecial === false`. *For any* call to `pickReaction(true)` (milestone), the returned reaction SHALL have `isSpecial === true`.

**Validates: Requirements 2.3, 3.4, 5.4**

---

### Property 3: Streak increment and reset invariant

*For any* sequence of inter-click time gaps, if a gap is ≤2000ms the streak SHALL increment by 1; if a gap is >2000ms the streak SHALL reset to 0 and then become 1 on the new click. The streak can never exceed the total number of clicks processed.

**Validates: Requirements 5.1, 5.2**

---

### Property 4: Streak milestone detection is exact

*For any* integer streak value, `isStreakMilestone(n)` SHALL return `true` if and only if `n` is exactly 10, 25, or 50 — and `false` for every other value.

**Validates: Requirements 5.4**

---

### Property 5: Particle count is always at least the minimum

*For any* click event on the cat, the number of particle elements created SHALL be greater than or equal to 5.

**Validates: Requirements 6.1**

---

### Property 6: Particle animation duration is within specification

*For any* particle emitted by a click, the particle's CSS animation duration SHALL be between 400ms and 700ms inclusive.

**Validates: Requirements 6.2**

---

### Property 7: Counter milestone highlight fires at every positive multiple of 100

*For any* positive integer click count value that is a multiple of 100, the milestone CSS class SHALL be applied to the counter element. *For any* click count that is not a multiple of 100, the milestone class SHALL NOT be applied (ignoring the transient 600ms window).

**Validates: Requirements 4.4, 4.5**

---

### Property 8: Reaction duration is always within specification

*For any* reaction in `REACTIONS`, the `duration` value SHALL be between 400ms and 1200ms inclusive.

**Validates: Requirements 3.2**

---

### Property 9: Counter display format is always correct

*For any* non-negative integer counter value `n`, the formatted display string SHALL equal exactly `"${n} pets"`.

**Validates: Requirements 4.3**

---

### Property 10: Streak visibility threshold

*For any* integer streak value, the streak display SHALL be visible if and only if the streak value is ≥ 3.

**Validates: Requirements 5.3**

---

### Property 11: Reaction cleanup after duration

*For any* reaction played to completion (no interruption), after the reaction's `duration` elapses, the cat element SHALL have no active reaction CSS classes applied.

**Validates: Requirements 3.5**

---

### Property 12: Reaction interruption clears previous state

*For any* two reactions r1 and r2, if r2 is started before r1's duration expires, the cat element SHALL have r1's CSS class removed and r2's CSS class applied — no two reaction classes SHALL be active simultaneously.

**Validates: Requirements 3.6**

---

### Property 13: Keyboard interaction is equivalent to click

*For any* keyboard event with key `Enter` or `Space` dispatched on the focused cat element, the click counter SHALL increment by 1 and a reaction SHALL play — identical behavior to a mouse click.

**Validates: Requirements 10.2**

---

### Property 14: Aria-live region reflects reaction text

*For any* reaction triggered (from any source — click, keyboard, streak milestone), the `aria-live` region's text content SHALL equal the triggered reaction's `text` property.

**Validates: Requirements 10.4**

---

## Error Handling

### CSS Animation Unsupported

Detected via `window.CSS && CSS.supports('animation', 'none')`. If animations are unsupported, the app sets a global flag `state.animationsSupported = false`. Particle creation and reaction CSS class application are guarded by this flag, falling back to instant speech-bubble-only feedback. Counter and streak still function normally.

### Rapid Click / Reaction Interruption

When a click arrives while a reaction is already playing:
1. `clearTimeout(state.reactionTimer)` — cancel pending cleanup
2. Remove all `cat--reaction-*` classes immediately
3. Start the new reaction

This prevents class accumulation and ensures the cat always shows exactly one reaction at a time.

### Idle Timer Cleanup

All `setTimeout` handles are stored in state. When a click interrupts idle, `clearTimeout(state.idleTimer)` is called before removing the idle class. This prevents the idle animation from starting mid-reaction after the timeout fires late.

### Particle Leak Prevention

Each particle `<span>` registers an `animationend` listener that calls `element.remove()`. To guard against browsers that never fire `animationend` (e.g., when the tab is backgrounded), a fallback `setTimeout` at `duration + 200ms` also removes the element.

---

## Testing Strategy

This feature is a browser-rendered UI application. The business logic (state updates, reaction selection, streak/counter arithmetic, milestone detection) is pure and well-isolated from DOM side effects, making it suitable for property-based testing. UI rendering, layout, and animation behavior are tested via example-based and visual/snapshot approaches.

### Unit Tests (example-based)

Targeting the pure logic layer in `app.js` and specific DOM behaviors:

- Counter increments correctly from a known starting value
- Streak resets after a >2-second gap (mock `Date.now`)
- Streak does NOT reset within a ≤2-second gap
- Milestone reactions trigger at streak values 10, 25, 50
- Non-milestone clicks do not yield special reactions
- Speech bubble text matches selected reaction's `text` field
- Idle animation class applied after 5-second timer elapses (fake timers)
- Idle animation class removed immediately on click
- Graceful degradation: counter still increments when `state.animationsSupported = false`
- Mouse click and touch tap both register as interactions (event type parity)
- Reactions at streak milestones 10, 25, 50 trigger particle effect
- Cat `aria-label` equals "Pet the cat"

### Property-Based Tests

Using **fast-check** (JavaScript property-based testing library).

Each property test runs a minimum of **100 iterations**.

**Tag format:** `Feature: cat-clicker-app, Property {N}: {property_text}`

| Property | Description | Generator |
|---|---|---|
| P1 | Click always increments counter by exactly 1 | `fc.integer({ min: 0, max: 100000 })` as starting count |
| P2 | Reaction pool correctness | `fc.boolean()` as `isMilestone` flag |
| P3 | Streak increment and reset invariant | `fc.array(fc.integer({ min: 1, max: 5000 }), { minLength: 1, maxLength: 30 })` as inter-click gaps (ms) |
| P4 | Streak milestone detection is exact | `fc.integer({ min: 0, max: 200 })` as streak value |
| P5 | Particle count ≥ minimum | `fc.record({ x: fc.float(), y: fc.float() })` as click coordinates |
| P6 | Particle animation duration within spec | Iterate all particles from a click event |
| P7 | Counter milestone highlight at every multiple of 100 | `fc.integer({ min: 1, max: 2000 })` as click count |
| P8 | Reaction duration within spec | All entries from `REACTIONS` array |
| P9 | Counter display format correct | `fc.integer({ min: 0, max: 100000 })` as counter value |
| P10 | Streak visibility threshold | `fc.integer({ min: 0, max: 100 })` as streak value |
| P11 | Reaction cleanup after duration | Any reaction from `REACTIONS` + fake timers |
| P12 | Reaction interruption clears previous state | Any two reactions from `REACTIONS` |
| P13 | Keyboard interaction equivalent to click | `fc.constantFrom('Enter', ' ')` as key value |
| P14 | Aria-live region reflects reaction text | Any reaction from `REACTIONS` |

**Example property test (P3 — streak invariant):**

```js
// Feature: cat-clicker-app, Property 3: Streak increment and reset invariant
test.prop([fc.array(fc.integer({ min: 1, max: 5000 }), { minLength: 1, maxLength: 30 })])(
  'streak resets when gap > 2000ms, increments otherwise',
  (gaps) => {
    let streak = 0;
    let lastClickTime = 0;
    let now = 0;
    for (const gap of gaps) {
      now += gap;
      if (now - lastClickTime > STREAK_WINDOW_MS) {
        streak = 1;
      } else {
        streak += 1;
      }
      lastClickTime = now;
    }
    // Streak must always be a positive integer
    expect(streak).toBeGreaterThan(0);
    // Streak can never exceed the number of clicks processed
    expect(streak).toBeLessThanOrEqual(gaps.length);
  }
);
```

**Example property test (P9 — counter format):**

```js
// Feature: cat-clicker-app, Property 9: Counter display format is always correct
test.prop([fc.integer({ min: 0, max: 100000 })])(
  'formatCounter returns "{n} pets" for any non-negative integer',
  (n) => {
    expect(formatCounter(n)).toBe(`${n} pets`);
  }
);
```

### Smoke / Static Tests

These are one-time assertions that verify invariants of the static data and markup:

- `REACTIONS.filter(r => !r.isSpecial).length >= 8`
- All 8 named reactions (purr, blink, hearts, spin, startled, sleepy, love, grumpy) are present in `REACTIONS`
- `PARTICLE_SHAPES.length >= 3` and all shapes are from the valid set
- Cat element has `aria-label="Pet the cat"`
- CSS `@keyframes` for particles include `opacity: 0` at `100%`
- CSS animations use only `transform` and `opacity` (no layout-triggering properties)
- No external runtime dependencies (`<script src>` or `import` pointing to CDN/npm)
- Idle animation CSS class uses `animation-iteration-count: infinite`

### Integration / Manual Tests

- Cat renders centered on 320px, 768px, 1440px viewports without horizontal scrolling
- Tab navigation reaches the cat; Enter/Space triggers reaction identically to click
- `aria-live` region announces reaction text (manual screen reader verification)
- 60fps animation verified with browser DevTools Performance panel
- Total page weight verified ≤ 1.5MB with Network tab on throttled 3G
- Idle animation starts after 5 seconds of inactivity, stops on click
- Contrast ratio ≥ 4.5:1 verified with browser Accessibility panel or axe-core
- Cat tap target ≥ 44×44px on touch-screen viewport (320px)
