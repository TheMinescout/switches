# Add the time format switch to your site

A `12-hour | 24-hour` toggle for schedules and timestamps. Plain HTML, CSS and
JavaScript: no build step, no framework, no dependencies.

Open [`example.html`](example.html) to see it running.

## What you get

- A sliding two-way pill with a moving thumb.
- A schedule whose times are stored as minutes and formatted at render.
- A summary line that names the active clock.
- The choice is remembered in `localStorage`.
- Keyboard support: arrow keys, Home and End move between options.
- An `aria-live` status line and `aria-pressed` buttons for screen readers.
- Respects `prefers-reduced-motion`.

## 1. Paste the markup

```html
<div class="time-format-switch" id="time-format-switch" role="group" aria-label="Time format" data-format="12">
  <span class="time-format-switch__thumb" aria-hidden="true"></span>
  <button class="time-format-switch__option" type="button" data-format="12" aria-pressed="true">12-hour</button>
  <button class="time-format-switch__option" type="button" data-format="24" aria-pressed="false">24-hour</button>
</div>

<ul class="schedule" id="schedule">
  <li class="schedule__row">
    <span class="schedule__label"><strong>Design review</strong><span>Atlas board &middot; 45 min</span></span>
    <time class="schedule__time" data-minutes="450">7:30 AM</time>
  </li>
  <li class="schedule__row">
    <span class="schedule__label"><strong>Studio lunch</strong><span>Kitchen table &middot; 60 min</span></span>
    <time class="schedule__time" data-minutes="720">12:00 PM</time>
  </li>
  <li class="schedule__row">
    <span class="schedule__label"><strong>Client call</strong><span>Harbor booking &middot; 30 min</span></span>
    <time class="schedule__time" data-minutes="1125">6:45 PM</time>
  </li>
  <li class="schedule__row">
    <span class="schedule__label"><strong>Handoff</strong><span>Loom release &middot; 20 min</span></span>
    <time class="schedule__time" data-minutes="1275">9:15 PM</time>
  </li>
</ul>

<div class="schedule__zone">
  <span>Time zone</span>
  <strong id="zone-label">GMT+0 &middot; 12-hour clock</strong>
</div>

<p class="format-summary" id="format-summary"><strong>12-hour clock.</strong> Times show AM and PM, with midnight and noon written as 12:00.</p>

<p class="visually-hidden" role="status" aria-live="polite" id="live-status">12-hour clock.</p>
```

## 2. Paste the CSS

```css
.time-format-switch {
  position: relative;
  display: inline-grid;
  grid-auto-flow: column;
  grid-auto-columns: 1fr;
  align-items: center;
  height: 2.5rem;
  padding: 0.22rem;
  border-radius: 9999px;
  background: #f0e4d2;
  box-shadow: inset 0 1px 2px rgb(36 26 16 / 0.12), inset 0 0 0 1px rgb(36 26 16 / 0.04);
  font: 600 0.8rem/1 ui-sans-serif, system-ui, sans-serif;
}

.time-format-switch__thumb {
  position: absolute;
  top: 0.22rem;
  bottom: 0.22rem;
  left: 0.22rem;
  width: calc(50% - 0.22rem);
  border-radius: 9999px;
  background: #fffdf8;
  box-shadow: 0 1px 2px rgb(36 26 16 / 0.12);
  transition: transform 300ms cubic-bezier(0.22, 1, 0.36, 1);
}

.time-format-switch[data-format="12"] .time-format-switch__thumb { transform: translateX(0); }
.time-format-switch[data-format="24"] .time-format-switch__thumb { transform: translateX(100%); }

.time-format-switch__option {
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
  color: #6d5c49;
  font: inherit;
  cursor: pointer;
  white-space: nowrap;
}

.time-format-switch__option[aria-pressed="true"] { color: #241a10; }
.time-format-switch__option:focus-visible { outline: 2px solid #a35a12; outline-offset: 2px; }

.schedule {
  margin: 1rem 0 0;
  padding: 0;
  list-style: none;
  border: 1px solid #ecdfcc;
  border-radius: 0.9rem;
  background: #fdf7ec;
  overflow: hidden;
}

.schedule__row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 0.72rem 0.95rem;
  font-size: 0.88rem;
}
.schedule__row + .schedule__row { border-top: 1px solid #ecdfcc; }

.schedule__label { color: #6d5c49; }
.schedule__label strong { display: block; color: #241a10; font-weight: 650; }
.schedule__label span { display: block; margin-top: 0.12rem; font-size: 0.74rem; }

.schedule__time {
  font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  font-size: 0.92rem;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}

.schedule__zone {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  margin-top: 0.7rem;
  font-size: 0.76rem;
  color: #6d5c49;
}
.schedule__zone strong { color: #241a10; font-weight: 650; }

.format-summary {
  margin: 0.9rem 0 0;
  padding: 0.65rem 0.9rem;
  border: 1px solid #ecdfcc;
  border-radius: 0.8rem;
  background: #fdf7ec;
  font-size: 0.82rem;
  color: #6d5c49;
}
.format-summary strong { color: #241a10; }

.visually-hidden {
  position: absolute; width: 1px; height: 1px; margin: -1px; padding: 0;
  overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; border: 0;
}

@media (max-width: 460px) {
  .time-format-switch { width: 100%; }
  .schedule__row { padding: 0.65rem 0.75rem; }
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
  var STORAGE_KEY = "time-format-switch";
  var FORMATS = ["12", "24"];
  var MODES = {
    "12": {
      zone: "GMT+0 \u00b7 12-hour clock",
      summary: "<strong>12-hour clock.</strong> Times show AM and PM, with midnight and noon written as 12:00.",
      status: "12-hour clock."
    },
    "24": {
      zone: "GMT+0 \u00b7 24-hour clock",
      summary: "<strong>24-hour clock.</strong> Hours run from 00 to 23, with no AM or PM suffix.",
      status: "24-hour clock."
    }
  };

  var root = document.getElementById("time-format-switch");
  var buttons = Array.prototype.slice.call(root.querySelectorAll(".time-format-switch__option"));
  var times = Array.prototype.slice.call(document.querySelectorAll(".schedule__time"));
  var zone = document.getElementById("zone-label");
  var summary = document.getElementById("format-summary");
  var status = document.getElementById("live-status");

  var format = "12";

  function pad(value) {
    return String(value).padStart(2, "0");
  }

  function formatTime(minutes, mode) {
    var hours = Math.floor(minutes / 60);
    var mins = pad(minutes % 60);
    if (mode === "24") return pad(hours) + ":" + mins;
    var suffix = hours < 12 ? "AM" : "PM";
    var display = hours % 12 || 12;
    return display + ":" + mins + " " + suffix;
  }

  function render() {
    var mode = MODES[format];
    root.dataset.format = format;
    times.forEach(function (time) {
      time.textContent = formatTime(Number(time.dataset.minutes), format);
    });
    zone.textContent = mode.zone;
    summary.innerHTML = mode.summary;
    status.textContent = mode.status;
    buttons.forEach(function (button) {
      button.setAttribute("aria-pressed", String(button.dataset.format === format));
    });
  }

  function setFormat(next) {
    if (FORMATS.indexOf(next) === -1 || next === format) return;
    format = next;
    try { localStorage.setItem(STORAGE_KEY, format); } catch (err) {}
    render();
  }

  buttons.forEach(function (button) {
    button.addEventListener("click", function () { setFormat(button.dataset.format); });
  });

  root.addEventListener("keydown", function (event) {
    var index = FORMATS.indexOf(format);
    var next = null;
    if (event.key === "ArrowRight" || event.key === "ArrowDown") next = FORMATS[Math.min(index + 1, FORMATS.length - 1)];
    else if (event.key === "ArrowLeft" || event.key === "ArrowUp") next = FORMATS[Math.max(index - 1, 0)];
    else if (event.key === "Home") next = FORMATS[0];
    else if (event.key === "End") next = FORMATS[FORMATS.length - 1];
    if (next === null) return;
    event.preventDefault();
    setFormat(next);
    buttons[FORMATS.indexOf(format)].focus();
  });

  try {
    var saved = localStorage.getItem(STORAGE_KEY);
    if (FORMATS.indexOf(saved) !== -1) format = saved;
  } catch (err) {}

  render();
})();
</script>
```

## Customize

| What | How |
| --- | --- |
| Times | Change `data-minutes` on each row. Minutes are counted from midnight. |
| Rows | Add or remove `.schedule__row` elements; the script picks up every `.schedule__time`. |
| Labels | Change the button text, then update `FORMATS` and `MODES` to match. |
| Clock style | Edit `formatTime` to add seconds, a leading zero on hours, or another convention. |
| Colours | Change the hex values in the CSS, or swap them for CSS variables. |
| Remembered choice | Change `STORAGE_KEY` if you use several copies on one origin. |
| Default format | Change `var format = "12"` and the initial `data-format` attributes. |

## Notes

- Times live in `data-minutes`, not in the label. The script formats them on
  every render, so the rows can never drift apart.
- The switch needs `data-format` on the wrapper; the CSS uses it to position the
  thumb.
- `role="group"` plus `aria-pressed` on each button is enough for screen readers.
  The status paragraph announces each change.
- The `localStorage` calls are wrapped in `try/catch` so private browsing and
  blocked storage do not break the switch.

## License

MIT.
