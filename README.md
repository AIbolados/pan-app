# Pan-App — Real-Time Hyperlocal Bakery Availability Platform

**Live Web PWA:** https://pan-app.cl · **Mobile:** Native Android App (Capacitor 8 · Google Play Closed Testing)

> **Repository Scope (Product & Architecture Showcase):** Pan-App is a live commercial product operated by the author. This public repository documents its production architecture, engineering decisions, security model, and UI/UX. The proprietary application source code, database migrations, and mobile build pipelines are maintained in a private repository.

![Pan-App](docs/screenshots/feature-graphic.png)

---

## Live Product Preview

<p align="center">
  <img src="docs/screenshots/screenshot_02.png" width="23%" alt="Live interactive map and bakery detail sheet with freshly baked status" />
  <img src="docs/screenshots/screenshot_08.png" width="23%" alt="Real-time bread variety search overlay" />
  <img src="docs/screenshots/screenshot_09.png" width="23%" alt="1-tap bakery merchant dashboard for freshly baked stock updates" />
  <img src="docs/screenshots/screenshot_11.png" width="23%" alt="Geolocated radius push alerts per bread type" />
</p>

---

## Problem & Product Capabilities

Neighborhood bakeries bake in waves throughout the day, but customers have no real-time visibility into what just came out of the oven nearby. **Pan-App** bridges both sides in real time at **US$ 0/month base infrastructure cost** (+ domain):

- **Real-Time Geospatial Map (MapLibre GL + PostGIS):** Live availability per bread variety (`Freshly Baked`, `In Stock`, `Low`, `Out of Stock`), walking distance, filters, synchronized light/dark native chrome, and external navigation handoff (Waze / Google Maps).
- **1-Tap Merchant Panel:** Bakeries update inventory and trigger a **"Fresh out of the oven!"** broadcast in a single tap, backed by server-side ownership verification and anti-spam cooldown windows.
- **Dual Push Delivery Engine (Web Push + Android FCM):** A Deno Edge Function evaluates active proximity alerts via PostGIS (`ST_DWithin`), enforces anti-spam windows, dispatches notifications concurrently via **Web Push (VAPID)** and **Firebase Cloud Messaging HTTP v1**, and automatically prunes `UNREGISTERED` device tokens.
- **Supply & Demand Radar:** Hyperlocal analytics allowing merchant accounts to inspect real nearby search demand by bread type and receive demand-threshold alerts.
- **Native Android Experience (Capacitor 8):** Native geolocation, native Google Sign-In with SHA-256 `nonce` validation, Android App Links (`assetlinks.json`), global back-button overlay stack, splash/status-bar theming, and in-app self-service account deletion compliant with Google Play policies.

---

## Production Architecture

```mermaid
flowchart LR
  subgraph Client["Clients (React 19 + TypeScript + Tailwind v4)"]
    WEB["Web App / PWA<br/>Cloudflare Pages + MapLibre GL"]
    AND["Native Android App<br/>Capacitor 8 + FCM + Google Auth"]
  end

  subgraph Edge["Edge Geolocation"]
    CF["Cloudflare Pages Function<br/>/api/geo (IP fallback)"]
  end

  subgraph Backend["Supabase Platform"]
    AUTH["Auth<br/>Magic Link / OTP / Google Identity"]
    DB["PostgreSQL + PostGIS<br/>16 Migrations · RLS · Realtime"]
    EF1["Edge Function<br/>notify-subscribers (Dual Push)"]
    EF2["Edge Function<br/>delete-account (Self-Service)"]
  end

  subgraph Push["Notification Channels"]
    VAPID["Web Push (VAPID)"]
    FCM["Firebase Cloud Messaging v1"]
  end

  WEB --> CF
  WEB --> AUTH
  AND --> AUTH
  WEB --> DB
  AND --> DB
  DB --> EF1
  EF1 --> VAPID
  EF1 --> FCM
  WEB --> EF2
  AND --> EF2
```

---

## Key Engineering & Security Decisions

- **Strict Row Level Security (RLS):** Every table (`bakeries`, `bread_availability`, `alerts`, `device_tokens`, `profiles`, `ratings`, `bakery_follows`) enforces tenant/owner isolation directly in PostgreSQL, plus explicit ownership checks before dispatching push broadcasts.
- **Resilient Geolocation Fallback:** Uses native Capacitor GPS / browser Geolocation API with automatic edge IP geolocation fallback (`/api/geo`) and clean degradation when permissions are denied.
- **Auditable Account Deletion:** Self-service deletion verifies the caller's JWT before purging push tokens, alerts, profile records, and the `auth.users` identity strictly server-side.
- **Zero-Secret Frontend:** VAPID private keys, Firebase Service Account credentials, and transactional email keys live exclusively in server-side Edge Function secrets.
- **Automated Verification:** 40 Vitest unit tests (geohash, geo fallback chains, bread matching, domain types), TypeScript strict compilation, Playwright E2E smoke testing, and GitHub Actions CI.

---

## Technical Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript 5.7, Vite 6, Tailwind CSS v4, React Router 7, Vaul |
| Maps & Spatial | MapLibre GL 5, OpenFreeMap / OpenStreetMap, Geohash, PostGIS (`ST_DWithin`) |
| Mobile Native | Capacitor 8 (Android), FCM Push, Geolocation, App Links, Native Google Sign-In |
| Backend & DB | Supabase (PostgreSQL, PostGIS, Auth, Realtime, Deno Edge Functions) |
| Edge & Hosting | Cloudflare Pages + Pages Functions |
| Quality & CI | Vitest (40 tests), Playwright E2E smoke tests, TypeScript strict build, GitHub Actions |

---

## Author

**José Ignacio Bolados** — AI Solutions Engineer & Industrial Engineer  
[GitHub](https://github.com/AIbolados) · [LinkedIn](https://www.linkedin.com/in/ignaciobolados/) · [Live App](https://pan-app.cl)
