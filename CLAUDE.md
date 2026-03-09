# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Klarblick** — SaaS-Produkt für automatisiertes KPI-Reporting für KMUs in Österreich. Dieses Repository enthält:

1. **Website** (`site/`) — Astro 5.18 Landingpage, statisch, Netlify-Deployment vorbereitet
2. **Backend** — Supabase (Postgres + Edge Functions), Multi-Tenant, RLS-enforced
3. **Context** (`context/`) — Strategie-, Produkt- und Marketing-Dokumentation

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
├── supabase/              # DB-Migrationen & Edge Functions
└── netlify.toml           # Deployment-Konfiguration
```

## Commands

### Website (Astro)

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

### Supabase (Backend)

```bash
npx supabase start          # Lokaler Stack starten
npx supabase stop           # Lokaler Stack stoppen
npx supabase functions serve # Edge Functions lokal
npx supabase db push        # Migrationen anwenden
npx supabase db pull        # Remote-Schema pullen
npx supabase migration new <name>  # Neue Migration
npx supabase db diff        # Schema-Diff
```

## Architecture

### Website (Astro 5.18)

- Static Site Generator, Netlify-Deployment
- Design-System: `#1E2A3A` (dunkel), `#0097B2` (Teal Accent), Inter Font
- Apple-inspiriertes Design mit Scroll-Animationen
- Landingpage implementiert: Hero, Video, Features, CTA, How-it-works, About, Footer
- Geplant: Blog (Markdown), i18n (DE/EN), Kontaktformular

### Database Schema (multi-tenant, RLS-enforced)

Two parallel authorization models coexist:

1. **Org-based** (`orgs` / `org_members`): roles are `admin`, `editor`, `viewer`. Helper functions `has_org_role()`, `is_org_member()`, `run_belongs_to_member()` drive RLS policies for KPI data.
2. **Tenant-based** (`tenants` / `tenant_memberships` / `tenant_settings`): membership check via `tenant_memberships`. `tenant_settings.project_acl_enabled` toggles per-project ACL — when off, all tenant members see all projects; when on, `project_memberships` is checked. Helper: `has_project_access()`.

Core KPI tables, all scoped by `tenant_id` + `project_id`:
- `kpi_runs` — one row per (tenant, project, quarter). Unique on `(tenant_id, project_id, quarter_label)`.
- `kpi_metrics` — raw metric rows per run. Unique on `(run_id, source, metric_key, dimensions)`.
- `kpi_derived` — computed period-over-period values (QoQ/YoY). PK: `(run_id, source, metric_key)`.
- `kpi_reports` — generated report markdown/JSON per run. One report per run (`run_id` is unique).

Views: `v_kpi_report_bundle`, `v_latest_project_report`, `v_project_kpi_scorecard`.

All tables have RLS enabled. Write access to `kpi_runs` requires `editor` or `admin` org role.

### Edge Functions (Deno, `supabase/functions/`)

- **`kpi-run-upsert`** — POST endpoint that upserts a `kpi_runs` row. Requires `tenant_id`, `project_id`, `quarter_label`, `period_start`, `period_end`. Uses service role key (bypasses RLS). JWT verification is enabled in config.

Edge functions use Deno with import maps defined in per-function `deno.json` files. The runtime is configured for Deno 2 in `supabase/config.toml`.

### Migrations

Located in `supabase/migrations/`, ordered by timestamp. The initial migration (`20260225201222_remote_schema.sql`) contains the full schema. Schema was pulled from a remote Supabase project.
