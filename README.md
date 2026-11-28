# Pokémon Explorer

A web application for discovering Pokémon, exploring their characteristics, and viewing their stats through a clean, interactive interface.

Built with **React** and powered by the **PokéAPI**.

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Vite-Development-646CFF?logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/API-Pok%C3%A9API-red" />
</p>

<p align="center">
  <a href="PASTE_YOUR_NETLIFY_LINK_HERE">Live Demo</a>
  &nbsp;·&nbsp;
  <a href="https://pokeapi.co/">PokéAPI</a>
</p>

---

## About

Pokémon Explorer retrieves Pokémon data from a public API and presents it in a card-based interface. Each card provides visual information about a Pokémon, including its image, type, abilities, and statistics.

The project demonstrates API integration, React Hooks, reusable components, and responsive frontend development.

## Features

- Fetch and display Pokémon data from PokéAPI
- Pokémon artwork and information
- Types, abilities, and base statistics
- Reusable React components
- Dynamic rendering of API data
- Responsive interface

## Built With

- React
- JavaScript
- CSS3
- Vite
- PokéAPI

## API

Data is retrieved from:

`https://pokeapi.co/api/v2/pokemon?limit=124`

API documentation: [pokeapi.co](https://pokeapi.co/)

## Run Locally

```bash
git clone https://github.com/mg2658094-hub/pokemon-explorer.git
cd pokemon-explorer
npm install
npm run dev
```

To create a production build:

```bash
npm run build
```

## Project Structure

```text
pokemon-explorer/
├── public/
├── src/
│   ├── assets/
│   ├── App.jsx
│   ├── Pokemon.jsx
│   ├── PokemonCards.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

---

**Pokémon Explorer** — React application for exploring Pokémon data.
