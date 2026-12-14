<p align="center"><img src="public/logo_invert.svg" width="52" alt="Notely logo"></p>
<h1 align="center">Notely</h1>
<p align="center">A workspace for notes, documents and ideas.</p>
<p align="center"><a href="https://notely-rho-three.vercel.app/"><strong>Open Notely</strong></a></p>

<a href="https://notely-rho-three.vercel.app/"><img src="https://raw.githubusercontent.com/mhchaudh/Portfolio-2/main/public/Notely.png" alt="Notely workspace preview" width="100%"></a>

## Features

- Block-based rich-text editing with BlockNote.
- Nested pages, search, cover images and document publishing.
- Real-time persistence and per-user document access.
- Trash with archive and restore operations.

## Stack

Next.js, React, TypeScript, Tailwind CSS, BlockNote, Clerk, Convex and EdgeStore.

The [canvas data model](convex/schema.ts) stores content, parent pages, ownership and publication state. Document operations live in [convex/canvas.ts](convex/canvas.ts).

## Development

Create Clerk, Convex and EdgeStore projects and configure their credentials locally. Update [convex/auth.config.ts](convex/auth.config.ts) with your Clerk issuer and create the Clerk Convex JWT template.

```bash
npm install
npx convex dev
```

In a separate terminal:

```bash
npm run dev
```

Open [localhost:3000](http://localhost:3000).
