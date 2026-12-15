# Boolfolio

Vue 3 front end of a portfolio. Projects and contact requests go through a REST API built in a second repository, [laravel-api](https://github.com/SimoneCerri/laravel-api).

![Projects, a project page and the contact form](docs/preview.webp)

## What it does

- Shows the projects from the API as cards, with type and technologies.
- Opens a page for each project at `/projects/:id`.
- Sends the contact form to the API and shows the server's validation messages under each field. The button is disabled while the request is running.
- Shows a 404 page for unknown addresses and for projects that do not exist.

## Pages

| Route | Page |
| --- | --- |
| `/` | Home |
| `/projects` | Project list |
| `/projects/:id` | One project |
| `/about` | About |
| `/contacts` | Contact form |
| anything else | 404 |

## Stack

Vue 3, Vue Router 4, Axios, Vite 5, Bootstrap 5, Font Awesome.

## Run it locally

1. Start [laravel-api](https://github.com/SimoneCerri/laravel-api#run-it-locally) first. The app expects it at `http://127.0.0.1:8000`.
2. With Node.js 18 or 20+, run:

```bash
git clone https://github.com/SimoneCerri/vite-boolfolio.git
cd vite-boolfolio
npm ci
npm run dev
```

## Where things are

| Path | Content |
| --- | --- |
| `src/pages/` | One component per route |
| `src/components/` | Project card, contact form, header and footer |
| `src/router.js` | Routes |

## Still to do

- Move the API address to an environment variable. It is now written in three components.
- Add pagination: the list shows only the first page of the API.
- Fix the GitHub and preview links on the project page, which do not read their address from the project.

---

Built by [Simone Cerri](https://github.com/SimoneCerri), full stack developer. See this project on [my portfolio](https://personal-portfolio-nine-phi-49.vercel.app/projects/vite-boolfolio).
