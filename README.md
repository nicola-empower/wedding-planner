# 🌸 The Ultimate Wedding Planner

[![Next.js](https://img.shields.io/badge/Next.js-16.0.7-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2.0-61dafb?style=flat-square&logo=react)](https://react.dev/)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS-v4.0-38bdf8?style=flat-square&logo=tailwindcss)](https://tailwindcss.com/)
[![Google Gemini AI](https://img.shields.io/badge/Google_Gemini-2.0_Flash-ff8f00?style=flat-square&logo=googlegemini)](https://deepmind.google/technologies/gemini/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178c6?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![ESLint](https://img.shields.io/badge/ESLint-Clean_Build-4b32c3?style=flat-square&logo=eslint)](https://eslint.org/)

**A premium, AI-powered wedding planning experience and digital concierge designed for the modern couple.**

This application represents the future of event planning software. Blending elegant design with cutting-edge technology to simplify the most important day of your life.


##  Key Features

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

##  Technical Stack

Built with the latest web technologies to ensure performance, scalability, and a premium user experience.

-   **Framework**: [Next.js 14](https://nextjs.org/) (App Router & Server Components)
-   **Language**: [TypeScript](https://www.typescriptlang.org/) for robust, type-safe code.
-   **Styling**: [Tailwind CSS v4](https://tailwindcss.com/) - Utilising the latest features for high-performance, utility-first styling.
-   **AI Integration**: [Google Gemini API](https://deepmind.google/technologies/gemini/) for generative design features.
-   **UI Components**: Custom-built accessible components using [Lucide React](https://lucide.dev/) icons and [Radix UI](https://www.radix-ui.com/).
-   **Animation**: Smooth, native-feeling transitions for a polished feel.

##  Getting Started

This is a developer-ready demo. To run it locally:

1.  **Clone the repository**
2.  **Install dependencies**:
    ```bash
    npm install
    ```
3.  **Set up Environment**:
    Create a `.env.local` file and add your Google Gemini API key:
    ```bash
    GOOGLE_API_KEY=your_api_key_here
    ```
4.  **Run the development server**:
    ```bash
    npm run dev
    ```
5.  Open [http://localhost:3000](http://localhost:3000) to see the magic.

---

*Designed and Developed by Nicola Berry.*