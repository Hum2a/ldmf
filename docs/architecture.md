# Architecture

LDMF is two small processes that deploy separately.

## Frontend

A Vue 3 single-page application. `src/main.js` mounts `App.vue`, registers Font Awesome, and installs the router from `src/router/router.js`. Each page is a single-file component under `src/components/pages` or `src/components/campaigns`. There is no shared layout component: several pages repeat their own header and footer.

Vue CLI (`vue.config.js`) builds the app. `transpileDependencies` is on. There is no custom public path, proxy, or environment injection.

The home page and the news page request articles with Axios from a fixed URL:

`https://lib-dem-news-server.onrender.com/api/news`

They map NewsAPI’s `articles` array into title, description, URL, and image. The news page also assigns a category for client-side filtering. The search page is a local route (`/search`) and does not call the news API.

## News proxy

`server/index.js` is an Express app.

- `GET /api/news` asks NewsAPI for three English articles about “Liberal Democrats”, newest first.
- `GET /api/newss` asks for thirty articles with the same query. The current Vue pages call `/api/news` only.
- The NewsAPI key is `process.env.NEWS_API_KEY`, loaded with dotenv.
- CORS allows `GET` from `https://ldmf.onrender.com`.
- The process listens on `process.env.PORT` or 3000.

The browser never sees the API key. Failures are returned with the upstream status, or 500, and the error message as the body.

## What is not in this repo

Membership, contact forms, and campaign copy are static Vue templates. Social links in the home footer are placeholders (`href="#"`). There is no database and no authentication.
