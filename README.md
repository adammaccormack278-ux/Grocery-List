# Grocery List PWA

A responsive, market-inspired grocery checklist built with SvelteKit and Svelte 5. Organize items by aisle, search the basket, and filter by shopping status. Your list is saved in browser `localStorage`, and the service worker caches the app shell for offline use.

## Run locally

Install dependencies with `npm install`, then start the development server with `npm run dev`. Create a production build with `npm run build`; `npm run preview` serves that build locally.

## Install and offline use

The web app manifest and 512 × 512 SVG icon are in `static/`. The service worker is registered automatically in production and caches the application shell. Install the app from your browser's install control while served over HTTPS (or localhost). List data is stored per browser and device; it is not synchronized to an account.

## Deploy with GitHub and Netlify

This repository is configured for static deployment. The `netlify.toml` file sets the build command to `npm run build` and the publish directory to `build`.

1. Push this project to a GitHub repository in your account.
2. In Netlify, choose **Add new site → Import an existing project**, authorize GitHub, and select the repository.
3. Keep the build settings from `netlify.toml` (`npm run build`, `build`) and deploy. Netlify will rebuild the site on future pushes.

The repository's Git remote is currently `https://github.com/adammaccormack278-ux/Grocery-List.git`.
