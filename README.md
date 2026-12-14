# Bega Garahan

Personal website and portfolio live at [garahanov.vercel.app](https://garahanov.vercel.app).

It brings together my work as a Technical Expert at Apple Japan, my master's research in Policy Sciences at Waseda University, my engineering and international relations background, selected projects, and short journal notes.

## Structure

- `lib/content.ts` holds my bio, timeline, publications, and project entries.
- `content/events/` stores Markdown journal entries rendered with Remark.
- `app/` and `components/` contain the Next.js App Router pages and UI.

## Running locally

```bash
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Run typechecking and a production build before pushing:

```bash
npm run check
```

## Stack

Next.js 16, React 19, TypeScript, Tailwind CSS, Framer Motion, Gray Matter, and Vercel.
