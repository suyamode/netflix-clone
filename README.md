 
```markdown
# Netflix Clone

A Netflix-inspired movie discovery page built with React and Vite. It displays a featured title and browsable movie and TV categories using data from The Movie Database (TMDB).

**Live demo:** [netflix-clone-demo-suyamode.vercel.app](https://netflix-clone-demo-suyamode.vercel.app/)

## Features

- Featured banner with a randomly selected title
- TMDB-powered rows for Trending, Netflix Originals, Top Rated, Action, Comedy, Horror, Romance, and Documentaries
- Responsive, Netflix-inspired layout
- Movie and TV artwork and metadata

> This is a front-end demonstration. It is not affiliated with or endorsed by Netflix, and it does not provide Netflix accounts or streaming playback.

## Built with

- React
- Vite
- Axios
- TMDB API
- Swiper
- Lucide React and React Icons

## Getting started

### Prerequisites

- Node.js
- npm
- A TMDB API key

### Installation

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/suyamode/netflix-clone.git
   cd netflix-clone
   npm install
   ```

2. Create a `.env.local` file in the project root and add your TMDB API key:

   ```env
   VITE_TMDB_API_KEY=your_tmdb_api_key
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

Vite will print the local URL in the terminal.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run Oxlint |

## Project structure

```text
src/
├── components/   # Header, banner, movie rows, cards, and footer
├── Data/         # Local movie data
├── Utility/      # TMDB API client and request URLs
└── assets/       # Images and other app assets
Resources/        # Design references and project resources
```

## TMDB attribution

This product uses the TMDB API but is not endorsed or certified by TMDB.

The TMDB API key is used by the browser app to request movie data. Do not put private credentials or other secrets in Vite environment variables prefixed with `VITE_`; those values are exposed to the client.

## License

This project is an educational/demo application. Netflix and TMDB names and marks belong to their respective owners.
```
