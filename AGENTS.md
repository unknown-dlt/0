## Cursor Cloud specific instructions

This is a static HTML/CSS/JS website (no build tools, no package manager, no dependencies). The site is a promotional landing page for the "Escape from Sharaga" RPG game.

### Project structure

- `Desktop/escfromsharaga/escapesite.html` — main HTML page
- `Desktop/escfromsharaga/escapedesign.css` — stylesheet
- `Desktop/escfromsharaga/scrpt.js` — vanilla JS (carousel, animated robot, background music)
- `Desktop/escfromsharaga/pic/` — images and sprites
- `Desktop/escfromsharaga/fonts/` — custom fonts
- `Desktop/escfromsharaga/sound/` — background music (MP3)

### Running the dev server

Serve from the project directory so relative asset paths resolve correctly:

```
cd Desktop/escfromsharaga && python3 -m http.server 8080
```

Then open `http://localhost:8080/escapesite.html` in Chrome.

### Notes

- There are no linters, test suites, or build steps — the project is purely static files.
- The landing page shows a dark overlay on load; click the green button to dismiss it and start background music.
- The character carousel uses `scrollLeft` with a hard-coded 1020 px image width; it does not adapt to viewport width.
