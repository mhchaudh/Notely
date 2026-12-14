<h1 align="center"><img src="readme-assets/title.svg" alt="Notely" width="100%"></h1>

<p align="center">
  <a href="https://notely-rho-three.vercel.app/">Live site</a> &nbsp;·&nbsp;
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#setup">Setup</a> &nbsp;·&nbsp;
  <a href="#checks">Checks</a>
</p>

**Notely** is a web notebook built with Next.js, BlockNote and Convex. A workspace contains a tree of pages, called *canvases* in the app. Each page has its own content, appearance and publishing settings.

## Features

| Area | Behaviour |
| --- | --- |
| Writing | Edit text and lists as blocks. Add a page icon or cover image and switch between light and dark themes. |
| Organization | Create subpages in the sidebar and expand or collapse a branch. Search page titles with <kbd>Ctrl</kbd> + <kbd>K</kbd> or <kbd>Cmd</kbd> + <kbd>K</kbd>. |
| Sync | Save edits to Convex and open the same workspace on another signed-in device. |
| Sharing | Publish an individual page at a read-only link and unpublish it later. Child pages keep their own visibility settings. |
| Recovery | Archive a page with its descendants, search the trash and restore a branch or permanently delete a page. |

<details>
<summary><strong>Preview</strong> · Notebook and nested page layout</summary>

[![Notely landing page with an illustration of project notes, research and a first draft](readme-assets/pages.webp)](https://notely-rho-three.vercel.app/)

</details>

## Storage and access

- [The editor](components/Editor.tsx) serializes BlockNote blocks as JSON and waits two seconds after changes before saving. EdgeStore hosts uploaded covers.
- The [Convex schema](convex/schema.ts) indexes pages by owner and parent. The [page mutations](convex/canvas.ts) follow those links when archiving or restoring a branch. Restoring a child while its parent is still in the trash moves it to the top level.
- Clerk supplies the user identity. The public preview at `/preview/<id>` uses a read-only editor. An unpublished or archived page is unavailable to signed-out visitors.

## Setup

Use Node.js and npm with development projects in Clerk, Convex and EdgeStore.

1. Run `npm ci`. Enable the Convex integration in Clerk.
2. Set `domain` in [`convex/auth.config.ts`](convex/auth.config.ts) to your Clerk issuer URL. Keep `applicationID` set to `convex`.
3. Run `npx convex dev` and follow the prompts. Leave the process running. The CLI writes `NEXT_PUBLIC_CONVEX_URL` to `.env.local`.
4. Add the following keys to the same file, using values from Clerk and EdgeStore.

```dotenv
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
EDGE_STORE_ACCESS_KEY=
EDGE_STORE_SECRET_KEY=
```

Run `npm run dev` in another terminal and open [localhost:3000](http://localhost:3000).

## Checks

Run `npm run lint` for static checks. To check access manually, publish a sample page and open its link in a private window. Unpublish the page and reload that window to confirm public access has ended.
