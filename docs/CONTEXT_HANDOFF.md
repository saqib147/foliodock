# FolioDock — Complete Planning & Context Handoff

> **Purpose:** This document captures all product decisions, design choices, interview answers (`/grill-me`), constraints, and resource links established during the initial planning session so any agent or contributor in the **FolioDock** Remote Project can pick up seamlessly at **Phase 1 (MVP Build)**.

---

## 1. Origin & Core Vision

- **Initial Inspiration:** Building a **100% free, open-source** alternative to **Beacons.ai** — then evolving the core model beyond a plain link-in-bio page into a **50/50 dual-purpose platform**:
  - **50% Private Resource Command Center:** Organizes all of a user's projects, links, socials, documents, and notes in an orderly manner with sub-second `Ctrl+K` / `Cmd+K` quick access.
  - **50% Public Creator / Portfolio Hub:** Flips any Space or Card to a polished, Beacons-style public hub (`/u/username`) or unlisted shareable link (`/s/token`) in one click.
- **Selected Brand Name:** **FolioDock**
  - Chosen after checking conflicts on *Folio* (heavily crowded), *Folium* (major Python library + iOS emulator), and *FolioDeck* (active `foliodeck.app` & `foliodeck.pro`).
  - *FolioDock* has no active mainstream software or GitHub conflict and captures both halves of the product (*Folio* = public showcase + *Dock* = private quick-access hub).
- **License:** **MIT Open Source** (permissive, self-hostable, zero branding lock-in).

---

## 2. Locked-In Decisions (From `/grill-me` Design Interview)

| Decision Area | Final Locked-In Choice | Rationale / Notes |
| :--- | :--- | :--- |
| **Product Balance** | **50/50** (Personal Organizer + Public Hub) | Equal polish on private daily utility and public sharing. |
| **Target Audience** | **Developer & Indie-Maker first defaults**, backed by a **universal resource engine** | Must not feel restricted to devs — must support rich previews, icons, formatting, and layouts for *everything on the internet* (students, creators, freelancers, researchers, general users). |
| **Core USP** | **All 4 Pillars combined:**<br>1. Organize once, share anywhere<br>2. Universal smart cards (paste any URL → rich card)<br>3. Project-centric grouping (Repo + Live + Docs + Status)<br>4. 100% Free, Open-Source & Self-Hostable | Differentiates clearly from Beacons.ai (public-only, paywalled), Bento.me (closed, public-only), Raindrop (no creator hub), and Notion (heavy). |
| **Information Architecture** | **Space-as-Canvas** (unifies 3-level hierarchy + Bento page canvas) | Every **Space** acts as a flexible page (`Bento Grid`, `Structured Sections`, or `Compact List`) with optional Sections and its own visibility (`Private` / `Unlisted` / `Public`), while all cards remain indexed in one global `Ctrl+K` library. |
| **Document & File Handling** | **Hybrid** | Smart cloud links (Google Drive, Notion, GitHub, Figma, Dropbox) for zero-byte heavy docs + lightweight direct uploads (PDF, PNG, JPG, SVG, MD) capped at **5–10 MB** on Cloudflare R2 / Supabase Storage with signed private URLs. |
| **v1 MVP Scope** | **Core 50/50 Hub (v1)** | Auth (Google/GitHub/Magic Link), `@username` onboarding, Spaces-as-Canvases, Universal Smart Cards + SSRF-safe Unfurler, Project Cards, Hybrid Docs, Drag-and-Drop Bento/List, `Ctrl+K` Launcher (<50 ms), 3-Tier Visibility, Public `/u/username` Themes, Privacy-friendly Click Counts, JSON/Markdown Export & Import. |
| **Visual Aesthetic** | **Modern Bento & Glass** + **Playful Creator Canvas** | Crisp Linear/Raycast/Bento dark & light workspace for organizing; vibrant gradients, rounded Bento cards, and expressive theme presets for public creator pages. Palette anchored in Indigo (`#6366F1` / `#3F37C9`), Emerald (`#10B981`), and Coral (`#F43F5E`). |
| **Tech Stack** | **Next.js (App Router) · TypeScript · Tailwind CSS · Supabase (Postgres + Auth + RLS) · Cloudflare R2 · Vercel** | Fastest path to a **\$0/month** live production demo and easy Docker self-hosting. |

---

## 3. Non-Negotiable Engineering & Privacy Rules

1. **\$0/Month Live Hosting:** Optimize for Vercel Hobby / Cloudflare Pages + Supabase Free (500 MB Postgres, 50k MAU) + Cloudflare R2 (10 GB, \$0 egress). Cache public `/u/username` pages via Next.js Edge ISR so viral hubs don't exhaust DB limits.
2. **Strict Data Isolation (RLS):** Enable PostgreSQL Row-Level Security on 100% of tables. Private Cards inside a Public Space must never leak. Private R2 files must only be served via short-lived signed URLs.
3. **SSRF Protection:** The server-side URL metadata unfurler (`/api/unfurl`) MUST block private/loopback/metadata IP ranges (`127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16`, IPv6 loopback) and enforce a 4s timeout + body size limit.
4. **Data Portability & Backward Compatibility:** Versioned JSON exports (`schemaVersion: 1`), additive SQL migrations only, and zero breaking changes to existing user data or public URLs.

---

## 4. Connected Project Resources

| Resource | Location / Link |
| :--- | :--- |
| **GitHub Repository** | [https://github.com/saqib147/foliodock](https://github.com/saqib147/foliodock) |
| **Google Drive Folder (`FolioDock`)** | [https://drive.google.com/drive/folders/1IAgfNciFbm5lPGgTRseNGZ09H_EwirAs](https://drive.google.com/drive/folders/1IAgfNciFbm5lPGgTRseNGZ09H_EwirAs) |
| **Styled Google Doc — SRS (IEEE 830)** | [https://docs.google.com/document/d/1Ir_4Kc8mQ7ztO8h51cLAiRX353ErZsSOTlYQIy06R-k/edit](https://docs.google.com/document/d/1Ir_4Kc8mQ7ztO8h51cLAiRX353ErZsSOTlYQIy06R-k/edit) |
| **Styled Google Doc — Executive Project Brief** | [https://docs.google.com/document/d/19olL98eYyAx8SroH60qpyWlB0_WMJaCTZJHhuIcXUAg/edit](https://docs.google.com/document/d/19olL98eYyAx8SroH60qpyWlB0_WMJaCTZJHhuIcXUAg/edit) |
| **PRD & Technical Architecture (Markdown)** | `docs/PRD.md` (in repo & Drive) |
| **Interactive Visual Blueprint (HTML)** | `docs/blueprint.html` (in repo & Drive) |
| **Styled SRS & Brief (HTML backups)** | `docs/srs.html`, `docs/project-brief.html` (in repo & Drive) |

---

## 5. Immediate Next Step (Phase 1 Kickoff)

When starting work in the **FolioDock** Remote Project, begin **Phase 1 — Core 50/50 MVP**:
1. Scaffold Next.js (App Router + TypeScript + Tailwind CSS) in the repository root.
2. Create the additive Supabase PostgreSQL schema + RLS policies matching `docs/PRD.md` Section 7.2 & `SRS-FOLIODOCK-1.0` Section 6.
3. Implement Auth (Google/GitHub/Email Magic Link) + `@username` onboarding + Starter Templates.
4. Build the Space-as-Canvas workspace (Bento Grid / Sections / Compact List), Universal Smart Cards + SSRF-safe `/api/unfurl`, Project Cards, Hybrid R2 uploads, and global `Ctrl+K` launcher.
5. Build Edge-cached Public `/u/[username]` & Unlisted `/s/[share_token]` hubs with theme presets, click counts, and JSON/Markdown export-import.
