# Pokémon Explorer

A React-based web application to explore Pokémon, discover their types, and view their abilities and base statistics through a responsive card-based interface.

<p align="center">
  <a href="https://pokemonmg.netlify.app/"><strong>Live Demo ↗</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Vite-Build_Tool-646CFF?logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/API-Pok%C3%A9API-red" alt="PokéAPI" />
</p>

---

## About

Pokémon Explorer fetches data from the PokéAPI and displays Pokémon information in an interactive interface. Users can explore Pokémon cards containing artwork, types, abilities, and stats.

The project focuses on React component architecture, API integration, dynamic rendering, and responsive UI development.

## Features

- Fetch Pokémon data from the PokéAPI
- Display Pokémon artwork and names
- Explore Pokémon types and abilities
- View Pokémon base statistics
- Dynamic rendering of API data
- Reusable React components
- Responsive design
- API integration using the Fetch API

## Tech Stack

| Technology | Description |
|---|---|
| React | Component-based user interface |
| JavaScript (ES6+) | Application logic |
| CSS3 | Styling and responsive layouts |
| Vite | Development server and build tool |
| PokéAPI | Pokémon data source |

## Project Structure

```text
pokemon-explorer/
│
├── public/
│   └── favicon.svg
│
├── src/
│   ├── assets/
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

## API Integration

This project uses the public PokéAPI to retrieve Pokémon data.

**Endpoint**

```http
https://pokeapi.co/api/v2/pokemon?limit=900
```

Each Pokémon's detailed information is retrieved from the API and rendered dynamically in the application.

API Documentation: [PokéAPI](https://pokeapi.co/)

## Getting Started

### Prerequisites

- Node.js
- npm
- Git

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/mg2658094-hub/pokemon-explorer.git
```

**2. Navigate to the project directory**

```bash
cd pokemon-explorer
```

**3. Install dependencies**

```bash
npm install
```

**4. Start the development server**

```bash
npm run dev
```

Open the local URL provided in your terminal to access the application.

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build the application for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint checks |

## Deployment

The application is deployed using **Netlify**.

**Live Application:**  
[https://pokemonmg.netlify.app/](https://pokemonmg.netlify.app/)

---

<p align="center">
  Developed with React · Powered by PokéAPI
</p>