# Tech-Stack

## Website

- **Framework:** Astro 5.18 (Static Site Generator)
- **Sprache:** HTML, CSS, JavaScript (kein Frontend-Framework nötig)
- **Styling:** Vanilla CSS mit Custom Properties (Design-System)
- **Fonts:** Inter via Google Fonts
- **Package Manager:** npm
- **Deployment:** Netlify (vorbereitet via netlify.toml)

## Entwicklung

- **Dev-Server:** `cd site && npm run dev` (localhost:4321)
- **Dev-Server (Netzwerk):** `cd site && npx astro dev --host`
- **Build:** `cd site && npm run build` (Output: site/dist/)
- **Preview:** `cd site && npm run preview`

## Warum Astro

- Statisches HTML — schnelle Ladezeiten, gut für SEO
- Markdown-basierter Blog — leicht neue Inhalte erstellen
- i18n-Unterstützung eingebaut (DE/EN geplant)
- Minimaler JavaScript-Overhead
- Einfaches Deployment auf Netlify/Vercel
- Keine Datenbank nötig

## Geplante Integrationen

- Kontaktformular (Netlify Forms oder externes Tool)
- Analytics (Plausible oder ähnlich, DSGVO-konform)
- Newsletter-Integration (wenn relevant)
- CMS für Blog (optional — Markdown reicht initial)

