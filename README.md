# Astronauts Web App

A historical full-stack learning project from 2024, demonstrating React, TypeScript and integration with an ASP.NET Core REST API.

## Features

- List, search, create, edit and delete astronaut records.
- Reusable components, modal dialogs and forms with client-side validation.
- Custom React hooks for API requests and loading, error and success states.
- Responsive styling with Tailwind CSS and toast notifications.

## Tech stack

- Next.js 14 (App Router), React 18 and TypeScript 5
- Tailwind CSS, React Hook Form and React Toastify
- Companion backend: ASP.NET Core Web API (.NET 8), Entity Framework Core and SQL Server

## Run locally

With Node.js and npm installed, run:

```bash
npm ci
cp .env.example .env.local
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). CRUD operations require a running compatible backend. The default API endpoint is `https://localhost:7101/api/astronauts`; set `NEXT_PUBLIC_ASTRONAUTS_API_URL` in `.env.local` to override it. Restart the development server after changing the value. The backend must allow the frontend origin via CORS and have a trusted local HTTPS certificate when using HTTPS.

The companion backend is [AstronautsWebApplicationBE](https://github.com/itsmeLukas/AstronautsWebApplicationBE) (access may be restricted).

## Project status

This repository is preserved as a portfolio snapshot of my earlier frontend work, not a maintained production application. Dependencies are intentionally unchanged; the original versions have known security advisories. Do not deploy this version publicly without updating and auditing dependencies. No live hosted demo is promised.
