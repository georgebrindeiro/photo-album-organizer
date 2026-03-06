# Photo Album Organizer

Organize photos in flat, date-grouped albums. Pick a photo folder once, create albums, add photos, and reorder albums by drag-and-drop.

## Setup

```bash
npm install
npm run dev
```

Open the URL shown (e.g. http://localhost:5173). On first run, choose a photo folder (browser must support File System Access API or you can use file input when adding photos to an album).

## Scripts

- `npm run dev` – Dev server
- `npm run build` – Production build
- `npm run preview` – Preview build
- `npm run test` – Run tests
- `npm run lint` – Lint
- `npm run format` – Format with Prettier

## Deploy on Vercel (share the app)

You can host the app on [Vercel](https://vercel.com) so anyone can open the link and use it.

- **Storage stays local:** All data (albums, photos, profile) lives in each visitor’s browser (IndexedDB). There is no server database. Every person who opens your Vercel URL gets their own private data on their device; nothing is shared between users.
- **No backend or auth:** The app is a static site. Deploy the `dist` folder; no API or env vars required.

**Steps:**

1. Push the repo to GitHub (or GitLab/Bitbucket).
2. In [Vercel](https://vercel.com), **Add New Project** and import the repo.
3. Leave **Build Command** as `npm run build` and **Output Directory** as `dist` (or rely on `vercel.json` in the repo).
4. Deploy. Vercel will give you a URL (e.g. `https://your-app.vercel.app`).

Anyone visiting that URL can use the app. They’ll be asked to choose a photo folder (or use the file picker when adding photos); their albums and photos stay in their browser only.

## v1 behavior

- **Single tab:** Reorder and edits are not coordinated across multiple tabs; last write wins. Multi-tab support is out of scope for v1.

## Spec and design

- [Feature spec](specs/001-photo-album-organizer/spec.md)
- [Implementation plan](specs/001-photo-album-organizer/plan.md)
- [Tasks](specs/001-photo-album-organizer/tasks.md)
# photo-album-organizer
