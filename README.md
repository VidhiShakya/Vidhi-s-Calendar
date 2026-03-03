# 📅 Vidhi's Calendar

> A minimal, frameless desktop calendar widget built with **Electron.js**  
> Displays today's **date** and **month** — always on your desktop, always beautiful.

---

## ✨ Preview

```
┌──────────────────────┐
│   Vidhi's Calendar   │  ← purple pill title badge
│  ┌────────────────┐  │
│  │       4        │  │  ← big day number
│  │     MARCH      │  │  ← month name
│  └────────────────┘  │
└──────────────────────┘
  214px × 228px window
  frameless + transparent
```

---

## 🛠️ Tech Stack

| Technology     | Purpose                              |
|----------------|--------------------------------------|
| Electron.js    | Desktop app wrapper                  |
| HTML           | UI structure                         |
| CSS            | Styling & layout                     |
| JavaScript     | Date logic                           |
| Pixeboy        | Pixel-style font for day & month     |
| Pixelify Sans  | Google Font for the title badge      |

---

## 🗂️ Project Files Overview

```
my-calender/
│
├── main.js             ← Electron entry point (creates the window)
├── index.html          ← App UI (what you see)
├── styles.css          ← All styling, fonts & layout
├── script.js           ← Date logic (reads system clock)
├── package.json        ← Project config & npm scripts
│
└── assets/
    ├── outer-frame-bg.png   ← Background of the whole widget
    ├── inner-frame-bg.png   ← Background of the calendar box
    └── pixeboy/
        └── Pixeboy.ttf      ← Custom pixel font (local, works offline)
```

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org) v18+
- npm

### Install & Run

```bash
# 1. Install dependencies
npm install

# 2. Start the app
npm run start
```

### package.json Scripts

| Script          | Command        | What it does       |
|-----------------|----------------|--------------------|
| `npm run start` | `electron .`   | Launches the app   |

---

## ⚙️ How It Works — Full App Flow

```
npm run start
      │
      ▼
Electron reads main.js
      │
      ▼
Creates a frameless, transparent window (214 × 228 px)
      │
      ▼
Loads index.html inside the window
      │
      ▼
styles.css applies fonts, layout & background images
      │
      ▼
script.js runs → reads system clock
      │
      ▼
Fills #day and #month with today's values
      │
      ▼
Widget appears on screen ✅
```

---

## 🪟 main.js — Window Configuration

```javascript
new BrowserWindow({
  width: 214,            // fixed width in pixels
  height: 228,           // fixed height in pixels
  resizable: false,      // user cannot resize
  maximizable: false,    // no maximize button
  fullscreenable: false, // no fullscreen
  frame: false,          // removes OS title bar & borders
  transparent: true,     // window background is see-through
  webPreferences: {
    contextIsolation: true  // security: isolates web from Node.js
  }
})
```

> ⚠️ Because `frame: false` removes the title bar,  
> CSS `-webkit-app-region: drag` is used to make the window draggable.

**App lifecycle:**

```
app.whenReady()         → waits for Electron to be fully ready
  .then(createWindow)   → then opens the window

app.on("window-all-closed")  → when window is closed:
  Windows / Linux → quit the app ✅
  Mac (darwin)    → stay open in dock (Mac default behavior)
```

---

## 🧠 script.js — Date Logic

```
new Date()  ← gets current system date & time
    │
    ├── .getDate()     →  4            →  shown in  #day
    │
    └── .getMonth()    →  2  (0-based index)
              │
              ▼
         monthNames[2] →  "March"      →  shown in  #month
```

> ⚠️ `getMonth()` starts at **0 for January**, so:
> ```
> Index:  0        1         2      3       4     5  ...
> Month:  January  February  March  April   May   June
> ```

**Connecting JS to HTML:**

```
index.html                          script.js
────────────────────                ──────────────────────────────────────────
<div id="day">  </div>   ←───────  document.getElementById("day").textContent = 4
<div id="month"></div>   ←───────  document.getElementById("month").textContent = "March"
```

---

## 🎨 styles.css — Key Styling

### Window Dragging
```
body  →  -webkit-app-region: drag       ← entire window is draggable
.app  →  -webkit-app-region: drag       ← .app div also draggable
button, input  →  no-drag               ← interactive elements stay clickable
```

### Layout Structure
```
body  (100vw × 100vh, transparent)
 └── .app  (213px wide, column flex, outer-frame-bg.png)
      ├── .title   "Vidhi's Calendar"  — purple pill badge
      └── #calendar  (180px × 161px, inner-frame-bg.png)
           ├── #day    → 8.5rem font, purple stroke outline
           └── #month  → 2rem font, purple stroke outline
```

### Fonts
| Font           | Source       | Used In          |
|----------------|--------------|------------------|
| Pixeboy        | Local `.ttf` | `#day`, `#month` |
| Pixelify Sans  | Google Fonts | `.title`         |

```css
/* Local font — works offline */
@font-face {
  font-family: "Pixeboy";
  src: url('./assets/pixeboy/Pixeboy.ttf') format('truetype');
}

/* Google Font — requires internet */
@import url('https://fonts.googleapis.com/css2?family=Pixelify+Sans...');
```

---

## 🐛 Common Issues

| Problem                          | Cause                                  | Fix                                              |
|----------------------------------|----------------------------------------|--------------------------------------------------|
| Window not draggable             | Missing `-webkit-app-region: drag`     | Add it to `body` and `.app` in CSS              |
| Pixeboy font not showing         | Zip not extracted / wrong path         | Check `assets/pixeboy/Pixeboy.ttf` exists       |
| Pixelify Sans not showing        | No internet connection                 | Requires internet — use local fallback if needed|
| `touch` command fails on Windows | Linux command, not available in PS     | Use `New-Item filename` in PowerShell instead   |
| Window stuck, can't move         | `.app` div blocking body drag region   | Ensure `.app` also has `-webkit-app-region: drag`|

---

## 👩‍💻 Author

**Vidhi** — built with Electron, CSS, and pixel fonts 💜
