# Servery Buddy: notes for Claude

University project: a canteen chatbot for Constructor University Bremen. The student who owns it is new to coding, so explain changes in simple words.

- All chatbot code is in `app/index.html` (HTML + CSS + JavaScript in one file). Keep it a single self-contained file.
- Canteen facts live only in the `CANTEEN DATA` block (`LOCATIONS`, `MENU`, `FACTS`). Never hard-code facts elsewhere.
- Do not invent menu items, prices or opening hours. Prices are not published; the bot must say so.
- Times use the Europe/Berlin time zone (`berlinNow()`).
- Show answers with `textContent`, never `innerHTML`, so text from the AI or the user cannot inject markup.
- After changing the offline brain, test some questions: "What's for lunch today?", "halal food?", "vegetarian tomorrow?", "Is the Coffee Bar open?", "Can I pay with cash?".
- Desktop app: `npm start` to run, `npm run build:win` for the Windows .exe.
