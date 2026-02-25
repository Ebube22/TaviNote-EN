# 🤝 Contributing to TaviNote

Thank you for your interest in contributing to TaviNote!  
Bug reports, feature suggestions, and code improvements are all welcome.

---

## 📋 Ways to Contribute

### 🐛 Found a Bug?

1. Check [Issues](../../issues) to see if it's already reported
2. Create a new Issue with:
   - **What happened** — expected vs actual behavior
   - **Steps to reproduce** — how to trigger the bug
   - **Environment** — browser type and version

### 💡 Feature Request

1. Open an Issue with the `enhancement` label
2. Describe the use case and how it would work

### 🔧 Code Changes

1. **Fork** this repository
2. Create a new branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. Make your changes
4. Commit with a descriptive message:
   ```bash
   git add .
   git commit -m "✨ Feature: Add XYZ"
   ```
5. Push your branch:
   ```bash
   git push origin feature/your-feature-name
   ```
6. Open a **Pull Request**

---

## 📐 Code Style

### File Structure
- `index.html` — HTML structure only
- `style.css` — All visual styling
- `app.js` — All application logic

### Guidelines
- Use CSS custom properties (`var(--accent)` etc.) instead of hardcoded colors
- Match the existing design patterns when adding new UI
- Keep data stored and structured in `localStorage` the same way
- Add JS comments in English

### Commit Message Format
Use emoji prefixes:
- ✨ New feature → `✨ Feature: description`
- 🐛 Bug fix → `🐛 Fix: description`
- 💄 UI change → `💄 UI: description`
- 📝 Documentation → `📝 Docs: description`
- ♻️ Refactor → `♻️ Refactor: description`

---

## 🧪 Testing

TaviNote runs entirely in the browser, so:

1. Open `index.html` in your browser
2. Test the specific feature you changed
3. Make sure existing features still work correctly

---

## 💬 Questions?

Open an Issue or comment on a Pull Request.  
Beginners are very welcome! 😊

---

Thank you for contributing! 🌟
