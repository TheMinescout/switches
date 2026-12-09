# Add the stock status switch to your site

An `In stock | Sold out` control for product pages. Plain HTML, CSS and
JavaScript: no build step, no framework, no dependencies.

Open [`example.html`](example.html) to see it running.

## What you get

- A sliding two-way pill with a moving thumb.
- A product badge, note and call to action that change together.
- A desaturated product image while the item is sold out.
- The choice is remembered in `localStorage`.
- Keyboard support: arrow keys, Home and End move between options.
- An `aria-live` status line and `aria-pressed` buttons for screen readers.
- Respects `prefers-reduced-motion`.

## 1. Paste the markup

```html
<div class="stock-switch" id="stock-status-switch" role="group" aria-label="Stock status" data-stock="in">
  <span class="stock-switch__thumb" aria-hidden="true"></span>
  <button class="stock-switch__option" type="button" data-stock="in" aria-pressed="true">In stock</button>
  <button class="stock-switch__option" type="button" data-stock="out" aria-pressed="false">Sold out</button>
</div>

<div class="product" id="product" data-stock="in">
  <div class="product__media" aria-hidden="true">FN</div>
  <div class="product__body">
    <span class="stock-badge" id="stock-badge" data-stock="in">
      <span class="stock-badge__dot" aria-hidden="true"></span>
      <span id="stock-text">In stock</span>
    </span>
    <h3 class="product__name">Field notebook</h3>
    <p class="product__desc">128 pages of 100gsm paper, stitched flat so it opens without a fight.</p>
    <p class="product__price">$24 <span>&middot; free shipping</span></p>
    <button class="product__cta" id="product-cta" type="button">Add to cart</button>
  </div>
</div>

<p class="stock-note" id="stock-note"><strong>Ships today</strong> from the studio. Free returns within 30 days.</p>

<p class="visually-hidden" role="status" aria-live="polite" id="live-status">In stock.</p>
```

## 2. Paste the CSS

```css
.stock-switch {
  position: relative;
  display: inline-grid;
  grid-auto-flow: column;
  grid-auto-columns: 1fr;
  align-items: center;
  height: 2.5rem;
  padding: 0.22rem;
  border-radius: 9999px;
  background: #f4e3e6;
  box-shadow: inset 0 1px 2px rgb(35 20 23 / 0.12), inset 0 0 0 1px rgb(35 20 23 / 0.04);
  font: 600 0.8rem/1 ui-sans-serif, system-ui, sans-serif;
}

.stock-switch__thumb {
  position: absolute;
  top: 0.22rem;
  bottom: 0.22rem;
  left: 0.22rem;
  width: calc(50% - 0.22rem);
  border-radius: 9999px;
  background: #ffffff;
  box-shadow: 0 1px 2px rgb(35 20 23 / 0.12);
  transition: transform 300ms cubic-bezier(0.22, 1, 0.36, 1);
}

.stock-switch[data-stock="in"] .stock-switch__thumb { transform: translateX(0); }
.stock-switch[data-stock="out"] .stock-switch__thumb { transform: translateX(100%); }

.stock-switch__option {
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
  color: #6f5a5e;
  font: inherit;
  cursor: pointer;
  white-space: nowrap;
}

.stock-switch__option[aria-pressed="true"] { color: #231417; }
.stock-switch__option:focus-visible { outline: 2px solid #b23a48; outline-offset: 2px; }

.product {
  display: grid;
  grid-template-columns: minmax(0, 150px) minmax(0, 1fr);
  gap: 1.1rem;
  margin-top: 1rem;
  padding: 1rem;
  border: 1px solid #f0dade;
  border-radius: 1rem;
  background: #fdf5f6;
  transition: background-color 260ms cubic-bezier(0.22, 1, 0.36, 1), border-color 260ms cubic-bezier(0.22, 1, 0.36, 1);
}

.product__media {
  display: grid;
  place-items: center;
  min-height: 150px;
  border-radius: 0.8rem;
  background: linear-gradient(145deg, #f7d9de 0%, #efc3ca 60%, #e7b2bb 100%);
  color: #7c2a36;
  font-size: 2.1rem;
  font-weight: 800;
  letter-spacing: -0.04em;
  transition: filter 260ms cubic-bezier(0.22, 1, 0.36, 1), opacity 260ms cubic-bezier(0.22, 1, 0.36, 1);
}
.product[data-stock="out"] .product__media { filter: grayscale(1); opacity: 0.62; }

.product__body { display: flex; flex-direction: column; align-items: flex-start; gap: 0.4rem; }

.stock-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.24rem 0.6rem;
  border-radius: 9999px;
  background: #e2f4ea;
  color: #1f7a4d;
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  transition: background-color 240ms cubic-bezier(0.22, 1, 0.36, 1), color 240ms cubic-bezier(0.22, 1, 0.36, 1);
}
.stock-badge__dot {
  width: 0.42rem;
  height: 0.42rem;
  border-radius: 50%;
  background: currentColor;
  box-shadow: 0 0 0 3px rgb(31 122 77 / 0.16);
}
.stock-badge[data-stock="out"] { background: #fbe1e5; color: #8c2533; }
.stock-badge[data-stock="out"] .stock-badge__dot { box-shadow: 0 0 0 3px rgb(178 58 72 / 0.16); }

.product__name { margin: 0.2rem 0 0; font-size: 1.15rem; font-weight: 700; letter-spacing: -0.02em; }
.product__desc { margin: 0; font-size: 0.82rem; line-height: 1.5; color: #6f5a5e; }
.product__price { margin: 0.25rem 0 0; font-size: 1rem; font-weight: 700; }
.product__price span { font-size: 0.74rem; font-weight: 600; color: #6f5a5e; }

.product__cta {
  margin-top: 0.35rem;
  padding: 0.55rem 1rem;
  border: 1px solid transparent;
  border-radius: 9999px;
  background: #b23a48;
  color: #ffffff;
  font: inherit;
  font-size: 0.8rem;
  font-weight: 700;
  cursor: pointer;
  transition: background-color 220ms cubic-bezier(0.22, 1, 0.36, 1), color 220ms cubic-bezier(0.22, 1, 0.36, 1);
}
.product__cta:focus-visible { outline: 2px solid #b23a48; outline-offset: 2px; }
.product[data-stock="out"] .product__cta {
  background: transparent;
  border-color: #b23a48;
  color: #b23a48;
}

.stock-note {
  margin: 0.9rem 0 0;
  padding: 0.65rem 0.9rem;
  border: 1px solid #f0dade;
  border-radius: 0.8rem;
  background: #fdf5f6;
  font-size: 0.82rem;
  color: #6f5a5e;
}
.stock-note strong { color: #231417; }

.visually-hidden {
  position: absolute; width: 1px; height: 1px; margin: -1px; padding: 0;
  overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; border: 0;
}

@media (max-width: 460px) {
  .stock-switch { width: 100%; }
  .product { grid-template-columns: 1fr; }
  .product__media { min-height: 110px; }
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
  var STORAGE_KEY = "stock-status-switch";
  var STATES = ["in", "out"];
  var MODES = {
    in: {
      badge: "In stock",
      note: "<strong>Ships today</strong> from the studio. Free returns within 30 days.",
      cta: "Add to cart",
      status: "In stock."
    },
    out: {
      badge: "Sold out",
      note: "<strong>Back in January.</strong> Join the waitlist and we will email you first.",
      cta: "Join waitlist",
      status: "Sold out."
    }
  };

  var root = document.getElementById("stock-status-switch");
  var buttons = Array.prototype.slice.call(root.querySelectorAll(".stock-switch__option"));
  var product = document.getElementById("product");
  var badge = document.getElementById("stock-badge");
  var badgeText = document.getElementById("stock-text");
  var note = document.getElementById("stock-note");
  var cta = document.getElementById("product-cta");
  var status = document.getElementById("live-status");

  var stock = "in";

  function render() {
    var mode = MODES[stock];
    root.dataset.stock = stock;
    product.dataset.stock = stock;
    badge.dataset.stock = stock;
    badgeText.textContent = mode.badge;
    note.innerHTML = mode.note;
    cta.textContent = mode.cta;
    status.textContent = mode.status;
    buttons.forEach(function (button) {
      button.setAttribute("aria-pressed", String(button.dataset.stock === stock));
    });
  }

  function setStock(next) {
    if (STATES.indexOf(next) === -1 || next === stock) return;
    stock = next;
    try { localStorage.setItem(STORAGE_KEY, stock); } catch (err) {}
    render();
  }

  buttons.forEach(function (button) {
    button.addEventListener("click", function () { setStock(button.dataset.stock); });
  });

  root.addEventListener("keydown", function (event) {
    var index = STATES.indexOf(stock);
    var next = null;
    if (event.key === "ArrowRight" || event.key === "ArrowDown") next = STATES[Math.min(index + 1, STATES.length - 1)];
    else if (event.key === "ArrowLeft" || event.key === "ArrowUp") next = STATES[Math.max(index - 1, 0)];
    else if (event.key === "Home") next = STATES[0];
    else if (event.key === "End") next = STATES[STATES.length - 1];
    if (next === null) return;
    event.preventDefault();
    setStock(next);
    buttons[STATES.indexOf(stock)].focus();
  });

  try {
    var saved = localStorage.getItem(STORAGE_KEY);
    if (STATES.indexOf(saved) !== -1) stock = saved;
  } catch (err) {}

  render();
})();
</script>
```

## Customize

| What | How |
| --- | --- |
| States | Add or rename entries in `STATES` and `MODES`, then add matching buttons. |
| Badge text | Change `badge` in each mode. |
| Note | Change `note` in each mode. It accepts simple HTML such as `<strong>`. |
| Button label | Change `cta` in each mode. |
| Badge colours | Edit the `[data-stock="out"]` rules and the `--good` values. |
| Colours | Change the hex values in the CSS, or swap them for CSS variables. |
| Remembered choice | Change `STORAGE_KEY` if you use several copies on one origin. |
| Default status | Change `var stock = "in"` and the initial `data-stock` attributes. |

## Notes

- `data-stock` appears on the switch, the product card and the badge. The CSS
  and the script both read it, so they always agree.
- The switch uses `data-stock`, not the visible label, as the source of truth.
  Translating the labels does not change the behaviour.
- `role="group"` plus `aria-pressed` on each button is enough for screen readers.
  The status paragraph announces each change.
- The `localStorage` calls are wrapped in `try/catch` so private browsing and
  blocked storage do not break the switch.

## License

MIT.
