# Astronauts Web App

A frontend learning project from 2024 built with React, TypeScript and Next.js: a CRUD interface for astronaut records.

The app is not deployed anywhere and this repository contains the frontend only. The REST API it was written against is no longer running.

## Features

- List, search, create, edit and delete astronaut records.
- Reusable components, modal dialogs and forms with client-side validation.
- Custom React hooks for API requests and loading, error and success states.
- Responsive styling with Tailwind CSS and toast notifications.

## Tech stack

- Next.js 14 (App Router), React 18 and TypeScript 5
- Tailwind CSS, React Hook Form and React Toastify

## Run locally

With Node.js and npm installed, run:

```bash
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Without an API, the interface starts but there are no records to show or edit.

To use it with your own API, copy `.env.example` to `.env.local`, set `NEXT_PUBLIC_ASTRONAUTS_API_URL` and restart the development server. The API must allow the frontend origin via CORS and implement:

| Method | Path | Success status |
| --- | --- | --- |
| `GET` | `/` | `200` with an array of astronauts |
| `POST` | `/` | `201` |
| `PUT` | `/{id}` | `204` |
| `DELETE` | `/{id}` | `204` |

An astronaut has `id`, `name`, `surname`, `birthDate` and `superpower`, all strings.

## Project status

This repository is preserved as a portfolio snapshot of my earlier frontend work, not a maintained application. Dependencies are intentionally unchanged; the original versions have known security advisories. Do not deploy this version publicly without updating and auditing dependencies.
