# Efoy Web (`web`)

Web frontend for the **Efoy (እፎይ)** platform, built with React 19, TypeScript, Vite 8, and Tailwind CSS 4.

## Tech Stack

- **UI & Routing:** React 19, React Router DOM 7, Tailwind CSS 4, Lucide React
- **State & Data:** TanStack React Query 5, Zustand 5, Axios
- **Forms & Validation:** React Hook Form, Zod, `@hookform/resolvers`

## Setup

```bash
npm ci
```

## Available Scripts

Defined in `package.json`:

- `npm run dev` — run `node init` and start the Vite development server
- `npm run build` — run `node init`, type-check with `tsc -b`, and build with Vite
- `npm run lint` — run ESLint across the repository
- `npm run preview` — preview the production build locally
- `npm run format` — format files with Prettier
- `npm run format:check` — check formatting with Prettier

## Project Structure (`src/`)

```text
src/
  main.tsx           # Application entry point
  App.tsx            # Root component
  app/               # providers/ and router/ scaffolding
  assets/            # icons/, images/, and static assets
  components/        # layout/ and ui/ shared components
  config/            # Environment and app configuration
  features/          # admin, appointments, auth, exercises, journal,
                     # notifications, patient, reports, therapist, workspaces
  hooks/             # Shared React hooks
  lib/               # api/ client and utils/
  styles/            # Global stylesheets
  test/              # Test utilities
  types/             # Shared TypeScript types
```
