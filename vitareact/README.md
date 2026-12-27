# Vita frontend

React app built with [Vite](https://vite.dev). Requires Node 20.19+ or 22.12+.

- `npm start` runs the dev server at http://localhost:3000
- `npm run build` writes the production build to `build/`
- `npm run preview` serves the production build locally

Configuration is read from `REACT_APP_*` variables in `.env` (see `src/Backend.js`).
Anything set there is included in the public browser bundle, so never put secrets in it.
