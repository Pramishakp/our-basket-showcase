<div align="center">

# 🛒 Our Basket

### **A Mobile-First Shared Household Grocery Intelligence & Expense Collaboration App**

[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-7.0-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS-v4-38BDF8?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Firebase](https://img.shields.io/badge/Firebase-Firestore_%26_Auth-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Google Gemini API](https://img.shields.io/badge/Google_Gemini-4_Hydrogen-8E75B2?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev/)
[![PWA Ready](https://img.shields.io/badge/PWA-Offline_First-5A0FC8?style=flat-square&logo=pwa&logoColor=white)](https://web.dev/progressive-web-apps/)

*Say goodbye to forgotten items, disjointed chat lists, and supermarket price surprises. Our Basket keeps couples and roommates perfectly synchronized on grocery runs with offline resilience, smart pantry tracking, AI receipt digitizing, and unit-price comparison.*

</div>

---

## 📌 Executive Summary

| Project Feature | Technical Implementation |
|---|---|
| **App Name** | **Our Basket** |
| **Domain** | Consumer FinTech / Household Collaboration / PWA |
| **Primary Users** | Couples, roommates, and families managing joint grocery lists and household budgets |
| **Core Value** | Real-time cross-device sync, offline-first supermarket support, AI receipt OCR, and pack price comparison |
| **Tech Stack** | React 19, TypeScript, Tailwind CSS v4, Vite 8, Node.js / Express, Firebase Firestore & Auth, Google Gemini API (`gemini-4-hydrogen`) |

---

## 💡 The Problem & UX Insights

In multi-person households, grocery shopping is notoriously fragmented:
1. **Scattered Communication:** Lists split across WhatsApp chats, paper notes, or memory result in forgotten items and duplicate purchases.
2. **In-Store Blind Spots:** When one partner is at the supermarket, the other has no real-time visibility on whether items have been picked up or if a shopping trip is currently active.
3. **Price Opacity Across Retailers:** Identical items vary widely across Reliance Fresh, DMart, BigBasket, and local Kiranas, making unit-price comparison tedious while standing in an aisle.
4. **Tedious Expense Logging:** Entering paper bills manually after returning home is burdensome, leading to neglected household budgets.
5. **Supermarket Network Blackouts:** Basements and large warehouse stores frequently suffer from poor cellular coverage, causing online-only apps to freeze or lose state.

---

## ✨ Core Features & Capabilities

### 1. Unified "To Buy" & "Bought" Shopping Stream
- **Urgency & Aisle Grouping:** Items organized intelligently by Needed Date (*Today*, *Tomorrow*, *Upcoming*, *Anytime*) or Supermarket Aisle (*Produce*, *Dairy*, *Spices*, *Pantry*, *Household*).
- **Natural Voice & Text Parsing:** Speak or type phrases like *"2 kg atta, 1 L milk, and 6 eggs"* to instantly batch-add multiple items.
- **Plain-Text Share Sheet:** Formats the active shopping list into clean plain text with one tap for instant copying to WhatsApp or SMS.
- **Screen Wake Lock API:** Prevents screen dimming while pushing a cart in dimly lit supermarket aisles.

### 2. Smart Pantry Inventory
- Converts past purchases into an automated pantry monitor.
- Automatically computes stock depletion levels (*Fresh*, *Moderate*, *Low*, *Depleted*).
- 1-tap **+ Restock** pushes low items directly back into the active shopping basket.

### 3. Pack Size & Unit Price Comparator (`ComparePacksView`)
- Solves supermarket bulk confusion where larger packages are occasionally more expensive per unit.
- Inputs Pack A vs. Pack B quantities and prices to compute exact normalized unit rates (per kg, per L, per piece).
- Badges the optimal value and lets you save the winning pack directly to the basket.

### 4. AI Receipt Digitizer (`ScanReceiptSheet` & `ReceiptReviewView`)
- Upload or photograph supermarket bills from any retailer.
- Powered by **Google Gemini 4 Interactions API** (`gemini-4-hydrogen`), extracting store names, dates, itemized quantities, unit prices, and discounts into structured JSON.

### 5. Live Supermarket Trip Broadcast
- Activates a live status banner (*"Meera is at Reliance Fresh until 7:30 PM"*), prompting household partners to add last-minute items before checkout.

### 6. Monthly Expense Intelligence (`ReportsView`)
- Live spend tracking against monthly household budgets with visual progress gauges and customizable alerts.
- Category breakdowns and per-member spend splits (e.g., Aarav vs. Meera).
- One-click native Excel (`.xlsx`) export generated client-side for complete data privacy.

---

## 🛠️ System Architecture

┌────────────────────────────────────────────────────────────────────────┐
│ CLIENT LAYER (Mobile PWA) │
│ React 19 • TypeScript • Tailwind CSS v4 • Motion • Vite 8 │
├────────────────────────────────────────────────────────────────────────┤
│ • Local Cache & Optimistic UI (persistentLocalCache + tabManager) │
│ • Web Speech API (Voice NLP Multi-Item Batch Parser) │
│ • Screen Wake Lock API (In-Store Screen Preservation) │
│ • Service Worker & Offline Manifest (vite-plugin-pwa) │
└───────────────────▲────────────────________________▲───────────────────┘
│ │
Realtime Snapshots REST API (JSON Proxy)
& Auth Credentials │
│ ▼
┌───────────────────▼─────────────┐ ┌──────────────────────────────────┐
│ FIREBASE BACKEND │ │ EXPRESS NODE SERVER │
│ Firestore NoSQL Database │ │ server.ts Entry Point (Port 3000│
│ Firebase Authentication │ │ API Proxies & Rate Limits │
│ Role-Based Security Rules │ └──────────────────▲───────────────┘
└─────────────────────────────────┘ │
Interactions API Call
│
┌──────────────────▼───────────────┐
│ GOOGLE GEMINI API │
│ gemini-4-hydrogen (Interactions│
│ Structured OCR JSON extraction │
└──────────────────────────────────┘
