# Pokémon Explorer

A responsive Pokémon exploration web application built with React that fetches Pokémon data from the PokéAPI and displays it through interactive Pokémon cards.

## Overview

Pokémon Explorer is a frontend application that allows users to explore Pokémon and view their information, including images, names, types, abilities, and statistics. The application fetches data dynamically from the PokéAPI and displays it using reusable React components.

## Features

- Fetch Pokémon data dynamically from the PokéAPI
- Display Pokémon images and names
- Show Pokémon types and abilities
- Display Pokémon statistics and details
- Dynamic data rendering using React
- Reusable Pokémon card components
- Responsive user interface
- API integration using the Fetch API
- React Hooks for state management and side effects

## Tech Stack

| Technology | Purpose |
|---|---|
| React | Building the user interface |
| JavaScript (ES6+) | Application logic |
| CSS3 | Styling and responsive design |
| Vite | Development server and build tool |
| PokéAPI | Pokémon data source |

## API

This project uses the public PokéAPI to retrieve Pokémon information.

**Endpoint:**

```text
https://pokeapi.co/api/v2/pokemon?limit=124
```

API Documentation: [PokéAPI](https://pokeapi.co/)

## Project Structure

```text
pokemon-project/
│
├── public/
│   └── favicon.svg
│
├── src/
│   ├── assets/
│   │   ├── react.svg
│   │   └── vite.svg
│   │
│   ├── App.jsx
│   ├── Pokemon.jsx
│   ├── PokemonCards.jsx
│   ├── index.css
│   └── main.jsx
│
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── README.md
└── vite.config.js
```

## Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/pokemon-project.git
```

### 2. Navigate to the project folder

```bash
cd pokemon-project
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

Open the local URL displayed in your terminal to view the application.

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build the application for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Deployment

This frontend application can be deployed using:

- [Netlify](https://www.netlify.com/)
- [Vercel](https://vercel.com/)

## Acknowledgements

- [PokéAPI](https://pokeapi.co/) — Pokémon data API
- [React](https://react.dev/) — UI library
- [Vite](https://vite.dev/) — Frontend development and build tool

---

**Built with React and PokéAPI.**
