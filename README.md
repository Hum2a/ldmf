# LDMF

**The public website for the Liberal Democrats Muslim Forum.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Vue 3](https://img.shields.io/badge/Vue.js-3.2-4FC08D?logo=vue.js&logoColor=white)](https://vuejs.org/)
[![Live site](https://img.shields.io/badge/demo-ldmf.onrender.com-7957d5)](https://ldmf.onrender.com)

LDMF is a Vue 3 single-page site for the Liberal Democrats Muslim Forum. It presents the forum’s mission, campaigns, and a news section, and it includes a small Express service that proxies [NewsAPI](https://newsapi.org/) so the browser never holds an API key.

The running site is [https://ldmf.onrender.com](https://ldmf.onrender.com).

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [Licence](#licence)
- [Contact](#contact)

## Features

- Home page with a hero, impact highlights, and the latest Liberal Democrat news
- About, contact, and join pages
- Campaign pages for climate, mental health, equality, education, Brexit, and housing
- News list with search and category filters, loaded through the news proxy
- Site search page
- Mobile navigation
- A dedicated Express API (`GET /api/news` and `GET /api/newss`) that calls NewsAPI server-side

## Tech stack

| Layer | Choice |
| --- | --- |
| UI | Vue 3, Vue Router 4, Font Awesome |
| HTTP | Axios |
| Build | Vue CLI 5, Babel, ESLint |
| News API | Express 4, CORS, dotenv, NewsAPI |

## Getting started

### Prerequisites

- Node.js 18 or newer
- npm 9 or newer
- A [NewsAPI](https://newsapi.org/) key, only if you run the news server locally

### Install

```bash
git clone https://github.com/Hum2a/ldmf.git
cd ldmf
npm install
```

The news server has its own dependencies:

```bash
cd server
npm install
```

### Environment variables

The Vue app does not read environment variables. News requests in the current source go to the hosted proxy at `https://lib-dem-news-server.onrender.com`.

The Express server reads a local `.env` file (gitignored). Create `server/.env` with placeholders only:

```bash
NEWS_API_KEY=your_newsapi_key
PORT=3000
```

`NEWS_API_KEY` is sent to NewsAPI. `PORT` defaults to `3000` when it is unset. Do not commit real keys.

CORS on the server allows `GET` requests from `https://ldmf.onrender.com`. Change that origin in `server/index.js` if you serve the frontend from somewhere else.

### Run

In one terminal, from the repository root:

```bash
npm run serve
```

Open [http://localhost:8080](http://localhost:8080).

In another terminal, if you want the local news proxy:

```bash
cd server
node index.js
```

The proxy listens on port 3000. The Vue pages still call the hosted news URL until that address is pointed at your local server.

## Scripts

From the repository root:

| Command | What it does |
| --- | --- |
| `npm run serve` | Vue CLI development server on port 8080 |
| `npm run build` | Production build in `dist/` |
| `npm run lint` | ESLint via Vue CLI (`plugin:vue/vue3-essential` and `eslint:recommended`) |

From `server/`:

| Command | What it does |
| --- | --- |
| `node index.js` | Start the NewsAPI proxy |

There is no automated test suite.

## Project structure

```
ldmf/
├── public/                 # index.html, favicon, robots.txt, sitemap, web manifest
├── server/                 # Express news proxy
│   └── index.js
├── src/
│   ├── assets/             # Logos and icons
│   ├── components/
│   │   ├── campaigns/      # Individual campaign pages
│   │   └── pages/          # Home, about, news, contact, join, search
│   ├── plugins/            # Font Awesome registration
│   ├── router/router.js    # Client routes
│   ├── App.vue
│   └── main.js
├── docs/                   # Architecture, development, and deployment notes
└── vue.config.js
```

### Routes

| Path | Page |
| --- | --- |
| `/` | Home |
| `/about` | About the forum |
| `/contact` | Contact |
| `/join` | Join |
| `/news` | News |
| `/search` | Search |
| `/campaigns` | Campaign index |
| `/campaigns/climate-emergency` | Climate |
| `/campaigns/mental-health` | Mental health |
| `/campaigns/equality` | Equality |
| `/campaigns/education` | Education |
| `/campaigns/Brexit` | Brexit |
| `/campaigns/housing` | Housing |
| `/palestine-israel-war` | Palestine and Israel |

## Deployment

The frontend is published at [https://ldmf.onrender.com](https://ldmf.onrender.com). The news proxy the pages call is `https://lib-dem-news-server.onrender.com`.

Build the static site with `npm run build` and serve `dist/`. Run the API with `node index.js` and set `NEWS_API_KEY` (and `PORT` if the host does not set it) in the service environment. Render’s filesystem is ephemeral, so keep the key in the host’s environment settings, not in the repo.

See [docs/deployment.md](docs/deployment.md) for the two-service layout.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Please follow the [Code of Conduct](CODE_OF_CONDUCT.md). Security reports go through [SECURITY.md](SECURITY.md). Questions about using the project are in [SUPPORT.md](SUPPORT.md).

## Licence

This project is licensed under the MIT License. See [LICENSE](LICENSE). Copyright (c) 2023 LDMF.

## Contact

Humza Butt — [GitHub @Hum2a](https://github.com/Hum2a)

Repository: [https://github.com/Hum2a/ldmf](https://github.com/Hum2a/ldmf)
