# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Klarblick** — Website und Marketing-Workspace für ein SaaS-Produkt für automatisiertes KPI-Reporting für KMUs in Österreich. Dieses Repository enthält:

1. **Website** (`site/`) — Astro 5.18 Landingpage, statisch, Netlify-Deployment vorbereitet
2. **Context** (`context/`) — Strategie-, Produkt- und Marketing-Dokumentation

Das Supabase-Backend (Postgres + Edge Functions) lebt in einem separaten Workspace.

## Workspace-Struktur

```
├── site/                  # Astro-Website (Landingpage)
│   ├── src/pages/         # Astro-Seiten (index.astro)
│   ├── src/components/    # Header, Footer
│   ├── src/layouts/       # BaseLayout
│   ├── src/styles/        # global.css (Design-System)
│   └── public/            # Statische Assets
├── context/               # Strategie & Dokumentation
│   ├── business-info.md   # Produktbeschreibung, Zielgruppe
│   ├── personal-info.md   # Gründer-Info
│   ├── strategy.md        # Strategische Prioritäten 2026
│   ├── current-data.md    # Aktueller Projektstatus
│   ├── product-features.md# Feature-Übersicht
│   ├── positioning.md     # Positionierung & Differenzierung
│   ├── ideal-customer.md  # ICP & Schmerzpunkte
│   ├── pricing.md         # Preismodell (in Entwicklung)
│   ├── value-proposition.md # Kernversprechen
│   ├── content-strategy.md# Content-Säulen & Formate
│   ├── keyword-strategy.md# SEO-Keywords
│   ├── knowledge.md       # Branchen-Wissen & KPI-Übersicht
│   ├── site-structure.md  # Website-Architektur
│   └── tech-stack.md      # Technische Entscheidungen
├── plans/                 # Implementierungspläne
├── outputs/               # Generierte Artefakte
├── scripts/               # Automatisierung
├── reference/             # Referenzmaterial
└── netlify.toml           # Deployment-Konfiguration
```

## Commands

```bash
# Dev-Server starten
cd site && npm run dev

# Dev-Server im Netzwerk
cd site && npx astro dev --host

# Build
cd site && npm run build

# Preview
cd site && npm run preview
```

## Architecture

### Website (Astro 5.18)

- Static Site Generator, Netlify-Deployment
- Design-System: `#1E2A3A` (dunkel), `#0097B2` (Teal Accent), Inter Font
- Apple-inspiriertes Design mit Scroll-Animationen
- Landingpage implementiert: Hero, Video, Features, CTA, How-it-works, About, Footer
- Geplant: Blog (Markdown), i18n (DE/EN), Kontaktformular
