# Edutech Website

A modern educational web application built with React, Vite, Tailwind CSS, and React Router.

The site provides an online learning experience with dedicated pages for courses, study materials, school programs, shopping, cart checkout, and community features.

## Features

- Fully client-side React application with `react-router-dom` routing
- Responsive page layouts for Home, About, Contact, School, Material, Shop, Course Detail, Cart Checkout, and Garden of Ideas
- Reusable component structure with sections for testimonials, banners, course cards, material cards, FAQ, and newsletter subscription
- Integrates Font Awesome icons and React Icons for modern UI elements
- Tailwind CSS styling with a Vite development workflow
- Lightweight and fast, optimized for local development with HMR

## Installation

```bash
npm install
```

## Running Locally

```bash
npm run dev
```

Open the URL shown in the terminal, typically `http://localhost:5173/`.

## Build for Production

```bash
npm run build
```

## Project Structure

- `src/`
  - `App.jsx` – main application shell with routes
  - `main.jsx` – React DOM entry point
  - `components/` – reusable UI components grouped by page or feature
  - `pages/` – page-level route components
- `public/` – static route pages and assets
- `package.json` – dependencies and project scripts
- `tailwind.config.js`, `postcss.config.js` – Tailwind CSS setup
- `vite.config.js` – Vite configuration

## Dependencies

- `react`
- `react-dom`
- `react-router-dom`
- `@fortawesome/fontawesome-free`
- `react-icons`
- `tailwindcss`
- `vite`

## GitHub Repository

This repository is configured to push to `https://github.com/uditgoyal12/edutech-website.git`.

## License

MIT License
