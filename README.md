# AccessibleModal — Reusable Vanilla JavaScript Modal Component

A lightweight, zero-dependency, WAI-ARIA compliant modal dialog component built with semantic HTML5, responsive CSS3, and modular vanilla JavaScript.

---

## 1. Component Choice & Requirements

### Why a Modal Dialog?
Modal dialogs are one of the most critical—and frequently broken—interactive UI patterns on the web. When implemented poorly, modals trap keyboard users outside the dialog, fail to restore focus, allow background scrolling, or break on mobile viewports.

### Core Requirements & Behavior
- **Semantic Structure:** Uses `role="dialog"` (or `role="alertdialog"`), `aria-modal="true"`, `aria-labelledby`, and `aria-describedby`.
- **Keyboard Navigation & Focus Trap:**
  - Opening a modal moves focus to the first interactive element inside the dialog (or an element with `data-modal-autofocus`, or the dialog container itself as a fallback).
  - `Tab` and `Shift + Tab` cycle strictly within visible, enabled focusable elements inside the active modal.
  - `Escape` closes the active modal and restores focus to the exact element that triggered it.
- **State & Scroll Management:** Locks background `<body>` scroll while open and compensates for scrollbar width to prevent horizontal layout shift.
- **Responsive Design:** Renders as a centered card on desktop/tablet and adapts into a full-width bottom-sheet on mobile viewports (`<= 600px`).
- **Declarative & Programmatic Control:** Supports both HTML `data-modal-*` attributes and a clean `window.AccessibleModal` JavaScript API with custom lifecycle events (`modal:open`, `modal:close`, `modal:error`).
- **Error Handling & Browser Fallbacks:** Gracefully handles missing/invalid modal IDs, legacy `CustomEvent` / `requestAnimationFrame` / `matchMedia` environments, missing `backdrop-filter` support, CSS custom property fallbacks, and `prefers-reduced-motion`.

---

## 2. File Structure

```text
accessible-modal-component/
├── index.html        # Semantic HTML5 demo & testbed with 3 modal variants
├── css/
│   ├── modal.css     # Standalone, reusable component styles + fallbacks
│   └── demo.css      # Demo page layout, cards, form, and event log styles
├── js/
│   ├── modal.js      # Core AccessibleModal controller (zero dependencies)
│   └── demo.js       # Demo page event listeners, form validation, and API tests
└── README.md         # Component documentation and testing guide
```

---

## 3. How to Use

### A. Include the Component Assets
Link `css/modal.css` in your `<head>` and load `js/modal.js` before the closing `</body>` tag:

```html
<link rel="stylesheet" href="css/modal.css" />
<!-- ... -->
<script src="js/modal.js"></script>
```

### B. Markup Structure
Add a modal container with a unique `id` and `hidden` attribute:

```html
<button type="button" data-modal-open="example-modal" aria-haspopup="dialog">
  Open Modal
</button>

<div
  id="example-modal"
  class="modal"
  role="dialog"
  aria-modal="true"
  aria-labelledby="example-modal-title"
  aria-describedby="example-modal-desc"
  hidden
>
  <div class="modal__backdrop" data-modal-close></div>
  <div class="modal__dialog" role="document" tabindex="-1">
    <header class="modal__header">
      <h2 id="example-modal-title" class="modal__title">Modal Title</h2>
      <button type="button" class="modal__close" data-modal-close aria-label="Close modal">
        <span aria-hidden="true">&times;</span>
      </button>
    </header>
    <div id="example-modal-desc" class="modal__body">
      <p>Your modal content goes here.</p>
    </div>
    <footer class="modal__footer">
      <button type="button" class="btn btn-outline" data-modal-close>Close</button>
    </footer>
  </div>
</div>
```

### C. Optional Attributes
| Attribute | Placement | Behavior |
| :--- | :--- | :--- |
| `data-modal-open="id"` | Any trigger button | Opens the modal with matching `id` on click |
| `data-modal-close` | Backdrop or buttons | Closes the currently active modal on click |
| `data-static-backdrop="true"` | `.modal` root element | Prevents closing on backdrop click and plays a subtle shake animation |
| `data-modal-autofocus` | Any focusable child | Receives initial focus when the modal opens |

### D. JavaScript API & Custom Events
`AccessibleModal` auto-initializes on `DOMContentLoaded` and exposes:

- `AccessibleModal.open(modalId, options)` — Opens a modal by ID. Returns `true` on success or `false` if the ID is invalid/missing.
- `AccessibleModal.close(modalId, options)` — Closes the specified (or currently active) modal.
- `AccessibleModal.getActiveModal()` — Returns the currently open modal `HTMLElement` or `null`.

**Custom Events** (bubble to `document`):
- `modal:open` — `event.detail` contains `{ modalId, modal, trigger }`
- `modal:close` — `event.detail` contains `{ modalId, modal, reason }`
- `modal:error` — `event.detail` contains `{ message, context }`

```javascript
document.addEventListener("modal:open", function (e) {
  console.log("Opened:", e.detail.modalId);
});

// Open programmatically
AccessibleModal.open("example-modal");
```

---

## 4. Accessibility & Keyboard Navigation

| Key / Interaction | Expected Behavior |
| :--- | :--- |
| `Enter` / `Space` on trigger | Opens the target modal and moves focus inside |
| `Tab` | Moves focus forward through interactive elements inside the modal; wraps from last to first |
| `Shift + Tab` | Moves focus backward inside the modal; wraps from first to last |
| `Escape` | Closes the active modal and restores focus to the triggering element |
| Screen Reader | Announces dialog role, title (`aria-labelledby`), description (`aria-describedby`), and form errors (`role="alert"`) |

---

## 5. Browser Fallbacks & Error Handling

1. **Missing `backdrop-filter`:** `css/modal.css` uses `@supports (backdrop-filter: blur(6px))` and falls back to a higher-opacity dark overlay (`rgba(15, 23, 42, 0.72)`) on unsupported browsers.
2. **Missing CSS Custom Properties:** Every `var(--...)` declaration is preceded by a static fallback value.
3. **Reduced Motion (`prefers-reduced-motion: reduce`):** Disables transitions and shake animations in both CSS and JS (`window.matchMedia` is feature-detected).
4. **Legacy DOM APIs:** `CustomEvent` falls back to `document.createEvent("CustomEvent")`, and `requestAnimationFrame` falls back to `setTimeout(..., 16)`.
5. **Invalid Modal IDs / Detached Triggers:** Calling `AccessibleModal.open("missing-id")` logs a structured error, emits `modal:error`, and returns `false` without throwing an uncaught exception.

---

## 6. How to Test

1. **Open the Demo:**
   - Open `index.html` directly in any modern browser (Chrome, Firefox, Edge, Safari) — no build step or local server is required.
2. **Test Keyboard Navigation & Focus Trap:**
   - Click **Open Overview Modal**, then press `Tab` repeatedly. Confirm focus cycles inside the modal and never escapes to background page buttons.
   - Press `Escape` and verify focus returns to **Open Overview Modal**.
3. **Test Form Validation:**
   - Click **Send Feedback**, leave fields blank, and click **Submit Feedback**. Verify an accessible `role="alert"` error message appears and focus moves to the first invalid field.
   - Fill in valid details and submit; verify the **Component Event & Status Log** records the submission.
4. **Test Static Backdrop:**
   - Click **Delete Sample Item**, then click outside the dialog on the dark backdrop. Confirm the modal remains open and shakes slightly.
5. **Test Error Handling:**
   - Click **Test Missing ID** and verify the on-page **Component Event & Status Log** records a graceful error without crashing the page.
6. **Test Responsiveness:**
   - Open Browser DevTools (`F12`), toggle Device Toolbar (`Ctrl+Shift+M`), and resize below `600px`. Open any modal and verify it docks cleanly as a bottom-sheet with stacked footer buttons.
