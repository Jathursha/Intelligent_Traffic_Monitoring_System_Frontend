# Traffic Monitoring UI (Next.js 15 + Azure Maps)

Frontend for an intelligent traffic monitoring system using Next.js 15 (App Router),
Azure Functions backend, Cosmos DB, and Azure Maps Web SDK.

## Features

- Login / Register (JWT stored in localStorage)
- Video upload to backend Azure Function
- List of uploaded videos with processing status / result summary
- Live traffic map powered by Azure Maps Web SDK
- API integration via `NEXT_PUBLIC_API_BASE_URL`

## Getting started

1. Install dependencies:

```bash
npm install
```

2. Configure environment:

Copy `.env.local.example` to `.env.local` and fill in your values:

```bash
cp .env.local.example .env.local
```

Set:

- `NEXT_PUBLIC_API_BASE_URL` to your Azure Functions app (e.g. `https://your-funcs.azurewebsites.net`)
- `NEXT_PUBLIC_AZURE_MAPS_KEY` to your Azure Maps subscription key

3. Run dev server:

```bash
npm run dev
```

Open http://localhost:3000

## Expected backend endpoints

This UI expects your Azure Functions to expose the following endpoints:

- `POST /api/auth/login` – { email, password } → { token, user }
- `POST /api/auth/register` – { email, password } → { token, user }
- `GET /api/videos` – list of uploaded videos
- `POST /api/videos` – multipart/form-data with `video` field
- `GET /api/live-locations` – list of live camera / congestion locations

You can adjust the paths in `lib/api/*.ts` if your routes differ.

## Notes

- All pages that use browser APIs are client components (`"use client"`).
- Azure Maps Web SDK is loaded dynamically in `app/map/page.tsx`.
- Token is stored in `localStorage` using helpers in `lib/api/client.ts`.
