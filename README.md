# Personal Website (Bega Garahan)

Source code for [garahanov.vercel.app](https://garahanov.vercel.app), built with Next.js App Router and deployed on Vercel.

## Structure

- `lib/content.ts` holds structured profile, research, and project entries.
- `content/events/` stores Markdown journal entries rendered on the server with Remark.
- `app/` and `components/` contain the App Router pages, SEO metadata, and UI components.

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
