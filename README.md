# 🌸 The Ultimate Wedding Planner

[![Next.js](https://img.shields.io/badge/Next.js-16.0.7-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2.0-61dafb?style=flat-square&logo=react)](https://react.dev/)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS-v4.0-38bdf8?style=flat-square&logo=tailwindcss)](https://tailwindcss.com/)
[![Google Gemini AI](https://img.shields.io/badge/Google_Gemini-2.0_Flash-ff8f00?style=flat-square&logo=googlegemini)](https://deepmind.google/technologies/gemini/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178c6?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![ESLint](https://img.shields.io/badge/ESLint-Clean_Build-4b32c3?style=flat-square&logo=eslint)](https://eslint.org/)

**A premium, AI-powered wedding planning experience and digital concierge designed for the modern couple.**

This application represents the future of event planning software, blending elegant design, seamless user experience, and cutting-edge technology to simplify the most important day of your life. 

Features range from budget tracking and guest list management to an interactive guest concierge and an **integrated Google Gemini AI stylist** that offers personalized bridesmaids color palettes based on color seasons and etiquette rules.

---

## 🌟 Key Features

### 👰 For the Bride & Groom (The Wedding Command Centre)
Manage every wedding detail without the stress from a centralized, highly interactive coordinator dashboard.

*   **Real-time Budget Tracker**: Dynamic progress visualization of estimated vs. actual expenses, payment history tracking, and pending balances across categories (Venue, Catering, Attire, Flowers, etc.).
*   **Smart Vendor Management**: A comprehensive database of caterers, photographers, florists, and venues, complete with star ratings, cost breakdowns, and contact cards, wrapped inside interactive overlays.
*   **AI-Powered Dress & Style Coordinator**: Powered by **Google Gemini 2.0 Flash**. Input your skin tone, hair color, and eye color to calculate your precise 12-season color palette. The AI dynamically generates 5 distinct bridesmaid dress suggestions, adhering to strict etiquette guidelines (automatically filtering out white, black, or signal-red unless requested).
*   **On-Demand AI Wedding Wisdom**: A calming feature that generates supportive, short pieces of advice or guidance when couples feel overwhelmed during planning.
*   **Interactive Guest List**: Real-time RSVP counters (Accepted, Pending, Declined), dietary requirement summaries, and table assignments.

### 🥂 For the Guests (The Digital Concierge)
A mobile-first, elegant landing page that serves as an interactive guest handbook.

*   **Live Order of the Day**: A chronological schedule showing event timings, ceremony milestones, and locations (e.g., Garden Ceremony, Ballroom Dinner).
*   **Communal Gallery**: A shared photo wall where guests can upload, preview, and interact with photos from the big day.
*   **Culinary Menu Preview**: An interactive preview of the wedding breakfast and evening buffet, complete with detailed descriptions of starters, mains, and desserts.
*   **Find Your Seat**: A searchable, clean seating arrangement layout that helps guests find their table number and tablemates quickly.

---

## 🎨 Theme Customization (Dynamic Design System)
The UI features a dynamic, stateful theme switcher that allows users to instantly align the interface's style with their wedding's aesthetic:

*   🌿 **Sage** (Default) - Romantic, nature-inspired green accents with soft warm backgrounds.
*   🌊 **Ocean** - Sleek, calm, high-contrast blue and slate tones.
*   🌹 **Rose** - Warm blush, delicate pinks, and crimson highlights.
*   💜 **Lavender** - Whimsical, light purple tones for a mystical vibe.

These themes map directly to custom CSS variables in Tailwind CSS v4, supporting seamless transitions between styles.

---

## 🛠 Technical Stack & Architecture

This application is built using modern standards compatible with **2026 React & Next.js production systems**:

*   **Framework**: [Next.js 16.0.7](https://nextjs.org/) utilizing the **App Router**, Server Components, and native Server Actions (`"use server"`).
*   **Library**: [React 19.2.0](https://react.dev/) using advanced concurrent features, context-driven state management, and modern catch binding.
*   **Styling**: [Tailwind CSS v4.0](https://tailwindcss.com/) - Leveraging Tailwind's new CSS-first configuration, custom `@theme` variables, CSS-based `@utility` layers, and optimised `@layer base` setups.
*   **AI Engine**: [Google Gemini API](https://deepmind.google/technologies/gemini/) using the `@google/generative-ai` SDK and the highly-efficient `gemini-2.0-flash` model.
*   **Accessibility & Icons**: Prebuilt and optimised SVGs using [Lucide React](https://lucide.dev/) and accessible primitives using [Radix UI](https://www.radix-ui.com/).
*   **Performance Optimisation**: Utilises Next.js `<Image />` tags with absolute/fill layouts to ensure zero layout shifts and optimised content painting (LCP).

---

## 📂 Project Structure

```text
wedding/
├── .next/                  # Built Next.js output
├── public/                 # Static assets (images, fonts, videos)
│   ├── ballroom.png
│   ├── cake.png
│   ├── flowers.png
│   └── sage green bridesmaid.jpg
├── src/
│   ├── app/                # Next.js App Router Page directories
│   │   ├── actions.ts      # Server Actions (Gemini API integrations)
│   │   ├── bride/          # Bride Dashboard layout and page
│   │   ├── guest/          # Guest Concierge view and page
│   │   ├── globals.css     # Tailwind CSS v4 stylesheets and themes
│   │   ├── layout.tsx      # Global shell layout with metadata and SEO
│   │   └── page.tsx        # Central portal page
│   ├── components/         # Reusable React components
│   │   ├── bride/          # Budget, BridesmaidCorner, GuestList, VendorList
│   │   ├── guest/          # EventSchedule, SeatingChart
│   │   ├── shared/         # Navbar, ThemeSwitcher, VideoHeader, Gallery
│   │   └── ui/             # Core accessible UI components (Button, Dialog, etc.)
│   ├── context/            # React Context for global state
│   │   └── ThemeContext.tsx# Theme Switcher state and wrapper
│   └── lib/
│       ├── mockData.ts     # Mock data for budget, vendors, guests, schedules
│       └── utils.ts        # Helper functions (cn class-merger utility)
├── eslint.config.mjs       # ESLint 9+ Flat configuration file
├── package.json            # Scripts & project dependencies
├── tsconfig.json           # TypeScript configuration
└── README.md               # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed (v18.0.0 or higher recommended).

### 1. Clone the repository
```bash
git clone https://github.com/nicola-empower/wedding.git
cd wedding
```

### 2. Install dependencies
Install standard project packages:
```bash
npm install
```

### 3. Configure the Environment
Create a `.env.local` file in the root of the project and insert your Google Gemini API key:
```env
GOOGLE_API_KEY=your_gemini_api_key_here
```
> **Note**: You can obtain a free Gemini API key from the [Google AI Studio](https://aistudio.google.com/).

### 4. Run the Development Server
Launch the development server with Turbopack:
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser to experience the application.

### 5. Production Build & Linting
Verify code health and build optimized pages:
```bash
# Check code style and typescript errors
npm run lint

# Build the production bundle
npm run build

# Start production server locally
npm start
```

---

## 🔒 Developer Standards & Health Checks

The codebase adheres to strict modern guidelines:
*   **ESLint 9+ Flat Config**: Managed via [eslint.config.mjs](eslint.config.mjs). Completely free of unused imports, unreferenced variables, or type mismatches.
*   **TypeScript Strict Mode**: Fully typed interfaces for mock data structures, component props, and API response structures.
*   **Optimised Image Delivery**: Standardised image formatting using Next.js optimized rendering mechanisms.

---
*Designed & Developed with ♥ by Nicola Berry.*