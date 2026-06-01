# Artwork Gallery

A full-stack web application for searching and saving artworks from the Metropolitan Museum of Art. Built with Next.js, React, and MongoDB.

**[Live Demo](https://my-app-omega-roan-51.vercel.app/)**

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Next.js (SSR) |
| Backend | Next.js API Routes |
| Database | MongoDB |
| Auth | JSON Web Tokens (JWT) |
| Testing | Cypress (E2E) |
| Deployment | Vercel |

---

## Features

- **Artwork Search** — Query the Metropolitan Museum of Art Collection API by title, artist, or category
- **Favorites** — Save and manage a personal list of artworks per authenticated user
- **JWT Authentication** — Protected routes redirect unauthenticated users to login; tokens validated server-side
- **Server-Side Rendering** — Pages rendered on the server via Next.js for faster initial load

---

## API Routes

| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| GET | `/api/artworks` | Search Met Museum Collection API | No |
| POST | `/api/auth/login` | Authenticate user, return JWT | No |
| GET | `/api/favorites` | Get saved favorites for current user | Yes |
| POST | `/api/favorites` | Save an artwork to favorites | Yes |
| DELETE | `/api/favorites/:id` | Remove an artwork from favorites | Yes |

---

## Project Structure

```
src/
├── pages/
│   ├── api/          # Route handlers (auth, artworks, favorites)
│   ├── login.js      # Login page
│   ├── search.js     # Protected search page
│   └── favourites.js # Protected favorites page
├── components/       # Reusable UI components
├── lib/
│   ├── mongodb.js    # MongoDB connection helper
│   └── auth.js       # JWT utility functions
└── cypress/
    └── e2e/          # E2E test specs
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB instance (local or Atlas)

### Installation

```bash
git clone https://github.com/brocoli05/my-app.git
cd my-app
npm install
```

### Environment Variables

Create a `.env.local` file in the root directory:

```
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

### Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## Testing

E2E tests are written in Cypress, covering the core authentication flow.

### Run Tests

```bash
# Open Cypress Test Runner
npx cypress open

# Run headless
npx cypress run
```

### Test Coverage

**Authentication Flow (`login.cy.js`)**

| Test | Description |
|---|---|
| Protected route redirect | Unauthenticated access to `/search` redirects to `/login` |
| Invalid credentials rejected | Invalid input keeps user on `/login` |
| Valid credentials granted | Successful login redirects to `/favourites` |

