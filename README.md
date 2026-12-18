# bclrding.com — Personal Website & Content Hub

> The personal website and content hub of **不才路人丁 / [@bclrding](https://x.com/bclrding)**, built and iterated with **Grok**.

## Overview

[**bclrding.com**](https://bclrding.com) is my personal website and content hub, designed, built, and continuously iterated with **Grok** across 65+ production iterations in just a few weeks. Its first flagship section is the **GTA VI section**: a mobile-first interactive map, illustrated visual guides, and searchable databases of 457 vehicles and 195 weapons. The interface is currently in Chinese, with a consistent deep-purple and neon-pink visual identity across the whole site.

## Screenshots

<table>
  <tr>
    <td align="center" width="25%"><img src="screenshots/01-home.jpg" alt="Personal home page of bclrding.com" /></td>
    <td align="center" width="25%"><img src="screenshots/02-interactive-map.jpg" alt="Interactive map with 125 cocaine flamingo locations" /></td>
    <td align="center" width="25%"><img src="screenshots/03-vehicle-card.jpg" alt="Vehicle encyclopedia detail card, 1 of 457" /></td>
    <td align="center" width="25%"><img src="screenshots/04-vehicle-map-pin.jpg" alt="Vehicle location pin and popup on the interactive map" /></td>
  </tr>
  <tr>
    <td align="center"><b>Personal Home</b></td>
    <td align="center"><b>Interactive Map</b></td>
    <td align="center"><b>Vehicle Encyclopedia</b></td>
    <td align="center"><b>Vehicle on the Map</b></td>
  </tr>
</table>

## GTA VI Section — Key Features

- **Interactive Map (Beta V3.1)** — custom high-resolution map tiles, vehicle spawn heatmaps, category filters, and synced multi-location collectible tracking, where linked magazine, book, and comic locations are marked with `×2` / `×3` pins.
- **Vehicle Encyclopedia** — 457 vehicles with detailed stat cards (price, sell value, speed, acceleration, handling, and more), search, filters by type, brand, and decade, and one-tap deep-links to each vehicle's location on the map.
- **Weapon Database** — 195 weapons with stat cards, search, filters by type and brand, sorting, and map deep-links to purchase or pickup locations.
- **100% Completion Visual Guides** — illustrated, swipeable guide sets covering collectibles, missions, vehicles, weapons, and secrets.
- **Next up:** a 255-species wildlife database.

## Built with Grok Workflow

The entire site was driven by Grok as a hands-on collaborator across 65+ rapid production iterations:

- **Visual design system** — a unified deep-purple and neon-pink theme, shared card layouts, icons, and button sizing across all modules.
- **Structured JSON data pipelines** — vehicle, weapon, and map point data organized into structured JSON, powering search, filters, sorting, and map deep-links.
- **Responsive CSS cards** — collectible-style cards and detail views built primarily with CSS and web text rather than images, keeping pages light and crisp.
- **iOS Safari mobile polish** — careful fixes for mobile Safari quirks such as status bar and toolbar color continuity, background rendering, and back/forward navigation between the encyclopedias and the map.
- **Dual-node deployment** — global delivery on Cloudflare Pages plus a Hong Kong Nginx mirror for fast access from more regions.

## Architecture

- **Frontend:** Vanilla HTML / CSS / JavaScript, no framework
- **Data:** Structured JSON
- **Caching:** Service Worker for offline-friendly caching (installable PWA)
- **Hosting:** Cloudflare Pages (global) + Hong Kong Nginx mirror at [hk.bclrding.com](https://hk.bclrding.com)

---

Live site: [https://bclrding.com](https://bclrding.com) · Repository: [github.com/bclrding/bclrding.com](https://github.com/bclrding/bclrding.com) · X: [@bclrding](https://x.com/bclrding) · Contact: [hi@bclrding.com](mailto:hi@bclrding.com)
