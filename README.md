# Shop Inventory — Desktop Releases

Desktop application releases for **Shop Inventory**, a full-featured POS and shop management system built for Thai retail businesses.

Website: [shop-inventory.napatdev.com](https://shop-inventory.napatdev.com)

---

## About

Shop Inventory is a complete point-of-sale and inventory management system that covers everything a retail shop needs — from stock tracking and sales recording to shipment management and profit analysis.

This repository hosts the official desktop application installers.

## Download

Head over to the [Releases](https://github.com/xArmeriumx/shop-inventory-releases/releases) page to download the latest version.

### System Requirements

| Requirement | Details |
|------------|---------|
| OS | Windows 10 / 11 |
| Architecture | 64-bit (x64) |
| Internet | Required (connects to cloud server) |

## Features

### Core System
- Product and inventory management with real-time stock tracking
- POS interface with support for 6 sales channels (Walk-in, Shopee, Lazada, LINE, Facebook, Others)
- Purchase order management with supplier tracking
- Shipment tracking with 5-stage state machine
- Financial dashboard with profit/loss analysis
- Role-based access control (RBAC) with 35+ granular permissions
- AI-powered receipt scanning via OCR
- Thermal receipt printing (80mm)

### Desktop-Exclusive Features
- **System Tray** — Minimize to system tray instead of closing, ideal for all-day POS use
- **Fullscreen Mode (F11)** — Dedicated fullscreen POS mode for counter displays
- **Offline Detection** — Automatic notification and reconnection when internet drops
- **Splash Screen** — Professional loading screen on startup

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Next.js Server Actions, Prisma ORM |
| Database | PostgreSQL (Supabase) |
| Auth | NextAuth.js |
| AI | Groq (LLM), OCR |
| Desktop | Electron, electron-builder |

## Developer

**Napatdev** — [napatdev.com](https://napatdev.com)

## License

This software is proprietary. All rights reserved.
