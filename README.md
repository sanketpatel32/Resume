# Sanket Patel's portfolio

[Live site](https://sanketpatel.online/) · [Developer documentation](https://sanketpatel.online/developers) · [CI results](https://github.com/sanketpatel32/Resume/actions/workflows/ci.yml)

A Next.js and TypeScript portfolio for my work on backend systems, AI products, and local-first developer tools. The homepage combines project case studies with a scroll-driven WebGL experience. The site also serves Markdown through HTTP content negotiation and provides a contact API and MCP endpoint.

## Run locally

Use Node.js 24 and npm.

```sh
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). To enable email delivery from the contact form, set `BREVO_API_KEY` and `CONTACT_EMAIL` in `.env.local`.

## Verify changes

```sh
npm run lint
npm run build
npm start
```

With the server running on port 3000, run `npm test` in a second terminal. The suite covers project case studies, Markdown negotiation, and public HTTP routes. Local runs skip HTTP cases when the server is unavailable. CI sets `PORTFOLIO_REQUIRE_HTTP=1` so an unavailable server fails the test run. The negotiation tests exercise the same TypeScript module the proxy uses.

Routes live in [`src/app`](src/app). Portfolio content and presentation live in [`src/features/resume`](src/features/resume).
