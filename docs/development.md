# Development

## Setup

From the repository root:

```bash
npm install
npm run serve
```

The dev server is [http://localhost:8080](http://localhost:8080). Vue CLI hot-reloads `.vue` files.

To run the news proxy beside it:

```bash
cd server
npm install
```

Create `server/.env` (this path is gitignored):

```bash
NEWS_API_KEY=your_newsapi_key
PORT=3000
```

Then:

```bash
node index.js
```

`GET http://localhost:3000/api/news` should return a NewsAPI JSON payload. The Vue pages still request `https://lib-dem-news-server.onrender.com/api/news` until that URL in `HomePage.vue` and `News.vue` is changed for local work.

## Lint

```bash
npm run lint
```

ESLint is configured in `package.json`: `plugin:vue/vue3-essential` and `eslint:recommended`, parsed with `@babel/eslint-parser`. There is no Prettier config and no test runner.

## Conventions

- Vue 3 single-file components, mostly Options API.
- Route names and paths live in `src/router/router.js`. The `@` alias points at `src/` (see `jsconfig.json`).
- Keep secrets in `server/.env` or the host’s environment. Never commit a NewsAPI key.
- Static assets belong in `src/assets` (imported by components) or `public/` (copied as-is).

## Node version

Use Node.js 18 or newer. Vue CLI 5 and the Express server both run on that line. The lockfile is npm.
