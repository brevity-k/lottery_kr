# 로또 (lottery.io.kr)

Public repo (brevity-k/lottery_kr). Only the `brevity-k` identity may appear in code, commits, PRs or docs; git is configured with the brevity-k noreply email.

Korean lotto site: Next.js 16 static, Chart.js. All data is read at build time; the only runtime endpoint is `api/contact.js` (Resend).

## Commands

```bash
npm run dev | build | lint     # prebuild runs update-data; it degrades gracefully offline
npm run update-data            # scrape superkts.com -> src/data/lotto.json (keeps lotto.json.bak)
npm run generate-blog | generate-prediction   # Claude API
npm run health-check
npm run post-to-x              # scripts/post-to-bluesky.ts also exists
```

## Things to know

- The official dhlottery.co.kr API is blocked by bot protection; superkts.com is the source. `totSellamnt` is always 0 there. Rounds with no 1st-prize winner are real, not parse errors.
- All dates are KST: `src/lib/utils/kst.ts` (app), `scripts/lib/shared.ts` (scripts). Scripts share paths, constants and `withRetry()` from `scripts/lib/shared.ts`.
- Dynamic routes use Next.js 16 async params (`params: Promise<...>`, `await params`).
- Blog posts are JSON in `content/blog/` (`slug, title, description, content, date, category, tags`); topics rotate from `scripts/blog-topics.json`.
- Content workflows commit data updates before generating content, so an AI failure doesn't lose data.
- `AdBanner.tsx` renders nothing unless `NEXT_PUBLIC_ADSENSE_CLIENT` is set.
- Sitemap uses real draw/post dates, never `new Date()`. `/privacy`, `/terms`, `/contact` are noindex.
