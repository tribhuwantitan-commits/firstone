# Interact — SocialFi web MVP prototype

A zero-dependency, responsive browser prototype for demonstrating the Interact social feed and points concept. Built as a single static HTML file so it can be previewed locally and deployed as a static site without paid infrastructure.

## Run locally

```bash
cd interact-mvp
python3 -m http.server 4173 --bind 0.0.0.0
```

Then open `http://localhost:4173`.

## Included in this prototype

- Responsive home feed with seeded sample creators and posts
- For you / Following / Trending feed filters
- Like, comment, share-link, search and follow interactions
- Post composer; new demo posts are stored in the current browser's local storage
- Rewards page with a simulated points ledger and daily check-in
- Explore, Reels and Profile screens
- Clear disclosure that points are demo-only and have no monetary value

## Not connected yet

This is a front-end prototype, not a production social network. It has no server, real accounts, D1 database, R2 uploads, video streaming, Turnstile, TON Connect, Jetton, wallet signing, or production anti-bot protections. Interactions and point totals are simulated in browser local storage; clearing browser storage resets the demo. Do not use it to collect real personal, payment, or wallet data.

## Suggested next milestone

Deploy the static prototype as a public Pages demo, then connect a minimal Workers API + D1 schema for test accounts, posts, follows, engagement events and an auditable points ledger. Keep the live site honest about what is simulated, and add real authentication and moderation before opening it to public users.
