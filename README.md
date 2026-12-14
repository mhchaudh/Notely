# Notely

Notely is a notebook with nested pages. Keep your research, outline and drafts under one project, then publish just the page you want to share.

**[Open Notely](https://notely-rho-three.vercel.app/)**

[![Notely landing page alongside a notebook with an outline, research and a first draft](readme-assets/pages.webp)](https://notely-rho-three.vercel.app/)

## Working with a notebook

Press **Ctrl+K** or **Cmd+K** to jump to a page. The [BlockNote editor](components/Editor.tsx) stores the document as blocks in Convex. You can add a cover image through EdgeStore.

- **Publish** creates a read-only link to one page. Its children keep their own publishing settings.
- **Archive** moves the page and its descendants to the trash. Restoring the parent brings the branch back.

The [Convex mutations](convex/canvas.ts) walk the page tree when you archive or restore a branch.

## Run locally

You'll need Node.js, npm and development projects in Clerk, Convex and EdgeStore.

1. Run `npm ci`. Enable the Convex integration in Clerk.
2. Replace the existing `domain` in [`convex/auth.config.ts`](convex/auth.config.ts) with your Clerk issuer URL. Keep `applicationID` set to `convex`.
3. Run `npx convex dev` and follow the prompts. Leave it running. The CLI sets `NEXT_PUBLIC_CONVEX_URL` in `.env.local`.
4. Add your development keys to the same file.

```dotenv
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
EDGE_STORE_ACCESS_KEY=
EDGE_STORE_SECRET_KEY=
```

Start Next.js in a second terminal with `npm run dev` and open [localhost:3000](http://localhost:3000).
