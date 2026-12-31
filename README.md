# FinanceAI Platform

FinanceAI Platform is a mobile personal-finance and AI-assisted money management application built with React Native and Expo. It combines Clerk-authenticated sessions, Supabase cloud persistence, and Gemini-powered financial guidance to help users track balances, sync profiles, monitor budgets, and review AI advisor history.

## Key Capabilities

- **AI Financial Assistant:** Integrates Gemini-powered workflows for budgeting prompts, spending summaries, and contextual guidance.
- **Authenticated User Sync:** Uses Clerk for session management and synchronizes signed-in user profiles with Supabase via `hooks/useUserSync.ts`.
- **Cloud Data & State Management:** Pairs Supabase queries with client stores (`store/`) and custom hooks (`hooks/`) for responsive mobile state.
- **Native Styling & Routing:** Built with Expo Router (`app/`) and NativeWind / Tailwind CSS (`global.css`, `tailwind.config.js`).

## Project Structure

```text
├── app/                  # Expo Router screens, layouts, and navigation routes
├── assets/               # App icons, splash assets, and static media
├── components/           # Reusable UI and finance-specific components
├── hooks/                # Custom hooks (including Clerk-to-Supabase user sync)
├── lib/                  # Service clients (Supabase, API helpers, utilities)
├── store/                # Client-side application state
├── types/                # Shared TypeScript definitions
├── app.json              # Expo configuration
├── tailwind.config.js    # NativeWind / Tailwind theme settings
└── tsconfig.json         # TypeScript compiler configuration
