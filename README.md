# 🎬 React Movie

A responsive movie discovery application built with React, Vite, and Tailwind CSS. Search for movies, explore popular titles, view detailed information, and discover movie trailers.

## ✨ Features

- **Movie Discovery:** Browse popular and trending movies.
- **Movie Search:** Search for movies with debounced input.
- **Movie Details:** View ratings, cast, budget, revenue, and more.
- **Trailer Integration:** Watch movie trailers through YouTube.
- **Trending Analytics:** Track popular searches using Appwrite.
- **Responsive Design:** Mobile-friendly interface.
- **Dynamic Routing:** Navigate between movie listings and detail pages.

## 🛠️ Tech Stack

- React
- Vite
- Tailwind CSS
- React Router DOM
- TMDB API
- Appwrite
- YouTube IFrame API
- JavaScript

## 📸 Screenshots

Screenshots coming soon.

## ⚙️ Getting Started

### Prerequisites

- Node.js 18+
- npm
- TMDB API key

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/bhavyakukreja18/react-movie.git
   cd react-movie
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the root directory:

   ```env
   VITE_MOVIE_API_KEY=your_tmdb_api_key
   VITE_APPWRITE_ENDPOINT=your_appwrite_endpoint
   VITE_APPWRITE_PROJECT_ID=your_project_id
   VITE_APPWRITE_DATABASE_ID=your_database_id
   VITE_APPWRITE_COLLECTION_ID=your_collection_id
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL displayed in your terminal.

## 📁 Project Structure

```text
src/
├── components/
├── hooks/
├── pages/
├── App.jsx
├── appwrite.js
├── index.css
└── main.jsx
```

## 📜 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Build the application |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview production build |

## 🙌 Credits

This project is based on the original work by [Sarfaraz Stark](https://github.com/sarfarazstark/react-movie).

Original repository: https://github.com/sarfarazstark/react-movie

Original author attribution is retained. Please refer to the original repository's license for usage and distribution terms.

---

Built with React ❤️