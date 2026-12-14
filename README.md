<img src="public/logo_invert.svg" alt="" width="56">

# Notely

A personal workspace for notes, documents and nested pages.

[Open Notely](https://notely-rho-three.vercel.app/) · `Next.js` `Convex` `BlockNote`

## Workspace

- Rich-text, block-based editing with BlockNote.
- Nested canvases for organizing documents.
- Real-time persistence through Convex.
- Cover images and file storage through EdgeStore.
- Archive, restore, search and publish pages.

## Implementation

| Layer | Tools |
| --- | --- |
| Interface | Next.js, React, TypeScript, Tailwind CSS |
| Editor | BlockNote |
| Authentication | Clerk |
| Database | Convex |
| File storage | EdgeStore |

The canvas model stores page content, parent relationships, ownership and publication state. Indexed queries support the page tree and user-specific navigation.

## Local development

Configure Clerk, Convex and EdgeStore accounts. Set your Clerk keys and EdgeStore credentials in the local environment. Update [convex/auth.config.ts](convex/auth.config.ts) to use your own Clerk issuer and configure its Convex JWT template.

```bash
npm install
npx convex dev
```

In a separate terminal:

```bash
npm run dev
```

Open [localhost:3000](http://localhost:3000).

## Source

[app/](app/) — routes and pages · [components/](components/) — interface · [convex/canvas.ts](convex/canvas.ts) — document operations
