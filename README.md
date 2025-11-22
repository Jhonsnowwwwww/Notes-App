# React + Vite

# NotesApp

A small notes application built with React and Vite. This project provides a minimal, fast front-end for creating, viewing and managing notes locally in the browser (no backend required). It's intended as a learning/demo project and a starter template for small apps.

## Features

- Create, edit and delete notes (UI provided in the app).
- Responsive layout that adapts to different screen sizes.
- Minimal, easy-to-read codebase using React + Vite.

## Quick start

Prerequisites:

- Node.js (v14+ recommended) and npm or yarn installed on your machine.

Install and run the development server:

```powershell
# install dependencies
npm install

# start dev server (Vite)
npm run dev
```

Open the URL printed by Vite (usually http://localhost:5173) in your browser.

Build for production:

```powershell
npm run build
npm run preview   # optional: preview production build locally
```

## Project structure

Top-level files and folders you will commonly interact with:

- `index.html` — Html entry used by Vite
- `src/` — React source files
	- `main.jsx` — app bootstrap and render
	- `App.jsx` — main application component and UI
	- `App.css`, `index.css` — global and app styles
	- `assets/` — static assets (icons, images)
- `public/` — static files copied to the build output
- `package.json` — scripts and dependencies

If you want to extend the app, most changes will happen under `src/`.

## Styling / Appearance tip (fix white background when notes overflow)

If you notice the page shows a white area when you add many notes (the app content grows past the black area), the quickest fix is to ensure the document root has a black background and the app container can grow with the page. Add/update the global CSS (e.g. `src/index.css` or `src/App.css`) with:

```css
html, body {
	height: 100%;
	margin: 0;
	background-color: #000; /* full page black */
	color: #fff;
}

#root {
	min-height: 100vh;
	background-color: #000;
}

.App {
	min-height: 100vh;
}
```

That ensures the black background covers the entire page even when content grows. If note cards themselves are white, change their background to a dark color (for example `.note { background-color: #111; color: #fff; }`).

## Development notes

- ESLint is configured in the project. Follow linting rules when changing code.
- This project uses Vite for dev server and build. The dev server provides fast HMR.

## Contributing

This is a small personal/demo project — contributions are welcome. Suggestions:

- Open issues for bugs or feature requests.
- Create pull requests with concise descriptions and tests where applicable.

## License

This repository does not include a license by default. Add a `LICENSE` file if you want to apply a specific license.

---

If you'd like, I can also add a short screenshots section, update the package.json scripts, or create a simple test. Tell me which and I'll do it next.
