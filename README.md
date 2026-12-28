# CarbonWise

A full-stack **Next.js 16** and **TypeScript** platform for calculating personal carbon footprints, tracking reduction pledges, and visualizing emissions insights with interactive dashboards and automated unit + E2E test suites.

## Screenshots

### Landing Page
![CarbonWise Landing Page](docs/landing.png)

### Carbon Calculator Results
![CarbonWise Calculator Results](docs/calculator-results.png)

## Features

- **Carbon Footprint Calculator (`/calculate`):** Form-validated emission calculations powered by React Hook Form and Zod, with PDF export (`html2pdf.js`).
- **Interactive Dashboard (`/dashboard`):** Emissions analytics and breakdowns rendered with Recharts and state managed via Zustand.
- **Community, Pledges & Leaderboard (`/community`, `/pledges`, `/leaderboard`, `/stories`, `/offset`, `/learn`):** Multi-page engagement workflows with responsive dark/light theme support (`next-themes`) and Tailwind CSS / shadcn-style UI primitives.
- **Authentication (`/sign-in`, `/sign-up`, `auth.ts`):** Integrated authentication setup supporting NextAuth v5 and Clerk.
- **Testing:** Unit & component test suites in `__tests__/` (`Jest` + React Testing Library) and end-to-end browser coverage in `tests/e2e/` (`Playwright`).

## Tech Stack

- **Framework:** Next.js 16, React 19, TypeScript
- **Styling & Motion:** Tailwind CSS v4, Framer Motion, Lucide React
- **State, Forms & Charts:** Zustand, React Hook Form, Zod, Recharts
- **Testing:** Jest, React Testing Library, Playwright

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Scripts & Testing

```bash
npm run lint          # Run ESLint
npm test              # Run Jest unit & component tests
npx playwright test   # Run Playwright E2E tests
npm run build         # Create production build
```
