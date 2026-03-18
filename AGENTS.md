# Agent Instructions

## Project Overview

This is a web application built with:

- **React** (TypeScript) via **Vite**
- **Tailwind CSS** for styling

## Development

```bash
npm run dev    # Start dev server
npm run build  # Production build
npm run preview # Preview production build
```

## Guidelines

- Use functional React components with hooks.
- Use Tailwind utility classes for all styling — avoid writing custom CSS unless absolutely necessary.
- Keep components small and focused. Extract reusable components into `src/components/`.
- Place shared types in `src/types/`.
- Place utility functions in `src/utils/`.

## Backend / Database

This project does **not** include a backend by default. If backend logic, authentication, or a database is needed, install and configure **Supabase**:

```bash
npm install @supabase/supabase-js
```

Then create a Supabase client in `src/lib/supabase.ts`:

```ts
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL
const supabaseAnonKey = import.meta.env.VITE_SUPABASE_ANON_KEY

export const supabase = createClient(supabaseUrl, supabaseAnonKey)
```

Add the required environment variables to a `.env.local` file (never commit this):

```
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

Supabase provides: Postgres database, authentication, edge functions, realtime subscriptions, and file storage.
