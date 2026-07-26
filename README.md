# Vegan Lane

An Estonian-language vegan recipe site. Recipes are browsable by category, with
an editorial layout and motion that stays out of the way of reading.

**Live:** [veganlane.vercel.app](https://veganlane.vercel.app)

## Stack

- **Next.js** (App Router) with **TypeScript**
- **Tailwind CSS** for styling
- **Framer Motion** for transitions, **Lenis** for smooth scrolling
- Deployed on **Vercel**

## Structure

| Route | Purpose |
|---|---|
| `/` | Landing page |
| `/retseptid` | Recipe index |
| `/kategooria` | Category browsing |
| `/meist` | About |

SEO is handled in-app rather than bolted on: `sitemap.ts` and `robots.ts`
generate at build time, and `not-found.tsx` gives 404s a real page instead of
the framework default.

## Running locally

```bash
npm install
npm run dev
```

Opens on http://localhost:3000
