<h1 align="center"><img src="readme-assets/title.svg" alt="Notely" width="100%"></h1>

<p align="center">
  <a href="https://notely-rho-three.vercel.app/">Live</a> ·
  <a href="#features">Features</a> ·
  <a href="#storage-and-access">Data</a> ·
  <a href="#setup">Setup</a> ·
  <a href="#checks">Checks</a>
</p>

<p align="center">
  <code>Next.js</code> <code>React</code> <code>TypeScript</code> <code>BlockNote</code> <code>Convex</code> <code>Clerk</code> <code>EdgeStore</code> <code>Tailwind&nbsp;CSS</code>
</p>

**Notely** is a web notebook. Each workspace is a tree of pages called *canvases*. A page can hold its own notes and subpages, and each page has its own link and publishing settings.

## <img src="readme-assets/section-01.svg" width="42" alt="" align="absmiddle">Features

| Area | Behaviour |
| --- | --- |
| **Writing** | Edit text and lists as blocks. Add a page icon or cover image and switch between light and dark themes. |
| **Organization** | Create subpages in the sidebar and expand or collapse a branch. Search page titles with <kbd>Ctrl</kbd> + <kbd>K</kbd> or <kbd>Cmd</kbd> + <kbd>K</kbd>. |
| **Sync** | Save edits to Convex and open the same workspace on another signed-in device. |
| **Sharing** | Publish an individual page at a read-only link and unpublish it later. Child pages keep their own visibility settings. |
| **Recovery** | Archive a page with its descendants, search the trash and restore a branch or permanently delete a page. |

## <img src="readme-assets/section-02.svg" width="42" alt="" align="absmiddle">Storage and access

**Editing**<br>
[The editor](components/Editor.tsx) serializes BlockNote blocks as JSON and waits two seconds after changes before saving. EdgeStore hosts uploaded covers.

**Page hierarchy**<br>
The [Convex schema](convex/schema.ts) indexes pages by owner and parent. The [page mutations](convex/canvas.ts) follow those links when archiving or restoring a branch. Restoring a child while its parent is still in the trash moves it to the top level.

**Access**<br>
Clerk supplies the user identity. The published page at `/preview/<id>` uses a read-only editor. An unpublished or archived page is unavailable to signed-out visitors.

## <img src="readme-assets/section-03.svg" width="42" alt="" align="absmiddle">Setup

Use **Node.js** and **npm** with development projects in Clerk, Convex and EdgeStore.

### Connect Clerk and Convex

1. Run `npm ci`. Enable the Convex integration in Clerk.
2. Set `domain` in [`convex/auth.config.ts`](convex/auth.config.ts) to your Clerk issuer URL. Keep `applicationID` set to `convex`.
3. Run `npx convex dev` and follow the prompts. Leave the process running. The CLI writes `NEXT_PUBLIC_CONVEX_URL` to `.env.local`.

### Run Next.js

Add the following keys to `.env.local`, using values from Clerk and EdgeStore.

```dotenv
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
EDGE_STORE_ACCESS_KEY=
EDGE_STORE_SECRET_KEY=
```

Run `npm run dev` in another terminal and open [localhost:3000](http://localhost:3000).

## <img src="readme-assets/section-04.svg" width="42" alt="" align="absmiddle">Checks

Run `npm run lint` for static checks. To check access manually, publish a sample page and open its link in a private window. Unpublish the page and reload that window to confirm public access has ended.
