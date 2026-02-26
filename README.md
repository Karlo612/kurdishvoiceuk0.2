# Kurdish Voice UK — Interactive History

An interactive single-page web report on the British-Kurdish partnership, built with Tailwind CSS and a tabbed layout.

## Preview

Open `index.html` in a web browser:

- **Option 1:** Double-click `index.html` or drag it into your browser window.
- **Option 2:** From the project directory, run a local server:

  ```bash
  # Python 3
  python3 -m http.server 8080

  # PHP
  php -S localhost:8080

  # Node.js (with npx)
  npx serve .
  ```

  Then visit `http://localhost:8080`.

## Features

- **Tabbed navigation** — History, Treaties, and Community tabs.
- **British-Kurdish timeline** — 1910s–1920s Imperial Architects, 1991 Operation Haven, 2014–Present Operation Shader (with hover effects).
- **Treaty comparison** — Sèvres (1920) vs Lausanne (1923) cards with PROMISE/REVERSAL labels.
- **Diaspora section** — Census data (Greater London, West Midlands, North West), key figures (Nadhim Zahawi, Feryal Clark), genocide recognition, and civic/health contributions.
- **Works cited** — 16 sources with clickable links in the footer.

## Structure

```
kurdishvoiceuk0.2/
├── index.html   # Self-contained page (Tailwind CDN + inline styles/script)
└── README.md    # This file
```

## Technologies

- HTML5
- [Tailwind CSS](https://cdn.tailwindcss.com) (CDN)
- Vanilla JavaScript (inline, no build step)
