# Deployment

Production is two services.

| Service | Role | Public URL in the current source |
| --- | --- | --- |
| Vue static site | Pages and client routing | https://ldmf.onrender.com |
| Express proxy | NewsAPI | https://lib-dem-news-server.onrender.com |

The live site responds at [https://ldmf.onrender.com](https://ldmf.onrender.com). The news host is what `HomePage.vue` and `News.vue` call. Confirm it is awake before expecting articles: a free Render web service sleeps after a period of inactivity and can answer 503 until it starts.

## Frontend

```bash
npm install
npm run build
```

Publish the `dist/` directory as a static site, or as a web service whose start command serves that folder. Vue Router uses `createWebHistory`, so the host must rewrite unknown paths to `index.html`. Otherwise a refresh on `/news` or `/campaigns` returns 404.

`public/index.html` and `public/sitemap.xml` still contain `https://yourdomain.com` placeholders. Update those before treating SEO tags as production metadata. This documentation does not change those files.

## News proxy

Install dependencies in `server/` and start with:

```bash
node index.js
```

Set these on the host, not in git:

| Variable | Required | Notes |
| --- | --- | --- |
| `NEWS_API_KEY` | Yes | NewsAPI key |
| `PORT` | Usually set by the host | Defaults to 3000 |

CORS only allows `https://ldmf.onrender.com`. A frontend on another origin will be blocked until `server/index.js` is updated.

Render’s disk is ephemeral. Environment variables are the right place for `NEWS_API_KEY`. Bind the HTTP server to the port the platform provides; the current `app.listen(PORT)` does that.
