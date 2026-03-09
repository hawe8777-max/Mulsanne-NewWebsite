# Website-Struktur

## Aktuelle Seiten

### Landingpage (/)
- Hero mit animierter Daten-Hub-Grafik
- Video-Section (Platzhalter)
- Features (4 Karten)
- Kostenlose Erstberatung CTA
- So funktioniert es (3 Schritte)
- Über mich + Dashboard-Mockup
- Footer

## Geplante Seiten

### Blog (/blog)
- Markdown-basierte Artikel
- Kategorien: KPI-Wissen, Reporting-Praxis, Digitalisierung, Klarblick-Updates
- SEO-optimiert mit Meta-Tags

### Über uns (/about) — optional
- Erweiterte Gründer-Story
- Mission und Vision
- Team (wenn wachsend)

### Produkt (/product) — optional
- Detaillierte Feature-Beschreibung
- Screenshots / Mockups
- Preisübersicht (wenn definiert)

## Technische Struktur

```
site/
├── src/
│   ├── pages/          # Astro-Seiten
│   │   └── index.astro # Landingpage
│   ├── components/     # Header, Footer
│   ├── layouts/        # BaseLayout
│   └── styles/         # global.css (Design-System)
├── public/             # Statische Assets
├── astro.config.mjs
└── package.json
```

## Navigation

- **Header:** Klarblick (Logo) | Leistungen | Über mich | Kontakt
- **Footer:** Klarblick + Tagline | Leistungen | Über mich | Kontakt | Copyright
