# python-mini-project

A small movie recommender: type a movie you like and get five similar movies, with their posters.

> The code is on the [`master`](https://github.com/MallankG/python-mini-project/tree/master) branch. This `main` branch only holds the README and the license.

## How it works

1. `backend/recommend.py` reads the TMDB 5000 movies and credits CSV files (in `backend/data/`).
2. For each movie it builds one "tags" text from the plot overview, genres, keywords, top 3 cast members and the director.
3. It turns every tags text into word counts (scikit-learn `CountVectorizer`, top 5,000 words, English stop words removed) and compares movies with cosine similarity (a score of how alike two lists of numbers are).
4. `backend/main.py` is a small Flask API. `GET /?movie=<title>` returns the closest movies (the first one is the movie itself) with poster links from the TMDB API.
5. `frontend/` is a React + Vite + Tailwind page with a search box that calls the API at `http://localhost:5000` and shows the posters in a grid.

## Stack

Python, pandas, scikit-learn, Flask, flask-cors, requests, React, Vite, Tailwind CSS.

## Run it

```sh
git checkout master

# backend
cd backend
pip install flask flask-cors pandas scikit-learn requests
flask --app main run        # serves on http://localhost:5000

# frontend (in a second terminal)
cd frontend
npm install
npm run dev
```

Known gaps in the current code:

- `main.py` loads `movie_list.pkl`, which is not in the repo, and `recommend.py` does not save it yet. Save the `new` table and the `similarity` matrix with `pickle` first.
- `main.py` loads `movie_list.pkl` twice, once as the movie list and once as the similarity matrix. The second one should be a separate similarity file.
- The TMDB API key should be read from an environment variable rather than kept in the code.

## Why

I wanted to learn how recommendation systems work by building the simplest useful one end to end: data cleaning, a similarity model, an API and a web page.

## What I learned

- Turning messy JSON-in-CSV columns (genres, cast, crew) into clean tokens with `ast.literal_eval`.
- Content-based recommendation with a bag-of-words model and cosine similarity.
- Serving a Python model through a small Flask API with CORS so a separate frontend can call it.
- Building a quick React + Vite + Tailwind frontend that calls a local API.

## License

MIT License with Claude Restriction. See [LICENSE](LICENSE).
