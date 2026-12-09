# Add the text size switch to your site

A `Small | Default | Large` control for long-form pages. Plain HTML, CSS and
JavaScript: no build step, no framework, no dependencies.

Open [`example.html`](example.html) to see it running.

## What you get

- A sliding three-way pill with a moving thumb.
- A reading sample that scales its font size and line height with the choice.
- A summary line that names the active size.
- The choice is remembered in `localStorage`.
- Keyboard support: arrow keys, Home and End move between options.
- An `aria-live` status line and `aria-pressed` buttons for screen readers.
- Respects `prefers-reduced-motion`.

## 1. Paste the markup

```html
<div class="font-size-switch" id="font-size-switch" role="group" aria-label="Text size" data-size="default">
  <span class="font-size-switch__thumb" aria-hidden="true"></span>
  <button class="font-size-switch__option" type="button" data-size="small" aria-pressed="false">Small</button>
  <button class="font-size-switch__option" type="button" data-size="default" aria-pressed="true">Default</button>
  <button class="font-size-switch__option" type="button" data-size="large" aria-pressed="false">Large</button>
</div>

<article class="reading-sample" id="reading-sample" data-size="default">
  <p class="reading-sample__meta">Field notes &middot; 4 min read</p>
  <h3>The quiet craft of a good setting</h3>
  <p>A switch is a small promise: change this, and something visible follows. The best ones keep that promise without a flash of layout, a lost focus ring or a value that disagrees with the page.</p>
  <p>Start with a canonical value, render from it, and let every label follow. Text size is a good test, because the page has to stay readable at every step of the scale.</p>
</article>

<p class="size-summary" id="size-summary"><strong>Default text.</strong> Balanced for most screens and reading distances.</p>

<p class="visually-hidden" role="status" aria-live="polite" id="live-status">Default text.</p>
```

## 2. Paste the CSS

```css
.font-size-switch {
  position: relative;
  display: inline-grid;
  grid-auto-flow: column;
  grid-auto-columns: 1fr;
  align-items: center;
  height: 2.5rem;
  padding: 0.22rem;
  border-radius: 9999px;
  background: #e5eee8;
  box-shadow: inset 0 1px 2px rgb(18 33 27 / 0.12), inset 0 0 0 1px rgb(18 33 27 / 0.04);
  font: 600 0.8rem/1 ui-sans-serif, system-ui, sans-serif;
}

.font-size-switch__thumb {
  position: absolute;
  top: 0.22rem;
  bottom: 0.22rem;
  left: 0.22rem;
  width: calc((100% - 0.44rem) / 3);
  border-radius: 9999px;
  background: #ffffff;
  box-shadow: 0 1px 2px rgb(18 33 27 / 0.12);
  transition: transform 300ms cubic-bezier(0.22, 1, 0.36, 1);
}

.font-size-switch[data-size="small"] .font-size-switch__thumb { transform: translateX(0); }
.font-size-switch[data-size="default"] .font-size-switch__thumb { transform: translateX(100%); }
.font-size-switch[data-size="large"] .font-size-switch__thumb { transform: translateX(200%); }

.font-size-switch__option {
  position: relative;
  z-index: 1;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 100%;
  padding: 0 0.65rem;
  border: 0;
  border-radius: 9999px;
  background: transparent;
  color: #5a6b63;
  font: inherit;
  cursor: pointer;
  white-space: nowrap;
}

.font-size-switch__option[aria-pressed="true"] { color: #12211b; }
.font-size-switch__option:focus-visible { outline: 2px solid #1f6f5c; outline-offset: 2px; }

.reading-sample {
  margin-top: 1rem;
  padding: 1.2rem;
  border: 1px solid #dce8e1;
  border-radius: 0.9rem;
  background: #f4faf6;
  color: #12211b;
  font-size: var(--reading-size, 1rem);
  line-height: var(--reading-leading, 1.65);
  transition: font-size 220ms cubic-bezier(0.22, 1, 0.36, 1), line-height 220ms cubic-bezier(0.22, 1, 0.36, 1);
}
.reading-sample[data-size="small"] { --reading-size: 0.84rem; --reading-leading: 1.6; }
.reading-sample[data-size="default"] { --reading-size: 1rem; --reading-leading: 1.65; }
.reading-sample[data-size="large"] { --reading-size: 1.18rem; --reading-leading: 1.7; }

.reading-sample h3 { margin: 0 0 0.5rem; font-size: 1.35em; line-height: 1.15; letter-spacing: -0.02em; }
.reading-sample p { margin: 0 0 0.75em; color: #5a6b63; }
.reading-sample p:last-child { margin-bottom: 0; }
.reading-sample__meta {
  margin: 0 0 0.7rem;
  font-size: 0.72em;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: #1f6f5c;
}

.size-summary {
  margin: 0.9rem 0 0;
  padding: 0.65rem 0.9rem;
  border: 1px solid #dce8e1;
  border-radius: 0.8rem;
  background: #f4faf6;
  font-size: 0.82rem;
  color: #5a6b63;
}
.size-summary strong { color: #12211b; }

.visually-hidden {
  position: absolute; width: 1px; height: 1px; margin: -1px; padding: 0;
  overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; border: 0;
}

@media (max-width: 460px) {
  .font-size-switch { width: 100%; }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.001ms !important; transition-duration: 0.001ms !important; }
}
```

## 3. Paste the JavaScript

Put this just before `</body>`.

```html
<script>
(function () {
  var STORAGE_KEY = "font-size-switch";
  var SIZES = ["small", "default", "large"];
  var MODES = {
    small: {
      summary: "<strong>Small text.</strong> Fits more on screen, best for dense reference pages.",
      status: "Small text."
    },
    default: {
      summary: "<strong>Default text.</strong> Balanced for most screens and reading distances.",
      status: "Default text."
    },
    large: {
      summary: "<strong>Large text.</strong> Roomier lines for comfortable reading.",
      status: "Large text."
    }
  };

  var root = document.getElementById("font-size-switch");
  var buttons = Array.prototype.slice.call(root.querySelectorAll(".font-size-switch__option"));
  var sample = document.getElementById("reading-sample");
  var summary = document.getElementById("size-summary");
  var status = document.getElementById("live-status");

  var size = "default";

  function render() {
    var mode = MODES[size];
    root.dataset.size = size;
    sample.dataset.size = size;
    buttons.forEach(function (button) {
      button.setAttribute("aria-pressed", String(button.dataset.size === size));
    });
    summary.innerHTML = mode.summary;
    status.textContent = mode.status;
  }

  function setSize(next) {
    if (SIZES.indexOf(next) === -1 || next === size) return;
    size = next;
    try { localStorage.setItem(STORAGE_KEY, size); } catch (err) {}
    render();
  }

  buttons.forEach(function (button) {
    button.addEventListener("click", function () { setSize(button.dataset.size); });
  });

  root.addEventListener("keydown", function (event) {
    var index = SIZES.indexOf(size);
    var next = null;
    if (event.key === "ArrowRight" || event.key === "ArrowDown") next = SIZES[Math.min(index + 1, SIZES.length - 1)];
    else if (event.key === "ArrowLeft" || event.key === "ArrowUp") next = SIZES[Math.max(index - 1, 0)];
    else if (event.key === "Home") next = SIZES[0];
    else if (event.key === "End") next = SIZES[SIZES.length - 1];
    if (next === null) return;
    event.preventDefault();
    setSize(next);
    buttons[SIZES.indexOf(size)].focus();
  });

  try {
    var saved = localStorage.getItem(STORAGE_KEY);
    if (SIZES.indexOf(saved) !== -1) size = saved;
  } catch (err) {}

  render();
})();
</script>
```

## Customize

| What | How |
| --- | --- |
| Scale | Change `--reading-size` and `--reading-leading` in the three `data-size` rules. |
| Labels | Change the button text, then update `SIZES` and `MODES` to match. |
| Sample content | Replace the article inside `.reading-sample`; the sizing rules still apply. |
| Colours | Change the hex values in the CSS, or swap them for CSS variables. |
| Remembered choice | Change `STORAGE_KEY` if you use several copies on one origin. |
| Default size | Change `var size = "default"` and the initial `data-size` attributes. |

## Notes

- The switch needs `data-size` on the wrapper; the CSS uses it to position the thumb.
- The article also carries `data-size`; that is the hook every sizing rule uses.
- `role="group"` plus `aria-pressed` on each button is enough for screen readers.
  The status paragraph announces each change.
- The `localStorage` calls are wrapped in `try/catch` so private browsing and
  blocked storage do not break the switch.

## License

MIT.
