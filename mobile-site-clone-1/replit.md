# Caderno de Imã de Dinheiro - Money Magnet Landing Page

## Overview
A landing page for "Caderno de Imã de Dinheiro com Ho'oponopono" - a money manifestation workbook product. The site is built with React, TypeScript, and Vite, styled with Tailwind CSS and shadcn/ui components.

## Tech Stack
- **Frontend**: React 18 with TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS with shadcn/ui components
- **Routing**: React Router DOM
- **State/Data**: TanStack React Query

## Project Structure
```
├── src/
│   ├── assets/         # Product images and assets
│   ├── components/
│   │   └── ui/         # shadcn/ui components
│   ├── hooks/          # Custom React hooks
│   ├── lib/            # Utility functions
│   ├── pages/          # Page components
│   ├── App.tsx         # Main app component
│   ├── main.tsx        # Entry point
│   └── index.css       # Global styles with theme variables
├── public/             # Static assets
└── index.html          # HTML entry
```

## Development
- Run with `npm run dev` on port 5000
- Build with `npm run build`

## Theme
Uses a purple/gold color scheme with CSS custom properties:
- Primary: Deep purple (#276 40% 25%)
- Accent: Gold (#43 85% 50%)
- CTA: Green (#141 73% 42%)

## Recent Changes
- January 6, 2026: Migrated from Lovable to Replit environment
  - Updated Vite config to use port 5000 with allowedHosts
  - Fixed CSS @import order in index.css
  - Configured deployment for static hosting
