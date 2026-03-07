# Plan: Astro-Website für KPI-Reporting SaaS erstellen

**Erstellt:** 2026-03-07
**Status:** Teilweise implementiert (Landingpage)
**Anforderung:** Persönliche/Produkt-Website mit Astro aufbauen — zweisprachig (DE/EN), mit Blog, als zentrale Anlaufstelle für das KPI-Reporting SaaS-Produkt.

---

## Überblick

### Was dieser Plan erreicht

Aufbau einer vollständigen, zweisprachigen Website im Unterordner `site/` mit Astro als Static Site Generator. Die Website enthält alle geplanten Seiten (Home, Über mich, Leistungen/Produkt, Portfolio, Blog, Kontakt), ein durchgängiges Design-System basierend auf den definierten Farben und Typografie, sowie eine Markdown-basierte Blog-Infrastruktur. Die Seite wird für Netlify-Deployment vorbereitet.

### Warum das wichtig ist

Die Website ist die strategische Priorität Nr. 1 für 2026 — sie macht das Produkt sichtbar, positioniert Hansjörg als Ansprechpartner und generiert erste Leads im österreichischen KMU-Markt.

---

## Aktueller Zustand

### Relevante bestehende Struktur

- `context/strategy.md` — Seitenstruktur und Tech-Entscheidung (Astro) definiert
- `context/current-data.md` — Design-Richtung, Farben, Typografie, technische Anforderungen
- `context/business-info.md` — Produktbeschreibung, Zielgruppe, Kernnutzen
- `context/personal-info.md` — Rolle und Verantwortlichkeiten
- Node.js v22.19.0 und npm 10.9.3 sind installiert

### Lücken oder Probleme, die adressiert werden

- Kein Astro-Projekt vorhanden — muss von Grund auf erstellt werden
- Kein Design-System dokumentiert — Farben/Typo existieren nur in `context/current-data.md`
- Keine Website-Inhalte vorhanden — Platzhaltertexte werden erstellt
- CLAUDE.md enthält keine projektspezifischen Informationen zur Website
- Kein Git-Repository initialisiert

---

## Vorgeschlagene Änderungen

### Zusammenfassung der Änderungen

- Astro-Projekt in `site/` initialisieren und konfigurieren
- Design-System mit CSS Custom Properties aufbauen
- Layout-Komponenten erstellen (Header, Footer, Navigation)
- Alle 6 Seiten erstellen (DE als Standard, EN als Übersetzung)
- Blog-Infrastruktur mit Astro Content Collections aufbauen
- Einen Beispiel-Blogpost erstellen
- Kontaktformular (statisch, Netlify Forms)
- Netlify-Konfiguration anlegen
- Git-Repository initialisieren
- CLAUDE.md aktualisieren
- Design-System-Referenz in `reference/` dokumentieren

### Neue Dateien erstellen

| Dateipfad | Zweck |
| --- | --- |
| `site/package.json` | Projektabhängigkeiten und Scripts |
| `site/astro.config.mjs` | Astro-Konfiguration mit i18n |
| `site/tsconfig.json` | TypeScript-Konfiguration |
| `site/public/favicon.svg` | Platzhalter-Favicon |
| `site/src/styles/global.css` | Design-System: Farben, Typografie, Base-Styles |
| `site/src/layouts/BaseLayout.astro` | Basis-Layout mit Head, Header, Footer |
| `site/src/components/Header.astro` | Navigation mit Sprachumschalter |
| `site/src/components/Footer.astro` | Footer mit Kontaktinfo |
| `site/src/components/Hero.astro` | Hero-Sektion für Startseite |
| `site/src/components/FeatureCard.astro` | Wiederverwendbare Feature-Karte |
| `site/src/components/ContactForm.astro` | Kontaktformular-Komponente |
| `site/src/components/BlogPostCard.astro` | Blog-Vorschau-Karte |
| `site/src/components/LanguageSwitcher.astro` | DE/EN Umschalter |
| `site/src/pages/de/index.astro` | Startseite (DE) |
| `site/src/pages/de/ueber-mich.astro` | Über mich (DE) |
| `site/src/pages/de/leistungen.astro` | Leistungen/Produkt (DE) |
| `site/src/pages/de/portfolio.astro` | Portfolio/Referenzen (DE) |
| `site/src/pages/de/blog/index.astro` | Blog-Übersicht (DE) |
| `site/src/pages/de/blog/[...slug].astro` | Blog-Einzelseite (DE) |
| `site/src/pages/de/kontakt.astro` | Kontakt (DE) |
| `site/src/pages/en/index.astro` | Homepage (EN) |
| `site/src/pages/en/about.astro` | About (EN) |
| `site/src/pages/en/services.astro` | Services/Product (EN) |
| `site/src/pages/en/portfolio.astro` | Portfolio (EN) |
| `site/src/pages/en/blog/index.astro` | Blog overview (EN) |
| `site/src/pages/en/blog/[...slug].astro` | Blog post page (EN) |
| `site/src/pages/en/contact.astro` | Contact (EN) |
| `site/src/pages/index.astro` | Root-Redirect zu `/de/` |
| `site/src/content/config.ts` | Content Collections Schema (Blog) |
| `site/src/content/blog/de/erster-beitrag.md` | Beispiel-Blogpost (DE) |
| `site/src/content/blog/en/first-post.md` | Example blog post (EN) |
| `site/src/i18n/ui.ts` | UI-Übersetzungen (Navigation, Buttons, Labels) |
| `site/netlify.toml` | Netlify-Deployment-Konfiguration |
| `site/.gitignore` | Git-Ignore für node_modules, dist, .astro |
| `reference/design-system.md` | Design-System-Dokumentation |

### Zu ändernde Dateien

| Dateipfad | Änderungen |
| --- | --- |
| `CLAUDE.md` | Tech-Stack, Build-Commands, Projektstruktur, Design-System-Referenz ergänzen |
| `context/current-data.md` | Akzentfarbe auf #4ECDC4 (Teal) aktualisieren, Status aktualisieren |

### Zu löschende Dateien

Keine.

---

## Design-Entscheidungen

### Getroffene Schlüsselentscheidungen

1. **Ordnerbasiertes i18n (`/de/`, `/en/`)**: Klare URL-Struktur, besser für SEO, einfacher zu pflegen als Content-Collections-basiertes i18n. Deutsch ist Standardsprache (Root leitet zu `/de/` weiter).
2. **CSS Custom Properties statt Tailwind**: Minimaler Overhead, keine zusätzliche Abhängigkeit, volle Kontrolle über das Design-System. Für eine Website dieser Größe ist Tailwind Overkill.
3. **Netlify Forms für Kontakt**: Kein Backend nötig, funktioniert out-of-the-box mit statischen Seiten, kostenlos im Free-Tier.
4. **Content Collections für Blog**: Astros eingebautes System für typisierte Markdown-Inhalte — validiert Frontmatter, generiert Typen automatisch.
5. **Akzentfarbe #4ECDC4 (Teal)**: Harmoniert mit Blau-Anthrazit, modern und frisch, guter Kontrast auf dunklem und hellem Hintergrund.
6. **Inter als Schriftart**: Über Google Fonts oder selbst gehostet — professionell, gut lesbar, kostenlos.
7. **Platzhaltertexte**: Alle Seiten werden mit realistischen Platzhaltertexten erstellt, die später durch echte Inhalte ersetzt werden.

### Betrachtete Alternativen

- **Tailwind CSS**: Verworfen — zu viel Setup-Overhead für die aktuelle Seitenzahl. CSS Custom Properties sind leichtgewichtiger und reichen aus.
- **i18n über Astro Content Collections mit Locale-Feld**: Verworfen — ordnerbasiert ist intuitiver und die URL-Struktur ist sofort klar.
- **Formspree/Andere für Kontaktformular**: Verworfen — Netlify Forms ist nahtlos integriert, kein Extra-Account nötig.

### Offene Fragen

1. **Soll "Über mich" als eigenständige Seite bleiben oder in die Startseite integriert werden?** (Empfehlung: eigenständig, wie in der Strategie geplant)
2. **Portfolio-Seite:** Da noch keine Referenzen/Use Cases vorhanden sind — soll die Seite trotzdem erstellt werden mit Platzhaltern, oder erst später hinzugefügt werden?
3. **Fotos/Bilder:** Hast du ein Profilfoto oder Produktbilder, die eingebaut werden sollen? Oder arbeiten wir zunächst nur mit Platzhaltern?
4. **Kontaktdaten:** Welche Kontaktinformationen sollen auf der Website angezeigt werden (E-Mail, Telefon, Adresse, Social Media)?
5. **Impressum/Datenschutz:** In Österreich gesetzlich vorgeschrieben — sollen diese Seiten mit erstellt werden? (Empfehlung: ja, als Platzhalter)

---

## Schritt-für-Schritt-Aufgaben

### Schritt 1: Astro-Projekt initialisieren

Neues Astro-Projekt im Unterordner `site/` erstellen und Abhängigkeiten installieren.

**Aktionen:**

- `npm create astro@latest -- site/ --template minimal --no-install --no-git`
- `cd site && npm install`
- Astro-Konfiguration (`astro.config.mjs`) anpassen: Site-URL, i18n-Einstellungen, Output-Modus static
- TypeScript-Konfiguration anpassen

**Betroffene Dateien:**

- `site/package.json`
- `site/astro.config.mjs`
- `site/tsconfig.json`

---

### Schritt 2: Design-System aufbauen

Globale CSS-Datei mit Custom Properties für Farben, Typografie, Spacing und Base-Styles erstellen. Inter-Schriftart einbinden.

**Aktionen:**

- `site/src/styles/global.css` erstellen mit:
  - CSS Custom Properties: `--color-primary: #1E2A3A`, `--color-primary-light: #2B3A4E`, `--color-accent: #4ECDC4`, `--color-bg: #F5F5F3`, `--color-text: #1E2A3A`, `--color-text-light: #5A6B7D`
  - Typografie: Inter via `@import` von Google Fonts, Font-Sizes, Line-Heights
  - CSS Reset / Base-Styles
  - Utility-Klassen: `.container`, `.btn`, `.btn-accent`, `.section`
- Design-System in `reference/design-system.md` dokumentieren

**Betroffene Dateien:**

- `site/src/styles/global.css`
- `reference/design-system.md`

---

### Schritt 3: i18n-System einrichten

Übersetzungsdatei für UI-Texte (Navigation, Buttons, Labels) erstellen.

**Aktionen:**

- `site/src/i18n/ui.ts` erstellen mit:
  - Navigation-Labels (DE/EN)
  - Button-Texte
  - Footer-Texte
  - Allgemeine Labels (z.B. "Weiterlesen", "Read more")
- Helper-Funktion für Übersetzungszugriff

**Betroffene Dateien:**

- `site/src/i18n/ui.ts`

---

### Schritt 4: Layout-Komponenten erstellen

Basis-Layout, Header mit Navigation und Sprachumschalter, Footer erstellen.

**Aktionen:**

- `BaseLayout.astro`: HTML-Grundstruktur, Head mit Meta-Tags, Global CSS einbinden, Slot für Seiteninhalt
- `Header.astro`: Logo/Name-Platzhalter, responsive Navigation, Sprachumschalter (DE/EN)
- `Footer.astro`: Copyright, Links zu Impressum/Datenschutz, Kontaktinfo
- `LanguageSwitcher.astro`: Einfacher DE/EN-Toggle, leitet zur gleichen Seite in der anderen Sprache

**Betroffene Dateien:**

- `site/src/layouts/BaseLayout.astro`
- `site/src/components/Header.astro`
- `site/src/components/Footer.astro`
- `site/src/components/LanguageSwitcher.astro`

---

### Schritt 5: Wiederverwendbare Komponenten erstellen

Hero, FeatureCard, ContactForm und BlogPostCard erstellen.

**Aktionen:**

- `Hero.astro`: Große Headline, Subline, CTA-Button, Hintergrundbild-Platzhalter
- `FeatureCard.astro`: Icon-Platzhalter, Titel, Beschreibung — für Leistungen-Seite
- `ContactForm.astro`: Name, E-Mail, Nachricht, Submit-Button — konfiguriert für Netlify Forms
- `BlogPostCard.astro`: Titel, Datum, Excerpt, Link — für Blog-Übersicht

**Betroffene Dateien:**

- `site/src/components/Hero.astro`
- `site/src/components/FeatureCard.astro`
- `site/src/components/ContactForm.astro`
- `site/src/components/BlogPostCard.astro`

---

### Schritt 6: Content Collections für Blog konfigurieren

Astro Content Collections Schema definieren und Beispiel-Blogposts erstellen.

**Aktionen:**

- `site/src/content/config.ts`: Blog-Collection definieren mit Schema (title, description, date, author, lang)
- `site/src/content/blog/de/erster-beitrag.md`: Beispiel-Blogpost über KPI-Reporting
- `site/src/content/blog/en/first-post.md`: Englische Version des Beispiel-Posts

**Betroffene Dateien:**

- `site/src/content/config.ts`
- `site/src/content/blog/de/erster-beitrag.md`
- `site/src/content/blog/en/first-post.md`

---

### Schritt 7: Deutsche Seiten erstellen

Alle 6 Seiten in `/de/` mit Platzhalterinhalten erstellen.

**Aktionen:**

- `index.astro`: Hero mit Wertversprechen, Feature-Highlights, CTA
- `ueber-mich.astro`: Vorstellung Hansjörg, Expertise, Vision
- `leistungen.astro`: SaaS-Features mit FeatureCards (Automatische KPI-Aggregation, Zeitvergleiche, Custom Branding, Auto-Mailversand)
- `portfolio.astro`: Platzhalter für zukünftige Referenzen/Use Cases
- `blog/index.astro`: Blog-Übersicht mit BlogPostCards
- `blog/[...slug].astro`: Dynamische Blog-Einzelseite
- `kontakt.astro`: ContactForm + Kontaktinfos

**Betroffene Dateien:**

- `site/src/pages/de/index.astro`
- `site/src/pages/de/ueber-mich.astro`
- `site/src/pages/de/leistungen.astro`
- `site/src/pages/de/portfolio.astro`
- `site/src/pages/de/blog/index.astro`
- `site/src/pages/de/blog/[...slug].astro`
- `site/src/pages/de/kontakt.astro`

---

### Schritt 8: Englische Seiten erstellen

Alle 6 Seiten in `/en/` mit übersetzten Platzhalterinhalten erstellen.

**Aktionen:**

- Inhaltlich identische Struktur wie die deutschen Seiten, mit englischen Texten
- Navigation und UI-Elemente verwenden die i18n-Übersetzungen

**Betroffene Dateien:**

- `site/src/pages/en/index.astro`
- `site/src/pages/en/about.astro`
- `site/src/pages/en/services.astro`
- `site/src/pages/en/portfolio.astro`
- `site/src/pages/en/blog/index.astro`
- `site/src/pages/en/blog/[...slug].astro`
- `site/src/pages/en/contact.astro`

---

### Schritt 9: Root-Redirect und Favicon

Root-Seite leitet zu `/de/` weiter, Platzhalter-Favicon erstellen.

**Aktionen:**

- `site/src/pages/index.astro`: Meta-Redirect zu `/de/`
- `site/public/favicon.svg`: Einfaches SVG-Favicon in Primärfarbe

**Betroffene Dateien:**

- `site/src/pages/index.astro`
- `site/public/favicon.svg`

---

### Schritt 10: Netlify-Konfiguration

Deployment-Konfiguration für Netlify erstellen.

**Aktionen:**

- `site/netlify.toml`: Build-Command (`npm run build`), Publish-Directory (`dist/`), Node-Version
- `.gitignore` im site-Ordner: `node_modules/`, `dist/`, `.astro/`

**Betroffene Dateien:**

- `site/netlify.toml`
- `site/.gitignore`

---

### Schritt 11: Git-Repository initialisieren

Lokales Git-Repository im Workspace-Root initialisieren.

**Aktionen:**

- `git init` im Workspace-Root
- `.gitignore` im Root erstellen (`.DS_Store`, `node_modules/`)
- Initialen Commit erstellen

**Betroffene Dateien:**

- `.git/` (neues Repository)
- `.gitignore` (Root-Level)

---

### Schritt 12: Build testen

Website lokal bauen und auf Fehler prüfen.

**Aktionen:**

- `cd site && npm run build` ausführen
- Eventuelle Fehler beheben
- `npm run dev` kurz starten, um zu verifizieren, dass der Dev-Server läuft

**Betroffene Dateien:**

- Keine neuen — Fehlerbehebung in bestehenden Dateien falls nötig

---

### Schritt 13: CLAUDE.md und Context-Dateien aktualisieren

Workspace-Dokumentation mit allen projektspezifischen Informationen aktualisieren.

**Aktionen:**

- CLAUDE.md ergänzen um:
  - Tech-Stack (Astro, npm, Netlify)
  - Projektstruktur von `site/`
  - Build/Dev-Commands (`cd site && npm run dev`, `cd site && npm run build`)
  - Design-System-Verweis auf `reference/design-system.md`
  - Git-Workflow
- `context/current-data.md` aktualisieren:
  - Akzentfarbe auf #4ECDC4 ändern
  - Website-Status auf "Grundstruktur erstellt" ändern

**Betroffene Dateien:**

- `CLAUDE.md`
- `context/current-data.md`

---

## Verbindungen & Abhängigkeiten

### Dateien, die diesen Bereich referenzieren

- `CLAUDE.md` — muss Projektstruktur und Commands widerspiegeln
- `context/strategy.md` — definiert die Seitenstruktur (wird nicht geändert, nur referenziert)
- `context/current-data.md` — definiert Design-Richtung (wird aktualisiert)

### Nötige Updates für Konsistenz

- CLAUDE.md muss Tech-Stack und Build-Commands enthalten
- Design-System muss in `reference/design-system.md` dokumentiert werden
- Akzentfarbe in `context/current-data.md` muss aktualisiert werden

### Auswirkungen auf bestehende Workflows

- `/prime` lädt weiterhin CLAUDE.md und context/ — funktioniert wie bisher, mit mehr Kontext
- Neue Workflows: `cd site && npm run dev` für lokale Entwicklung, `cd site && npm run build` für Build-Test
- Git-Workflow kommt hinzu (commit, push)

---

## Validierungs-Checkliste

- [ ] Astro-Projekt in `site/` erstellt und `npm install` erfolgreich
- [ ] `npm run build` läuft ohne Fehler durch
- [ ] `npm run dev` startet den Dev-Server
- [ ] Alle 6 deutschen Seiten erreichbar unter `/de/`
- [ ] Alle 6 englischen Seiten erreichbar unter `/en/`
- [ ] Root `/` leitet zu `/de/` weiter
- [ ] Sprachumschalter wechselt zwischen DE und EN
- [ ] Navigation funktioniert auf allen Seiten
- [ ] Blog-Übersicht zeigt Beispiel-Post
- [ ] Blog-Einzelseite rendert Markdown korrekt
- [ ] Kontaktformular ist sichtbar (Netlify Forms Attribut vorhanden)
- [ ] Design-System konsistent angewendet (Farben, Typografie)
- [ ] Responsive Layout auf Mobile-Breakpoints
- [ ] CLAUDE.md aktualisiert mit Tech-Stack und Commands
- [ ] `reference/design-system.md` erstellt
- [ ] Git-Repository initialisiert mit initialem Commit

---

## Erfolgskriterien

Die Implementierung ist abgeschlossen, wenn:

1. Die Website lokal mit `npm run dev` läuft und alle Seiten in DE und EN zugänglich sind
2. `npm run build` fehlerfrei durchläuft und statische Dateien in `site/dist/` erzeugt
3. Das Design durchgängig die definierten Farben (#1E2A3A, #2B3A4E, #4ECDC4, #F5F5F3) und Inter-Typografie verwendet
4. Die Blog-Infrastruktur funktioniert (Beispiel-Post wird gerendert)
5. CLAUDE.md den aktuellen Workspace-Zustand vollständig widerspiegelt

---

## Notizen

- Alle Texte sind Platzhalter — der User wird sie später durch echte Inhalte ersetzen
- Impressum und Datenschutz sind in Österreich Pflicht (E-Commerce-Gesetz, DSGVO) — sollten mindestens als Platzhalter-Seiten existieren
- Logo und Produktname fehlen noch — das Layout muss so gebaut sein, dass diese leicht nachgerüstet werden können
- Nach dem Website-Aufbau: GitHub-Repository erstellen und mit Netlify verbinden (separater Schritt, erfordert GitHub-Account des Users)
- Bilder/Fotos können später ergänzt werden — vorerst arbeiten wir mit CSS-Platzhaltern oder SVG-Grafiken

---

## Implementierungsnotizen

**Implementiert:** 2026-03-07

### Zusammenfassung

Landingpage als erste Phase umgesetzt:
- Astro-Projekt in `site/` initialisiert (Astro 5.18)
- Design-System mit CSS Custom Properties (global.css)
- Layout mit Header (sticky, Backdrop-Blur) und Footer
- Landingpage mit 5 Sektionen: Hero, Features, How-it-works, About, Contact CTA
- SVG-Icons für Features, SVG-Favicon
- Responsive Design (Mobile-Breakpoints)
- Netlify-Konfiguration vorbereitet
- Git-Repository initialisiert

### Abweichungen vom Plan

- **Reduzierter Scope:** Nur Landingpage statt 6 Seiten — auf Wunsch des Users
- **Kein i18n:** Vorerst nur Deutsch — Englisch wird später ergänzt
- **Kein Blog:** Content Collections und Blog werden später hinzugefügt
- **Kein Kontaktformular:** Stattdessen mailto-Link als CTA — Formular kommt mit der Kontaktseite
- **Apple-Stil:** Layout-Prinzipien von Apple.com übernommen (Weißraum, große Typo, klare Sektionen) mit eigener Farbpalette
- **Schritte 3, 5 (teilw.), 6, 7, 8 übersprungen:** Nicht relevant für Landingpage-only

### Aufgetretene Probleme

Keine
