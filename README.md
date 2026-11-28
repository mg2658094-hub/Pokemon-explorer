# ⚡ Pokémon Explorer

<p align="center">
  <strong>Discover Pokémon. Explore their abilities. Know their stats.</strong>
</p>

<p align="center">
  A modern, responsive Pokémon discovery application built with React and powered by the PokéAPI.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Vite-Powered-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/API-Pok%C3%A9API-CC0000?style=for-the-badge" alt="PokéAPI" />
</p>

---

## Overview

**Pokémon Explorer** is a web application designed to make discovering Pokémon simple, interactive, and enjoyable.

It fetches Pokémon data from the PokéAPI and presents it through reusable cards featuring Pokémon artwork, types, abilities, and key statistics. Built with React, the project focuses on dynamic data rendering, component-based architecture, and a responsive user interface.

---

## ✨ Features

- **Dynamic Data Fetching** — Retrieve Pokémon data directly from the PokéAPI.
- **Pokémon Collection** — Explore a collection of Pokémon with their artwork and names.
- **Detailed Information** — View Pokémon types, abilities, and statistics.
- **Reusable Components** — Modular React components for clean and maintainable code.
- **Responsive Design** — Adaptable interface for different screen sizes.
- **React Hooks** — Manage component state and API-related side effects.
- **API Integration** — Fetch and render external data dynamically.

---

## 🛠️ Tech Stack

| Technology        | Role                                         |
| ----------------- | -------------------------------------------- |
| React             | Component-based UI development               |
| JavaScript (ES6+) | Application logic and data handling          |
| CSS3              | Styling and responsive layouts               |
| Vite              | Development environment and production build |
| PokéAPI           | Pokémon data and information                 |

---

## 🌐 Data Source

Pokémon data is provided by the public **PokéAPI**.

**API Endpoint**

```http
GET https://pokeapi.co/api/v2/pokemon?limit=124
```

The application uses the API to retrieve Pokémon information and display it dynamically in the interface.

[Explore the PokéAPI Documentation](https://pokeapi.co/)

---

## 📂 Project Structure

```text
pokemon-explorer/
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

---

## 🚀 Getting Started

Follow these steps to run the project on your local machine.

### Prerequisites

- [Node.js](https://nodejs.org/) installed
- npm (included with Node.js)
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

**5. Open the application**

Visit the local URL provided by Vite in your terminal, usually:

```text
http://localhost:5173
```

---

## 📜 Available Scripts

| Command           | Description                          |
| ----------------- | ------------------------------------ |
| `npm run dev`     | Start the local development server   |
| `npm run build`   | Generate the production build        |
| `npm run preview` | Preview the production build locally |
| `npm run lint`    | Check code quality using ESLint      |

---

## 🚢 Deployment

The application can be deployed as a static website using:

- **GitHub Pages**
- **Vercel**
- **Netlify**

The production build is generated using:

```bash
npm run build
```

The generated files are available in the `dist/` directory.

---

## 📚 Resources

- [PokéAPI](https://pokeapi.co/) — Pokémon data
- [React Documentation](https://react.dev/) — UI development
- [Vite Documentation](https://vite.dev/) — Development and build tooling

---

<p align="center">
  Made with ❤️ using React
</p>

<p align="center">
  <sub>Pokémon Explorer · A React project</sub>
</p>
