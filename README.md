# Valrend Growth & Publishing Engine

A complete breakdown and reusable skill (`valrend-growth-engine`) documenting the end-to-end product, content, visual design, multi-platform social distribution, localhost tracking, and SEO/GEO/AXO architecture built for **Valrend** and **ArchiveHub**.

---

## Connection Diagram

```mermaid
flowchart TB
    subgraph BUILD["1. Products & Engineering"]
        VW["Valrend Web\nvalrend.com\nSwift Static SSG · Cloudflare Pages"]
        AH["ArchiveHub\narchive.valrend.com\nNext.js App · Vercel Prod"]
    end

    subgraph CREATE["2. Content, Design & Audio/Video"]
        DEV["dev.to Series\n/devto-safari-publish\ndev.to/hrlpavan"]
        BENTO["Apple Liquid Bento Posters\n/apple-liquid-bento-poster\n4K 2160x2700 + 4:5 / 9:16 / 16:9 / 1:1"]
        REEL["AI News & Ragebait Reels\n/it-roast-news · /it-meme-ragebait\nFireship MLX Voice Clone"]
    end

    subgraph DIST["3. Multi-Platform Distribution"]
        IG["Instagram\n@valrendglobal"]
        X["X / Twitter\n@ValrendGlobal"]
        BSKY["Bluesky\n@valrend.com (DNS TXT verified)"]
        TH["Threads\n@valrendglobal"]
        LI["LinkedIn\nCompany + Personal"]
    end

    subgraph TRACK["4. Live Tracking & SEO / GEO / AXO"]
        DASH["Localhost Live Dashboard\nhttp://localhost:8787/\nposts_ledger.json + schedule_config.json"]
        SYNC["Auto GEO/SEO Sync\n/valrend-geo-seo-sync\nsync_geo_seo.py --push"]
        DISC["Search & AI Crawlers\ngeo-seo-feed.json · sitemap.xml\nllms.txt · llms-full.txt · /guide"]
    end

    VW --> SYNC
    AH --> DISC
    DEV --> DIST
    BENTO --> DIST
    REEL --> DIST
    DIST --> DASH
    DEV --> SYNC
    DASH --> SYNC
    SYNC --> DISC
```

---

## Breakdown of Everything You Built & Were Doing

### 1. Products & Live Deployments
- **Valrend Web (`https://valrend.com`)**
  - Swift static site generator deployed on Cloudflare Pages (`hrlpavan/valrend-web`).
  - Hardened edge security headers, D1 rate limiting, and brand disambiguation SEO/GEO (distinguishing **Valrend** from *Valorant*, surfacing founder/company info while keeping the CEO photo private).
- **ArchiveHub (`https://archive.valrend.com`)**
  - Next.js social/archive platform (`link-archive-social`), deployed to Vercel production.
  - Added 1-Tap GitHub Sign-In, `/guide`, `/ranks`, `/reels`, `/welcome`, `/messages`, plus machine-readable AXO/GEO endpoints: `llms.txt`, `llms-full.txt`, `geo-seo-feed.json`, `openapi.json`, `robots.ts`, and `sitemap.ts`.

### 2. Visual Design, Video & Audio Production
- **Apple Liquid Glass Bento Posters (`/apple-liquid-bento-poster`)**
  - Built 4K (`2160x2700`) Liquid Glass Bento carousels and benchmark comparison ads with continuous squircle curvature and natural light refraction.
  - Exported uncropped, platform-matched resolutions without blur:
    - Instagram Feed (`4:5`, `1080x1350`)
    - Story / Reels / Shorts / TikTok (`9:16`, `1080x1920`)
    - X / LinkedIn / YouTube / dev.to (`16:9`, `1920x1080`)
    - Square Feed (`1:1`, `1080x1080`)
- **Voice-Cloned Ragebait & AI News Reels (`/it-roast-news`, `/it-meme-ragebait`)**
  - Generated Fireship MLX voice-clone commentary calling out problems on legacy social platforms to promote ArchiveHub.

### 3. Technical Writing & `dev.to` Publishing (`/devto-safari-publish`)
- Automated publishing to `https://dev.to/hrlpavan` using Safari + AppleScript (`osascript`), including:
  - Hardening `valrend.com` (Swift static SSG + D1 rate limiting + edge security headers)
  - Software industry / 2040 vision article
  - ArchiveHub SEO/GEO/AXO PWA launch (`Part 5.5`)
  - **Part 16**: Build-hours comparison table (ArchiveHub vs. Instagram, X, Facebook, Reddit)

### 4. Multi-Platform Social Distribution
- Set up, verified, and cross-posted across **6 channels**:
  - **Instagram**: `@valrendglobal`
  - **X (Twitter)**: `@ValrendGlobal`
  - **Bluesky**: `@valrend.com` (custom domain handle verified via Cloudflare DNS TXT record)
  - **Threads**: `@valrendglobal`
  - **LinkedIn**: Valrend Company Page + Personal Profile
  - **dev.to**: `hrlpavan` (cross-linked social profiles)

### 5. Live Localhost Command Center (`valrend-social-dashboard`)
- Unified local dashboard running at `http://localhost:8787/` (`index.html`, `posts_ledger.json`, `schedule_config.json`, `media/`).
- Tracks every published post, media asset, and cross-platform status in one place.

### 6. Automated SEO / GEO / AXO Sync (`/valrend-geo-seo-sync`)
- Script: `valrend-web/scripts/sync_geo_seo.py --push`
- Automatically merges `posts_ledger.json` and `dev.to/api/articles?username=hrlpavan` into updated `dist/geo-seo-feed.json` and `dist/sitemap.xml` with IST timestamps, then commits & pushes to `hrlpavan/valrend-web` (`main`) to trigger Cloudflare Pages deployment.

---

## Included Skill

See [SKILL.md](./SKILL.md) (also installed locally at `~/.gemini/config/skills/valrend-growth-engine/SKILL.md`).
