# Publish the Interact demo on Cloudflare Pages

The local preview is not a public URL yet. This guide publishes the static prototype; it does not add a database, real accounts, or TON integration.

## 1. Create a GitHub repository

1. In GitHub, create a new repository named `interact-mvp` (Private is fine while preparing; make it Public if you want a public code link).
2. Upload the contents of this project folder to the repository root. The root should contain `index.html`, `README.md`, `_headers`, and `DEPLOY_CLOUDFLARE.md` (not an extra nested `interact-mvp/` folder).
3. Commit the files to the default branch.

You can upload through GitHub's web interface, GitHub Desktop, or Git. Never put passwords, API tokens, wallet seed phrases, or private keys in the repository.

## 2. Connect the repository to Cloudflare Pages

1. Sign in to the Cloudflare dashboard and open **Workers & Pages**.
2. Create an application, choose **Pages**, then connect to Git and select the `interact-mvp` repository.
3. Use the no-framework/static-site option. Leave the build command empty and set the build output directory to `.` (the repository root).
4. Deploy. Cloudflare should provide a `*.pages.dev` URL. Open it on phone and desktop to check the layout and try posting, liking and the points demo.

If Cloudflare's dashboard labels differ, use its current static-site/Git integration flow. Keep the deployment on Free and check the billing screen before enabling any paid feature.

## 3. Before sharing publicly

- The site is an early prototype; tell testers that all points and sample activity are simulated.
- Do not invite users to enter real passwords, personal data, or wallet details.
- Add a real support contact, privacy notice and terms before collecting real user data.
- Ask a small group of testers for feedback and record genuine, consented feedback—do not present demo activity as real traction.
- For the Cloudflare for Startups application, verify current eligibility and provide a domain-matching business email if required. The `pages.dev` URL is useful for an initial demo, but does not replace every program requirement.

## 4. The next engineering milestone after a public demo

Add a minimal Cloudflare Worker API and D1 database for accounts, posts, follows, engagement events and an append-only points ledger. Then add real authentication, moderation/reporting, anti-abuse controls and photo uploads. Defer Stream video and TON mainnet token work until the product rules and costs are validated.
