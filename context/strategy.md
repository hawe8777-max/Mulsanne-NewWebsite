# Strategie

## Aktueller Fokuszeitraum

2026 — Produktentwicklung und Markteintritt

## Strategische Prioritäten

1. Website finalisieren und live bringen — Inhalte, eigenes Video, Fotos
2. Go-to-Market im österreichischen KMU-Markt vorbereiten
3. SaaS-Produkt (Klarblick) weiterentwickeln und marktreif machen
4. Erste Leads über die Website generieren

## Wie Erfolg aussieht

- Website live und professionell, die das Produkt klar kommuniziert
- Erste Interessenten/Leads über die Erstberatungs-CTA
- Klare Positionierung als Lösung für KPI-Reporting-Chaos bei KMUs

## Website-Struktur (implementiert)

- **Landingpage** — Hero, Video, Features, Erstberatung-CTA, So funktioniert es, Über mich
- **Header** — Logo, Leistungen, Über mich, Kontakt (verlinkt auf Erstberatung)
- **Footer** — Logo, Tagline, Navigation, Copyright

## Website-Struktur (geplant)

- **Blog** — Inhalte zu KPIs, Reporting, Digitalisierung für KMUs (Markdown-basiert)
- **Englische Version** — i18n über Astro
- **Kontaktformular** — Ersetzt mailto-Link
- **Referenzen/Use Cases** — Wenn verfügbar

## Technische Entscheidung

- **Astro 5.18** als Static Site Generator — ideal weil:
  - Blog-Posts als Markdown-Dateien (leicht neue Inhalte erstellen)
  - Schnelle Ladezeiten (statisches HTML)
  - Eingebaute i18n-Unterstützung für DE/EN
  - Minimaler Wartungsaufwand
  - Einfaches Deployment (Netlify vorbereitet)
