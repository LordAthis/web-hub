# Web Hub

Interaktív anyagok gyűjteménye GitHub Pages-en.

## Struktúra

```
web-hub/
├── index.html              ← Főoldal (kártyás lista + kereső + szűrő)
├── materials.json          ← Az összes anyag adatai (ezt szerkeszd!)
├── itil/
│   └── index.html          ← ITIL interaktív anyag
├── masik-tema/
│   └── index.html
└── README.md
```

## Hogyan adj hozzá új anyagot?

1. Hozz létre egy új mappát (pl. `agile/`).
2. Tedd bele az interaktív HTML-t `index.html` néven.
3. Nyisd meg a `materials.json` fájlt, és adj hozzá egy új objektumot:

```json
{
  "id": "agile",
  "title": "Agile – Interaktív bevezető",
  "description": "Rövid leírás az anyagról...",
  "category": "Módszertan",
  "tags": ["Agile", "Scrum", "oktatás"],
  "path": "agile/index.html",
  "date": "2026-12",
  "featured": false
}
```

4. Commit + push → automatikusan megjelenik a főoldalon.

## GitHub Pages beállítás

1. Repository Settings → Pages
2. Source: `main` branch, `/ (root)`
3. URL: `https://FELHASZNALONEVED.github.io/web-hub/`
