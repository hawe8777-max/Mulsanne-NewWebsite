# Aktuelle Daten

## Aktueller Stand

- **Produkt:** In Entwicklung (Pre-Launch)
- **Produktname:** Klarblick
- **Website:** Landingpage fertig — Astro-Projekt in `site/`, lokal lauffähig
- **Deployment:** Netlify vorbereitet (`netlify.toml` vorhanden), noch nicht live
- **Domain:** Vorhanden (Details folgen)

## Website-Sektionen (aktuell implementiert)

1. **Hero** — Headline, Subline, 2 CTAs, animierte Daten-Hub-Grafik (SVG mit Gebäude-Icon, Orbital-Ringen, Daten-Nodes, fließende Pakete)
2. **Video** — YouTube-Embed (Platzhalter-Video)
3. **Features** — 4 Karten: Automatische Aggregation, Zeitraum-Vergleiche, Ihr Branding, Automatischer Versand
4. **Kostenlose Erstberatung** — CTA-Section mit 4 Benefits (individuelle Icons), mailto-Link
5. **So funktioniert es** — 3-Schritte mit Verbindungspfeilen (Datenquellen → KPIs → Report)
6. **Über mich** — Text + Dashboard-Mockup-Grafik (SVG mit KPI-Cards, Balkendiagramm, animierte Balken)
7. **Footer** — Logo, Tagline, Navigation, Copyright

## Technische Anforderungen Website

- Einfach zu bearbeiten und zu pflegen
- Neue Inhalte (z.B. Blog-Posts) sollen leicht online gestellt werden können
- **Tech-Stack: Astro 5.18** — statischer Site-Generator, schnell, Markdown-basierter Blog, i18n-fähig, wartungsarm
- **Zweisprachig:** Deutsch (implementiert) und Englisch (geplant)

## Design-System (implementiert)

- **Primärfarben:** `#1E2A3A` (dunkel), `#2B3A4E` / `#3A4D63` (heller, für Sections)
- **Hintergrund:** `#F5F5F3` (warm Off-White), `#FFFFFF` (Weiß für Cards)
- **Akzentfarbe:** `#0097B2` (Teal) für Buttons, Icons, Highlights
- **Typografie:** Inter (Sans-Serif), importiert via Google Fonts
- **Stil:** Apple-inspirierte Klarheit, abgerundete Ecken (32px für Sections, 16px für Cards), viel Weißraum
- **Animationen:** Scroll-triggered fade-in, Hero-Animation mit SVG, Dashboard-Balken wachsen beim Scroll
- **Buttons:** Pill-Shape (100px radius), Accent mit Glow-Shadow, Outline mit Hover-Lift
- **Feature-Cards:** Subtile Borders, Hover-Lift mit Accent-Border
- **Dunkle Sections:** Abgerundete Ecken statt harter Kanten, helleres Blau-Grau (#2B3A4E)

## Offene Punkte

- Video-Section: Platzhalter-Video, eigenes Video noch zu erstellen
- Foto für "Über mich" fehlt (Dashboard-Mockup als Platzhalter)
- Domain-Details werden später besprochen
- Logo noch zu erstellen (aktuell Text "Klarblick")
- Kontaktformular statt mailto (geplant)
- Blog-Funktionalität (geplant)
- Englische Version (geplant)
- Deployment auf Netlify (vorbereitet, nicht verbunden)
