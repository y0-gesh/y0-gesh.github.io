---
title: "Wimble - Smart Bookmark Manager"
description: "A privacy-first Manifest V3 Chrome extension that scans bookmarked websites, auto-categorizes them into structured folders, provides instant metadata-rich search, and guarantees safe organization with automatic backups and one-click revert."
date: "2026-11-20"
tags: ["Chrome Extension", "Manifest V3", "React", "TypeScript", "Tailwind CSS", "Vite", "Vitest"]
coverImage: "/images/wimble.png"
featured: true
githubUrl: "https://github.com/y0-gesh/Wimble-Smart-Bookmark-Manager"
liveUrl: https://chromewebstore.google.com/detail/hfgolfdbiffdmnohlfcdfdfpdejfkmpm?utm_source=item-share-cb
---

## Overview & Objective

**Wimble** (Smart Bookmark Manager) is a privacy-first **Manifest V3 Chrome Extension** engineered to turn cluttered, unmaintained browser bookmark trees into clean, searchable, and structured collections. Most browser bookmark managers rely solely on static URLs and folder titles; Wimble inspects the actual web pages behind your saved links locally in the browser to understand what each bookmark is about before organizing it.

Built around a local-only execution model, the extension handles concurrent website metadata scanning, hybrid domain-and-keyword categorization, duplicate and broken-link detection, automated pre-change tree snapshots with one-click revert, and portable Netscape HTML / JSON import and export.

---

## 🎯 The Problem

- **Bookmark Rot & Clutter**: Over months of browsing, users accumulate hundreds or thousands of bookmarks with vague titles, nested ad-hoc folders, duplicate URLs, and dead links.
- **Fear of Destructive Auto-Organization**: Automated sorting tools that move bookmarks in bulk can scramble carefully curated folders if there is no reliable way to preview or undo changes.
- **Shallow Built-in Search**: Native browser search only matches bookmark titles and URLs, failing when a user remembers a page's topic or description rather than its exact domain or title.
- **Privacy Concerns with Cloud Managers**: Many third-party bookmark tools require user accounts or upload personal browsing history and saved URLs to external servers for tagging.

---

## 🛠️ Key Contributions & Architecture

- **Concurrent Website Metadata Scanner**: Fetches bookmarked `http`/`https` URLs concurrently (6 parallel workers, 6s `AbortController` timeouts, bounded 200 KB HTML reads) using extension `host_permissions` to bypass CORS, extracting `<title>`, Open Graph/Twitter meta tags, descriptions, keywords, and `h1`/`h2` headings into a 7-day `chrome.storage.local` cache.
- **Hybrid Categorization Engine**: Classifies bookmarks across 12 categories (`Development & Engineering`, `AI & Data Science`, `Design & Creative`, `Productivity & Tools`, `Learning & Reference`, `News, Blogs & Reading`, `Shopping & Deals`, `Finance & Business`, `Media & Entertainment`, `Social & Communities`, `Broken / Unreachable`, and `Uncategorized`) via high-confidence domain rules followed by weighted keyword scoring over titles, URLs, and scanned metadata.
- **Atomic Backup & One-Click Revert System**: Automatically serializes the full Chrome bookmark tree into `chrome.storage.local` (retaining up to 20 snapshots) before any organize or import operation, exposing a one-click **Revert** banner in both the Popup and Full-Page Manager alongside manual snapshot management.
- **Interactive Preview & Safe Organizer**: Lets users inspect proposed categories, apply manual per-bookmark overrides, configure a target root and optional container folder, and automatically prune emptied folders after moving bookmarks.
- **Dual-Surface React UI**:
  - **Compact Extension Popup**: Instant search across titles, URLs, domains, folder paths, and scanned page descriptions, plus quick access to the recent-organize revert action.
  - **Full-Page Manager Dashboard**: Four-tab workspace covering **Browse & Search** (with category, duplicate URL, and broken-link filters), **Scan & Organize**, **Backups**, and **Import / Export**.
- **Cross-Browser Import & Export**: Parses and generates standard **Netscape Bookmark HTML (`.html`)** (compatible with Chrome, Firefox, Safari, and Edge) and **JSON (`.json`)** files with pre-import previews and automatic safety backups.

---

## 📐 Architecture Diagram

```
+-------------------------------------------------------------------------+
|                     Wimble Chrome Extension (MV3)                       |
|      (React 19 | TypeScript | Tailwind CSS v4 | Lucide | Vite)          |
+------------------------------------+------------------------------------+
                                     |
           ┌─────────────────────────┼─────────────────────────┐
           ▼                         ▼                         ▼
+---------------------+   +---------------------+   +---------------------+
|   Extension Popup   |   |  Full-Page Manager  |   |   MV3 Service       |
|   Quick Search      |   |  Browse / Organize  |   |   Worker            |
|   Revert Banner     |   |  Backups / Import   |   |   Lifecycle Hook    |
+----------+----------+   +----------+----------+   +---------------------+
           │                         │
           └────────────┬────────────┘
                        ▼
+-------------------------------------------------------------------------+
|                          Core Domain Modules                            |
|  - scanner.ts       (Concurrent HTML fetcher + 7-day metadata cache)    |
|  - categorizer.ts   (Domain rules + weighted keyword scoring)           |
|  - organizer.ts     (Backup -> categorize -> move -> prune empty dirs)  |
|  - backup.ts        (Full tree serialization & exact index restore)     |
|  - importExport.ts  (Netscape HTML & JSON parser / serializer)          |
+------------------------------------+------------------------------------+
                                     |
                                     ▼
+-------------------------------------------------------------------------+
|                   Chrome Extension APIs (Local Only)                    |
|     chrome.bookmarks (Tree Read/Write) | chrome.storage.local (Cache)   |
+-------------------------------------------------------------------------+
```

---

## 📈 Outcome & Key Deliverables

- **Open Source Codebase**: Publicly available on GitHub at [github.com/y0-gesh/Wimble-Smart-Bookmark-Manager](https://github.com/y0-gesh/Wimble-Smart-Bookmark-Manager).
- **100% Local & Privacy-Preserving**: Zero external servers, accounts, or analytics—all scanning, classification, and backup storage execute strictly within the user's browser.
- **Privacy Policy**: [View the Wimble privacy policy](https://yogeshtandan.in/Wimble-Smart-Bookmark-Manager/).
- **Verified Core Reliability**: Tested with Vitest and `jsdom` across categorization rules, exact bookmark tree backup/revert restoration, and Netscape HTML / JSON import-export roundtrips (8/8 unit tests passing across 3 test suites).
- **Production Extension Bundle**: Compiled via TypeScript and Vite into a lightweight Manifest V3 package (`dist/`) with dedicated popup, full-page manager, and service worker entry points.
