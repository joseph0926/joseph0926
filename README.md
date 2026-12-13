## 김영훈 (Younghoon Kim)

I'm a frontend engineer at EA Korea, where I build tools for FC Online operators and QA teams. I previously worked on TicketLink at NHN Injeinc and Cobak at PandoraTV.

[![Blog](https://img.shields.io/badge/Blog-000000?style=flat&logo=rss&logoColor=white)](https://www.joseph0926.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/joseph0926)

---

### [Lastframe](https://github.com/joseph0926/lastframe)

I built Lastframe to show a saved preview while a web app loads on a return visit.

In Stillfold, a Mac photo gallery, I noticed that reopening the app could briefly show Favorites before switching to the full library. I added a way for the app to decide which views Lastframe can save. In a test build of Stillfold, I used that option to skip views that didn't match the opening screen.

I tested 18 combinations of gallery view, window visibility, and quit timing five times each. The wrong preview appeared in all 90 runs before the change and none after it. [Test setup and results](https://github.com/joseph0926/lastframe/blob/main/bench/stillfold-revisit/README.md)

---

### Open Source

[**12 merged PRs** across React Router, TanStack Query, React Hook Form, TanStack Router, and Redux Toolkit](https://github.com/search?q=is%3Apr+author%3Ajoseph0926+is%3Amerged+repo%3Aremix-run%2Freact-router+repo%3ATanStack%2Fquery+repo%3Areact-hook-form%2Freact-hook-form+repo%3ATanStack%2Frouter+repo%3Areduxjs%2Fredux-toolkit&type=pullrequests)

- TanStack Query [#8641](https://github.com/TanStack/query/pull/8641): Reduced repeated work when matching observers in `useQueries`. In a separate measurement with 500 queries, `findMatchingObservers` calls fell from about 4,500 to about 2,000.
- TanStack Query [#9592](https://github.com/TanStack/query/pull/9592): Fixed a bug that prevented `combine` from running again after cache restoration when wrapped in `useCallback`.
- React Router [#14687](https://github.com/remix-run/react-router/pull/14687): Made `<Links />` forward `crossOrigin` so stylesheets served from a CDN could preload with CORS.

---

### Tech Blog

- [How I turned bug reports into reproducible links](https://www.joseph0926.com/post/2026-08-31-bug-report-reproducible-link)
- [I upgraded DOMPurify, so why did I end up fixing happy-dom?](https://www.joseph0926.com/post/2026-07-14-upgraded-dompurify-why-fix-happy-dom)
- [React Query useQueries combine function bug fix: From PR to Merge](https://www.joseph0926.com/post/2025-09-02-react-query-usequeries-combine-pr-merge)
