# Servery Buddy

A chatbot for the canteens (serveries) of **Constructor University Bremen**, run by Scolarest.
Students can ask about the menu, opening hours, halal and vegetarian food, payment and prices.

## Project structure

```
servery-buddy/
├── app/
│   ├── index.html    # the whole chatbot: layout, styles, data and logic
│   ├── main.js       # opens index.html as a Windows desktop app (Electron)
│   └── package.json  # app name and entry point for the desktop build
├── package.json      # project scripts: start and build:win
├── CLAUDE.md         # notes for Claude Code when working on this project
└── README.md
```

## How it works

The page has three parts:

1. **Chat screen**: questions, answers, suggested questions and an "Open right now" board (Bremen time).
2. **Canteen data**: the block marked `CANTEEN DATA` near the top of the script in `app/index.html`.
   It holds `LOCATIONS` (opening hours), `MENU` (one entry per weekday, 0 = Sunday) and `FACTS`.
3. **Brain**, with two modes:
   - **AI mode**: when the page runs as a Claude artifact, the question plus all canteen data goes to Claude,
     which must answer only from those facts.
   - **Offline mode**: keyword matching (`offline()` function) finds the topic (menu, hours, halal, vegetarian,
     payment, prices…) and the day (today, tomorrow, Monday…) and fills in a ready-made answer.
     Used in a normal browser, in the desktop app, or if the AI fails.

## Run it

- **In a browser:** double-click `app/index.html`.
- **As a desktop app** (needs [Node.js](https://nodejs.org)):
  ```
  npm install
  npm start
  ```
- **Build the Windows .exe:**
  ```
  npm run build:win
  ```
  The app appears in `dist/Servery Buddy-win32-x64/Servery Buddy.exe`.

## Update the menu

Edit the `MENU` object in `app/index.html`. Each weekday has `soup`, `lunch1`, `lunch2`, `veggie`, `green`
(Green Hub, `null` on weekends), `dinner1` (College 3, halal) and `dinner2` (Nordmetall Food Court & College 3).

## Data sources

- Dining services: https://constructor.university/student-life/accomodation/dining-services
- Weekly menu and opening hours: https://wonderl.ink/@scolarest
- Menu in the code: Scolarest week 19–25 Oct 2026 (sample data). Prices are not published online.
