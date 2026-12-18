# 🎬 Netflix Clone

A modern, Netflix-inspired movie discovery experience built with **React** and **Vite**. Explore trending movies, discover TV shows, and browse curated entertainment categories powered by the **TMDB API**.

<p align="center">
  <a href="https://netflix-clone-demo-suyamode.vercel.app/">
    <img src="https://img.shields.io/badge/🚀_Live_Demo-Visit_Website-E50914?style=for-the-badge" alt="Live Demo"/>
  </a>
</p>

<p align="center">
  <a href="https://netflix-clone-demo-suyamode.vercel.app/">🌐 Open the Live Website</a>
</p>

---

## ✨ Features

- 🎥 **Featured Banner** — Discover a randomly selected featured title.
- 🔥 **Trending Movies** — Explore currently trending entertainment.
- 📺 **Multiple Categories** — Browse Netflix Originals, Top Rated, Action, Comedy, Horror, Romance, and Documentaries.
- 🖼️ **Rich Visuals** — Movie and TV posters, artwork, and metadata.
- 📱 **Responsive Design** — Netflix-inspired interface for different screen sizes.
- ⚡ **Dynamic Content** — Movie and TV data retrieved through the TMDB API.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React | Component-based user interface |
| Vite | Development server and build tooling |
| Axios | HTTP requests |
| TMDB API | Movie and TV show data |
| Swiper | Interactive content sliders |
| Lucide React | Interface icons |
| React Icons | Additional icon library |

## 🚀 Getting Started

Follow these steps to run the project locally.

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- npm
- A TMDB API key

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/suyamode/netflix-clone.git
cd netflix-clone
```

**2. Install dependencies**

```bash
npm install
```

**3. Configure your environment variables**

Create a `.env.local` file in the project root:

```env
VITE_TMDB_API_KEY=your_tmdb_api_key
```

**4. Start the development server**

```bash
npm run dev
```

Vite will provide a local URL in your terminal.

## 📜 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Generate a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run Oxlint |

## 📁 Project Structure

```text
src/
├── components/   # Header, banner, movie rows, cards, and footer
├── Data/         # Local movie data
├── Utility/      # TMDB API client and request URLs
└── assets/       # Images and application assets

Resources/        # Design references and project resources
```

## 🎞️ API Attribution

This project uses the [TMDB API](https://www.themoviedb.org/documentation/api) to retrieve movie and television data.

This product uses the TMDB API but is not endorsed or certified by TMDB.

**Environment variable security:** Vite exposes variables prefixed with `VITE_` to the browser. Never store private credentials or server-side secrets in these variables.

## ⚖️ Disclaimer

This is an independent educational and portfolio project inspired by Netflix's interface. It is not affiliated with, endorsed by, or sponsored by Netflix. It does not provide Netflix accounts or streaming playback.

Netflix and TMDB names and trademarks belong to their respective owners.

---

<p align="center">
  Built with ❤️ using React, Vite, and TMDB.
</p>
