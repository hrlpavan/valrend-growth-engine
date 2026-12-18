---
name: valrend-growth-engine
description: End-to-end Valrend & ArchiveHub content, visual design, multi-platform social publishing, localhost dashboard tracking, and SEO/GEO/AXO sync workflow. Use whenever resuming or running Valrend/ArchiveHub growth, publishing, or architecture tasks.
---

# Valrend Growth & Publishing Engine

Unified playbook connecting **Valrend** (`https://valrend.com`), **ArchiveHub** (`https://archive.valrend.com`), **dev.to** (`https://dev.to/hrlpavan`), multi-platform social distribution, the localhost live dashboard, and automated SEO/GEO/AXO feeds.

## Connection Diagram

```mermaid
flowchart LR
    subgraph BUILD["1. Products & Engineering"]
        VW["Valrend Web\n(valrend.com · Swift SSG\nCloudflare Pages)"]
        AH["ArchiveHub\n(archive.valrend.com · Next.js\nVercel Prod)"]
    end

    subgraph CREATE["2. Content & Media Creation"]
        DEV["dev.to Articles\n(/devto-safari-publish\ndev.to/hrlpavan)"]
        BENTO["Apple Liquid Bento\n(/apple-liquid-bento-poster\n4K + 4:5 / 9:16 / 16:9 / 1:1)"]
        REEL["Voice & Video Reels\n(/it-roast-news & /it-meme-ragebait\nFireship MLX Voice Clone)"]
    end

    subgraph DIST["3. Multi-Platform Distribution"]
        IG["Instagram\n@valrendglobal"]
        X["X / Twitter\n@ValrendGlobal"]
        BSKY["Bluesky\n@valrend.com"]
        TH["Threads\n@valrendglobal"]
        LI["LinkedIn\nCompany + Personal"]
    end

    subgraph TRACK["4. Tracking & Discovery"]
        DASH["Localhost Dashboard\n(http://localhost:8787/\nposts_ledger.json)"]
        GEO["GEO / SEO / AXO Sync\n(/valrend-geo-seo-sync\nsync_geo_seo.py --push)"]
        AXO["AI & Search Discovery\n(geo-seo-feed.json, sitemap.xml,\nllms.txt, llms-full.txt, /guide)"]
    end

    VW --> GEO
    AH --> AXO
    DEV --> DIST
    BENTO --> DIST
    REEL --> DIST
    DIST --> DASH
    DEV --> GEO
    DASH --> GEO
    GEO --> AXO
```

## Standard Operating Pipeline

1. **Build & Deploy Product Updates**
   - **ArchiveHub** (`/Users/pavankumars/.gemini/antigravity/scratch/link-archive-social`):
     `vercel deploy --prod --yes` → live at `https://archive.valrend.com` (includes `/guide`, `llms.txt`, `llms-full.txt`, `sitemap.xml`, `geo-seo-feed.json`).
   - **Valrend Web** (`/Users/pavankumars/.gemini/antigravity/scratch/valrend-web`):
     Cloudflare Pages backed by `hrlpavan/valrend-web` (`main`).

2. **Create Media & Long-Form Content**
   - **Articles**: Publish technical/series articles to `dev.to/hrlpavan` using `/devto-safari-publish` (Safari + `osascript`).
   - **Posters & Ads**: Generate 4K (`2160x2700`) Apple Liquid Glass Bento assets via `/apple-liquid-bento-poster` and export platform-exact ratios without cropping (`1080x1350` IG Feed, `1080x1920` Reels/Stories, `1920x1080` X/LinkedIn/dev.to, `1080x1080` Square).
   - **Short Video**: Produce AI IT news roasts & Fireship MLX voice-clone ragebait reels via `/it-roast-news` and `/it-meme-ragebait`.

3. **Distribute Across All Platforms**
   - Post platform-matched copy and aspect-ratio assets to:
     - Instagram (`@valrendglobal`)
     - X (`@ValrendGlobal`)
     - Bluesky (`@valrend.com`)
     - Threads (`@valrendglobal`)
     - LinkedIn (Company Page + Personal Profile)

4. **Log & Sync Everything**
   - Record published URLs, platform status, and media in `/Users/pavankumars/.gemini/antigravity/scratch/valrend-social-dashboard/posts_ledger.json` and view live at `http://localhost:8787/`.
   - Run `/valrend-geo-seo-sync`:
     ```bash
     python3 /Users/pavankumars/.gemini/antigravity/scratch/valrend-web/scripts/sync_geo_seo.py --push
     ```
     This pulls `posts_ledger.json` + `dev.to/api/articles?username=hrlpavan`, regenerates `dist/geo-seo-feed.json` and `dist/sitemap.xml`, and pushes to `hrlpavan/valrend-web` (`main`).
