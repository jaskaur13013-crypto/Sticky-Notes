# Sticky Notes Web App
### TronixiaTech Internship — Task 01

A fully interactive sticky notes web application built with plain **HTML, CSS, and JavaScript** — no frameworks, no installation required. Just open the file in any browser and start using it!

---

## 🚀 How to Run

1. Download the `sticky-notes.html` file
2. Double-click it
3. It opens directly in your browser — done! 

> No Node.js. No terminal. No installation needed.

---

##  Features

- **Create Notes** — Add new sticky notes with a single click
- **Edit Notes** — Click the pencil icon to edit title and content
- **Delete Notes** — Remove any note instantly
- **Pin Notes** — Pin important notes to keep them on top
- **Color Customization** — Choose from 6 color themes per note
- **Drag & Drop** — Move notes freely anywhere on the board
- **Search** — Filter notes by title or content in real time
- **Color Filter** — Show only notes of a selected color
- **Persistent Storage** — Notes are saved in the browser (localStorage), so they survive page refresh

---

##  Technologies Used

| Technology | Purpose |
|---|---|
| HTML | Page structure and layout |
| CSS | Styling, animations, responsive design |
| JavaScript | App logic — add, edit, delete, drag, save |
| localStorage API | Saving notes persistently in the browser |
| Google Fonts | Handwriting-style fonts (Caveat, Patrick Hand) |

---

##  Project Structure

```
sticky-notes.html   ← Single file, contains everything (HTML + CSS + JS)
README.md           ← This file
```

---

##  App Preview

- Dark cork-board background with a subtle grid
- Colorful sticky notes with tape strip decoration
- Smooth drag-and-drop with slight rotation for a natural feel
- Animated note appearance when added

---

##  How It Works (Brief)

- Each note is stored as an **object** in a JavaScript array
- The array is saved to **localStorage** as a JSON string after every change
- When the page loads, notes are **read back from localStorage**
- The board is re-rendered using `innerHTML` every time notes change
- Drag-and-drop is implemented using **mouse events** (mousedown, mousemove, mouseup)

---

##  Author

**Jasmeet Kaur**
Sticky Notes Web App