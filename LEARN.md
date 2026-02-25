# 📚 How TaviNote Works (LEARN.md)

TaviNote is built entirely with HTML, CSS, and JavaScript — no frameworks, no servers.  
This guide explains how it works, in plain language.

---

## 🏗️ The Big Picture

```
Browser
├── index.html  → The "skeleton" (buttons, inputs, menus)
├── style.css   → The "appearance" (colors, sizes, animations)
└── app.js      → The "behavior" (what happens when you click)
```

> 💡 **Analogy:** HTML is the building's blueprint, CSS is the interior design, JavaScript is the electrical wiring.

---

## 📦 How Data is Saved

TaviNote uses **localStorage** — a built-in browser feature that saves data without needing a server.

```
How saving works:
1. User writes a note
2. app.js converts the data to JSON format
3. Saved to localStorage (survives browser close)
4. Next time the app opens, it reads from localStorage
```

> ⚠️ **Note:** If you clear your browser data, TaviNote data will also be deleted.

---

## 🧩 How Key Features Work

### 📍 Nearby Search (GPS)
1. Browser's **Geolocation API** gets your current coordinates
2. **Overpass API** (OpenStreetMap database) searches for POIs within 1km
3. Results are displayed on a map using **Leaflet.js**

### 💱 Currency Converter
1. User enters an amount and selects currencies
2. "Fetch Latest Rate" calls the **ExchangeRate API** for live rates
3. `amount × rate = result` is calculated and displayed

### 👜 Packing Checklist
1. Selecting a template loads a pre-built list of items
2. Checking an item sets `checked: true` and adds a strikethrough
3. Progress bar = `checked items ÷ total items × 100%`

### 💰 Bill Splitting
1. Member names are entered when creating a trip
2. Each expense records who paid
3. App calculates:
   - `total ÷ number of members = per person share`
   - `amount paid − share = difference`
   - Positive = person receives money back; Negative = person owes money

### 🗳️ Group Vote
1. Enter a question and options, then create the poll
2. Tapping an option increments its `votes` count
3. Bar width = `option votes ÷ total votes × 100%`

### 📄 Itinerary Export
1. Click the button to auto-generate HTML from trip data
2. Opens in a new window → use browser print to save as PDF

---

## 🎨 How the Design Works

### CSS Custom Properties
Colors and sizes are stored as variables:
```css
--accent: #7CB69D;     /* Main green color */
--bg-card: #ffffff;    /* Card background */
--radius: 12px;        /* Border radius */
```
> Dark mode just reassigns these variable values — the whole theme changes with a few lines of CSS!

### Animations
The memo board "pin" animation is done with CSS `@keyframes`:
```
1. Memo drops from above (translateY)
2. Slight wobble (rotate)
3. Settles into place
```

---

## 🔰 How to Read the Code

1. **Start with `index.html`** — understand what buttons and sections exist
2. **Read `init()` in `app.js`** — see how button clicks are connected
3. **Find the feature's render function** — e.g. `renderPolls()` for polls
4. **Search `style.css`** by class name to find the matching styles

---

## 📖 Learn More

| Topic | Resource |
|-------|----------|
| HTML/CSS/JS basics | [MDN Web Docs](https://developer.mozilla.org/en-US/) |
| Leaflet.js (maps) | [Leaflet Tutorials](https://leafletjs.com/examples.html) |
| localStorage | [MDN localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) |
| CSS Animations | [MDN CSS Animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations) |
| Geolocation API | [MDN Geolocation](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API) |

---

Happy learning! 🎓✨
