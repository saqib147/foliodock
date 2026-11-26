# Product Requirements & Architecture Document (PRD)

**Project:** foliodock *(Working Title — TBD)*  
**License:** MIT (Open Source)  
**Target Stack:** Next.js (App Router) · TypeScript · Tailwind CSS · Supabase (Postgres + Auth + RLS) · Cloudflare R2 · Vercel  
**Hosting Cost Goal:** \$0/month for MVP, Demo & Early Community Scale  

---

## 1. Executive Summary & Vision

Modern users juggle dozens of fragmented tools: browser bookmarks for links, Notion/Google Drive for docs, GitHub for code, and Beacons.ai/Linktree for sharing a public profile. Updating them separately creates constant duplication and clutter.

**foliodock** unifies both worlds into a **50/50 Personal Command Center + Public Creator Hub**:
- **Private Side (50%):** A fast, structured workspace where you organize Projects, Links, Socials, Documents, and Notes across flexible **Spaces** with sub-second `Ctrl+K` / `Cmd+K` quick access.
- **Public Side (50%):** One-click publishing that turns any Space or your main profile into a polished, expressive, Beacons-style public hub (`/u/username` or `/u/username/space-slug`) with rich themes, bento layouts, and zero paywalls.

---

## 2. Target Audience

- **Primary Focus:** Developers, indie makers, and technical creators managing GitHub repos, live demos, API docs, design files, and public portfolios.
- **Universal Engine:** Designed with broad resource intelligence (icons, rich embeds, metadata parsers, flexible layouts) so **students, researchers, freelancers, creators, and general users** can organize virtually anything on the internet effortlessly.

---

## 3. Unique Selling Proposition (USP) — 4 Pillars

| Pillar | Value Proposition | Why Competitors Fall Short |
| :--- | :--- | :--- |
| **1. Organize Once, Share Anywhere** | Maintain one private command center; flip any Space or Card to `Public` or `Unlisted` in one click. | Beacons/Linktree are public-only; Raindrop/bookmarks aren't shareable creator hubs. |
| **2. Universal Smart Cards** | Paste *any* URL (GitHub, Drive, Figma, YouTube, Notion, Spotify, PDFs, socials) to auto-generate rich cards with live metadata, icons, and previews. | Most link-in-bio tools render plain button rows unless you pay for Pro blocks. |
| **3. Project-Centric Grouping** | Dedicated **Project Cards** bundle a repo, live site, docs, status badge, tech stack, and notes into one cohesive unit. | Flat link lists break apart related project assets. |
| **4. 100% Free, Open-Source & Portable** | MIT-licensed, self-hostable, zero forced branding, and 1-click JSON/Markdown export. | Commercial platforms lock themes, analytics, and domains behind \$10–\$30/mo paywalls. |

---

## 4. Information Architecture: Space-as-Canvas

foliodock unifies structured organization with visual canvas freedom:

```mermaid
flowchart TD
    U[User Account] --> H["Primary Hub (/u/username)"]
    U --> S1["Space: Side Projects (Public)"]
    U --> S2["Space: Client Deliverables (Unlisted Token)"]
    U --> S3["Space: Personal Bookmarks & Docs (Private)"]
    S1 --> L1[Layout: Bento Grid / Sections / List]
    L1 --> C1[Project Card: Repo + Live + Docs]
    L1 --> C2[Smart Link Card: Auto OG Preview]
    L1 --> C3[Document Card: Drive / PDF Upload]
    L1 --> C4[Social / Embed Card: YouTube, GitHub, X]
    U -.-> K["Global Ctrl+K Index (All Spaces & Cards)"]
```

- **Spaces (Collections):** Top-level canvases (e.g., *Main Profile*, *Projects*, *Reading List*, *Client Kit*). Each Space chooses its own **Layout Mode** (`Bento Grid`, `Structured Sections`, or `Compact List`), **Theme**, and **Visibility** (`Private`, `Unlisted`, `Public`).
- **Sections (Optional Groups):** Inside a Space, cards can be grouped under collapsible or titled sections (e.g., *Featured*, *Open Source*, *Socials*).
- **Smart Resource Cards:** Polymorphic cards supporting 6 core types: `Link`, `Project`, `Social`, `Document (Cloud Link or Upload)`, `Note (Markdown)`, and `Embed (Video/Audio/Figma)`.

---

## 5. Functional Requirements (FR)

### 5.1 Authentication & Onboarding
- **FR-01:** OAuth sign-in via **Google** and **GitHub**, plus Passwordless Email Magic Link (Supabase Auth).
- **FR-02:** Unique `@username` claiming during onboarding with real-time availability check and reserved-slug protection (`/login`, `/api`, `/settings`, `/u`).
- **FR-03:** Starter template selector on first login (Developer Portfolio, Creator Hub, Knowledge Workspace, or Blank).

### 5.2 Workspace & Space-as-Canvas Management
- **FR-04:** Create, rename, reorder, duplicate, archive, and delete **Spaces**.
- **FR-05:** Toggle Space layout between **Bento Grid** (1×1, 2×1, 1×2, 2×2 tiles), **Structured Sections**, and **Compact List**.
- **FR-06:** Drag-and-drop reordering of cards within sections, across sections, and on the Bento grid (accessible keyboard fallback included).
- **FR-07:** Tagging, pinning favorites, and filtering by resource type (`Project`, `Link`, `Doc`, `Social`, `Note`) or tag.

### 5.3 Universal Smart Cards & Metadata Engine
- **FR-08:** Server-side URL unfurling endpoint that extracts Open Graph title, description, favicon, cover image, and domain type (with SSRF protection and caching).
- **FR-09:** Smart domain adapters for major internet platforms (GitHub repos/stars, YouTube videos, Figma files, Google Docs/Sheets/Slides, Notion, Spotify, X/LinkedIn/Instagram/Discord).
- **FR-10:** **Project Card** schema supporting multiple sub-links (Repo, Live Demo, Docs, Video), status pill (`Active`, `Shipped`, `WIP`, `Archived`), tags, and summary.
- **FR-11:** **Hybrid Document Handling:** Link external cloud docs with rich icons/previews, OR upload lightweight files (PDF, PNG, JPG, SVG, MD) capped at **5–10 MB** per file to Cloudflare R2 / Supabase Storage with signed URLs for private files.

### 5.4 Instant Quick Access (`Ctrl+K` / `Cmd+K`)
- **FR-12:** Global keyboard command palette searching across all Spaces, Card titles, URLs, Tags, and Notes with fuzzy matching (<50 ms client-side on cached index).
- **FR-13:** Keyboard-first actions inside the palette: `Enter` to open URL, `Cmd+C` to copy link, `Tab` to jump to Space, and quick-add command (`> new link`).

### 5.5 3-Tier Visibility & Public Hub Pages
- **FR-14:** Per-Space and per-Card visibility controls:
  - `Private`: Visible only to the authenticated owner.
  - `Unlisted`: Accessible via unguessable share token (`/s/<token>`) with `noindex` meta tag.
  - `Public`: Published at `/u/<username>` (primary hub) or `/u/<username>/<space-slug>`.
- **FR-15:** Theme Customizer for public pages: preset themes (Glass Bento Dark, Glass Light, Sunset Creator, Neon Mesh, Minimal Paper), accent color picker, card radius, and background gradient/pattern.
- **FR-16:** Privacy-friendly click & page-view counter (no third-party cookies, no invasive IP tracking — aggregated counts per card/space).

### 5.6 Data Ownership & Portability
- **FR-17:** One-click full workspace export as **JSON** (complete schema for backup/restore) and **Markdown** (human-readable link & project directory).
- **FR-18:** JSON import with schema validation and conflict handling.

---

## 6. Non-Functional Requirements (NFR)

| Category | Requirement | Target / Mechanism |
| :--- | :--- | :--- |
| **Performance** | Public hub page load (LCP) | **< 1.2s** via Next.js ISR / Edge Caching + optimized images |
| **Responsiveness** | `Ctrl+K` search latency | **< 50ms** via in-memory fuzzy index hydrated per session |
| **Security & Isolation** | Private data protection | Postgres **Row-Level Security (RLS)** enforced on every table; private file downloads use short-lived signed URLs |
| **SSRF Protection** | Safe URL metadata scraping | Metadata unfurler blocks private IP ranges (`127.0.0.0/8`, `10.0.0.0/8`, `169.254.0.0/16`, IPv6 loopback) and enforces timeouts + size limits |
| **Scalability (Free Tier)** | Cost efficiency | Zero-egress R2 storage, cached OG metadata, ISR for public pages so viral hubs don't exhaust DB connections |
| **Accessibility** | Keyboard & screen readers | WCAG 2.1 AA contrast, full keyboard navigation for `Ctrl+K` and drag-and-drop |
| **Maintainability** | Open-source contributor DX | Strict TypeScript, Zod validation, Prisma/Drizzle migrations, Docker Compose for 1-click self-hosting |
| **Backward Compatibility** | Schema & export versioning | Versioned JSON export (`schemaVersion: 1`) and additive SQL migrations |

---

## 7. System Architecture & Data Model

### 7.1 High-Level Architecture

```mermaid
flowchart LR
    Client["Web App (Next.js + Tailwind)\nPrivate Workspace & Public /u/ Hub"] -->|Auth & CRUD| API["Next.js Route Handlers\n& Server Actions"]
    Client -->|ISR / Edge Cache| Edge["Vercel Edge CDN"]
    API -->|SQL + RLS| DB[("Supabase Postgres\n(Users, Spaces, Cards, Clicks)")]
    API -->|OAuth / JWT| Auth["Supabase Auth\n(Google, GitHub, Email)"]
    API -->|Signed Upload/Read| R2[("Cloudflare R2\n(5–10MB File Cap)")]
    API -->|Safe Fetch + Cache| Unfurl["Metadata Unfurl Service\n(OG Tags, Favicons, Adapters)"]
```

### 7.2 Core Database Schema (ER Diagram)

```mermaid
erDiagram
    USERS ||--o{ SPACES : owns
    SPACES ||--o{ SECTIONS : contains
    SPACES ||--o{ CARDS : contains
    SECTIONS ||--o{ CARDS : groups
    CARDS ||--o{ CARD_TAGS : tagged
    TAGS ||--o{ CARD_TAGS : labels
    CARDS ||--o{ CLICK_EVENTS : tracks

    USERS {
        uuid id PK
        string username UK
        string display_name
        string avatar_url
        string bio
        jsonb default_theme
        timestamp created_at
    }
    SPACES {
        uuid id PK
        uuid user_id FK
        string slug
        string title
        string icon
        string layout_mode "bento | sections | list"
        string visibility "private | unlisted | public"
        string share_token UK
        boolean is_primary_hub
        jsonb theme_override
        int sort_order
    }
    SECTIONS {
        uuid id PK
        uuid space_id FK
        string title
        int sort_order
    }
    CARDS {
        uuid id PK
        uuid space_id FK
        uuid section_id FK
        string type "link | project | social | doc | note | embed"
        string title
        string subtitle
        string url
        string file_key
        jsonb metadata "favicon, ogImage, subLinks, status, provider"
        string bento_size "1x1 | 2x1 | 1x2 | 2x2"
        string visibility "inherit | private | public"
        boolean is_pinned
        int sort_order
    }
    TAGS {
        uuid id PK
        uuid user_id FK
        string name
        string color
    }
    CLICK_EVENTS {
        bigint id PK
        uuid card_id FK
        date bucket_date
        int count
    }
```

---

## 8. Free Hosting & Cost Economics (\$0/mo Blueprint)

| Layer | Provider | Free Tier Allowance | Why It Fits |
| :--- | :--- | :--- | :--- |
| **App Hosting** | Vercel Hobby / Cloudflare Pages | 100 GB bandwidth, Serverless + Edge | Instant GitHub CI/CD previews + fast public hubs |
| **Database + Auth** | Supabase Free | 500 MB Postgres, 50,000 MAU, RLS built-in | Handles thousands of users' structured JSON/links |
| **File Storage** | Cloudflare R2 | 10 GB storage, **\$0 egress fees** | Prevents surprise bandwidth bills on public PDFs/images |
| **Domain (Optional)** | `.vercel.app` / `.pages.dev` | \$0 forever | Upgrade to a ~\$10/yr custom domain only when ready |

---

## 9. Complete Feature Matrix & Phased Roadmap

### Phase 1 — Core 50/50 MVP (Target: Live Open-Source Demo)
- [ ] Google / GitHub OAuth + Username onboarding + Starter Templates
- [ ] Spaces-as-Canvases CRUD (`Bento Grid`, `Sections`, `List` views)
- [ ] Universal Smart Cards + Server-side OG/Favicon Unfurler + Domain Adapters
- [ ] Dedicated Project Cards (Repo + Live + Docs + Status)
- [ ] Hybrid Documents (Cloud Links + 5–10 MB R2 Uploads with signed URLs)
- [ ] Drag-and-Drop reordering & Bento tile sizing (`1x1`, `2x1`, `2x2`)
- [ ] Global `Ctrl+K` / `Cmd+K` Fuzzy Quick Launcher
- [ ] 3-Tier Visibility (`Private` / `Unlisted` / `Public`) + Public `/u/username` Hub
- [ ] Theme Customizer (Modern Bento Glass + Playful Creator presets)
- [ ] Lightweight Privacy-Friendly Click Counts + JSON/Markdown Export & Import

### Phase 2 — Power User & Ecosystem
- [ ] Browser Extension & Quick-Save Bookmarklet ("Save to Space" in 1 click)
- [ ] Browser Bookmark HTML Importer & Linktree/Beacons Importer
- [ ] Live GitHub repo stats refresh (stars, language, last commit)
- [ ] Collaborative / Team Shared Spaces (Read-only or Editor invites)
- [ ] Detailed Privacy-First Analytics Dashboard (referrers, top cards over time)

### Phase 3 — Open-Source Scale & Monetization Plugins (Optional)
- [ ] 1-Click Self-Hosting (`docker-compose.yml` + Vercel Deploy button)
- [ ] Custom Domain mapping (Cloudflare for SaaS)
- [ ] Optional Creator Plugins (Tip jar / Stripe / Buy Me a Coffee / Newsletter opt-in webhook)
- [ ] Public REST API & CLI tool (`foliodock add <url>`)

---

## 10. Visual Design System Summary

- **Private Workspace Aesthetic:** *Modern Bento & Glass* — Deep Obsidian (`#0B0F19`) & Crisp Porcelain (`#F8FAFC`), subtle `1px` translucent borders, Electric Indigo (`#6366F1`) primary actions, Emerald (`#10B981`) live/public indicators, `Inter` UI typography + `JetBrains Mono` for URLs, shortcuts, and metadata.
- **Public Hub Aesthetic:** *Playful Creator Canvas* — Expressive mesh gradients, `20px–24px` rounded Bento cards, tactile hover lift, customizable accent tokens (Coral `#F43F5E`, Amber `#F59E0B`, Violet `#8B5CF6`, Cyan `#06B6D4`), and mobile-first responsive stack.
