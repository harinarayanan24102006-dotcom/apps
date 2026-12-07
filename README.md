# 404VERSE – Futuristic Social Media Platform

A modern dark-navy & neon social media application featuring a **Social Feed**, **BITES** (9:16 vertical short videos), **LOOPS** (mixed-media collaborative capsules), **Stories & Highlights**, **Explore Discovery**, **Direct Messages & Notifications**, **Account Sign In / Sign Up**, and the **Crew & Connects + LoopScore** social graph.

---

## Project Structure

- **`preview.html`** – Instant-open standalone 404VERSE web & mobile app (works directly in any browser with zero setup or build tools, persisting accounts, posts, BITES, stories, highlights, loops, messages, notifications, and Crew & Connects in `localStorage`).
- **`client/`** – Modular **React 18 + TypeScript + Tailwind CSS + Vite** application.
- **`media/` & `client/public/media/`** – Bespoke neon SVG creator avatars and feed artwork.

---

## Crew & Connects System

404VERSE uses a custom social graph terminology across every view:

- **Crew** – Members who have joined a creator's Crew
- **Connects** – Creators the active user connects with
- **LoopScore** – Glowing purple-to-cyan progression score & rank bar
- **Button States**: `Join Crew` → `In Crew` (or `Requested` for private accounts)
- **Dedicated Pages**: **Crew Page** (Search Crew, Remove from Crew, Approve/Decline private requests) and **Connects Page** (Search Connects, Unconnect)

---

## Quick Start

### Option A: Open Directly in Browser
Open `preview.html` in Chrome, Edge, or Brave to reach the 404VERSE **Log In / Sign Up** screen. Create a new account via **Sign Up** or **Log In** with an existing account (`aiden.404` / `aiden@404verse.app`, password `password123`) to explore the feed, BITES, Loops, Stories, Explore, and Crew & Connects. Once signed in, click **@aiden.404** in the header (or **Account** on your profile) to **Log In**, **Sign Up**, or **Log Out**.

### Option B: Vite + React + TypeScript Dev Server
Requires **Node.js 20+ LTS**:
```bash
npm run install:all
npm run dev
```
