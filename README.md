# User Catalog

User catalog SPA built with React 19, TypeScript 5, Tailwind CSS v4, and ShadcnUI.

## Tech Stack

- **React 19** — UI library
- **TypeScript 5** — strict typing throughout, no `any`
- **Tailwind CSS v4** — styling
- **ShadcnUI** — Component libraries
- **Axios** — HTTP client
- **Lucide React** — icon set
- **ESLint** — linting with strict TypeScript rules
- **Prettier** — code formatting
- **Vite 6** — build tool

## Features

- UserList with avatar, name, email, phone, location, etc.
- Search user by name
- Pagination for Users List
- Skeleton loading states
- Error boundary with readable messages

## Getting Started

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Production Build

```bash
npm run build
npm run preview
```

### Linting & Formatting

```bash
npm run lint        # ESLint check
npm run lint:fix    # ESLint auto-fix
npm run format      # Prettier format
```

## Project Structure

```
├── src
│   ├── api
│   │   ├── apiClient.ts            # Axios API client
│   │   ├── api.helper.ts           # Axios API helper functions
│   │   └── services                # Api services
│   │       └── users.ts
│   ├── pages                       # Page components
│   │   ├── UsersListPage           # User List page component
│   ├── components
│   │   ├── custom                  # Custom component
│   │   │   ├── ErrorMessage.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── Header.tsx
│   │   │   ├── Pagination.tsx
│   │   │   ├── SearchBar.tsx
│   │   │   ├── UserCardSkeleton.tsx
│   │   │   ├── UserCard.tsx
│   │   │   └── UserList.tsx
│   │   ├── ErrorBoundary.tsx
│   │   └── ui                     # ShadcnUI components
│   │       ├── Avatar.tsx
│   │       ├── Badge.tsx
│   │       ├── Button.tsx
│   │       └── Input.tsx
├── hooks/
│   ├── useDebounce.ts             # Generic debounce hook
│   └── useUsers.ts                # Data fetching and pagination logic
├── lib/
│   └── utils.ts                   # cn() utility
├── types/
│   └── user.ts                    # API response types
├── App.tsx                        # Root component
├── index.css                      # Tailwind v4 + CSS variables
└── main.tsx                       # Entry point
```

## Generate new components

`npx shadcn@latest add <component_name>`

## API

Uses [DummyJSON](https://dummyjson.com/docs/users):

- `GET /users?limit=12&skip=0` — paginated list
- `GET /users/search?q=Emily&limit=12&skip=0` — search with pagination
