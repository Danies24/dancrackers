This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Season switch (open or close the site)

- The site is **open by default**. While closed, every public page shows `/closed` (HTTP 503 + Retry-After), and `/api/enquiry`, `/api/general-enquiry`, `/api/cart/share`, `/api/track` refuse writes. `/admin`, `/terms`, `/privacy`, `/compliance` stay reachable. Logic: `lib/season.ts` + `proxy.ts`; page: `app/closed/page.tsx`.
- **Close:** set `SITE_CLOSED=true` in Vercel env vars and redeploy. Remove it to reopen.
- **Digest/SLA email:** off unless `DIGEST_ENABLED=true`; also re-add the two cron entries (`/api/cron/digest`, `30 3 * * *` and `30 12 * * *`) to `vercel.json`.
- Update the "Diwali 2027" wording in `app/closed/page.tsx` and the proxy message when the next season's date changes.
