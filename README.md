# Movie Recommender

A full-stack web app that recommends movies based on the ones you favorite. It uses **semantic search**: every movie's plot is stored as a 384-number embedding, and MongoDB Atlas Vector Search finds movies whose plots are closest in meaning to the ones you like.

**Live site:** https://movie-recommender-d2xa.onrender.com (if the service has been idle, the first request can be slow)
**Source:** https://github.com/NosamRed/Movie-Recommender

## Features

- **Login** with a username and password stored in MongoDB.
- **Browse all movies** on a paged grid, ordered by release year.
- **Search by title** as you type. Matching is partial and case-insensitive, so `cas` finds *Casper*.
- **Movie details** page showing everything stored for a movie (plot, cast, directors, awards, IMDb, Rotten Tomatoes, and more) except the embedding.
- **Favorites:** click the star on any movie card to favorite it (it turns yellow); click again to remove it. A **Favorite Movies** page lists them all.
- **Recommended For You** on the home page, computed from your favorites with vector search.
- **Added Movies:** add your own movies through a form that mirrors the details page. Any field left blank is saved as `N/A`. Your added movies appear on the **Added Movies** page and are embedded automatically so they can be recommended too.

## How recommendations work

1. **Embeddings.** Each movie's `plot` is converted to a vector with a model on HuggingFace and stored in the `plot_embedding_hf` field.
2. **Taste vector.** Whenever you favorite or unfavorite a movie, the server averages the embeddings of all your favorites into a single vector.
3. **Vector search.** That vector is used in an Atlas `$vectorSearch` query against the `Recommendations` index. Movies you have already favorited are excluded, and the top 10 are kept.
4. **Saved on your profile.** The resulting movie ids are stored in your user document's `recommendedMovies` field, and the home page displays them.
5. **Movies you add** get their plot embedded through the Hugging Face Inference API (in the background, with retries) using the same model, so they behave like the rest of the dataset.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML, CSS, vanilla JavaScript |
| Backend | Node.js (ES modules), Express 5, CORS |
| Database | MongoDB Atlas with Mongoose 9 and the native driver, Atlas Vector Search |
| Embeddings | `all-MiniLM-L6-v2` via Python `sentence-transformers` (one-time batch) and the Hugging Face Inference API (movies added later) |
| Hosting | Render |

## Project structure

```
.
├── server.js                  Express server and REST API
├── models.js                  Database connection, schemas, favorites, recommendations, added movies
├── embeddings.js              Hugging Face client that embeds text with all-MiniLM-L6-v2
├── mEmbed.py                  One-time Python script that generated the plot embeddings
├── package.json
├── package-lock.json
├── index.HTML                 Home page: movie preview and "Recommended For You"
├── login.html                 Login page
├── allMovies.html / .js / .css       Paged, searchable list of every movie
├── movie.html / .js / .css           Movie details page
├── favoriteMovies.html / .js         The current user's favorite movies
├── addedMovies.html / .js / .css     Movies the current user has added
├── movieAdder.html / .js / .css      Form for adding a movie
├── favorites.js               Shared: star button, favorites loading, HTML-escaping helpers
├── mrScript.js                Home and login page logic (login state, movie list, recommendations)
└── mrStyle.css                Shared site styles
```

## Getting started

### Prerequisites

- **Node.js 20 or newer** and npm
- A **MongoDB Atlas** cluster with the `sample_mflix` sample dataset loaded
- A database named `Users` with a collection `uInfo` containing at least one user (there is no sign-up page; see [Database layout](#database-layout))
- An Atlas **Vector Search index** on `sample_mflix.movies` (see below)
- *(Optional)* A [Hugging Face access token](https://huggingface.co/settings/tokens) with the **Inference Providers** permission, needed only to embed movies that users add
- *(Optional)* Python 3 with `pymongo` and `sentence-transformers`, needed only to (re)generate the embeddings

### Installation

```bash
git clone https://github.com/NosamRed/Movie-Recommender.git
cd Movie-Recommender
npm install
```

### Configuration

Create a file named `.env` in the project root (do not commit it):

```
MDB_USER=your_atlas_username
MDB_PASS=your_atlas_password
MDB_CLUSTER=your-cluster.xxxxx.mongodb.net
MDB_NAME1=Users
MDB_NAME2=sample_mflix
PORT=3000
HF_TOKEN=hf_your_token_here
```

| Variable | Required | Description |
| --- | --- | --- |
| `MDB_USER`, `MDB_PASS` | Yes | Atlas database user credentials |
| `MDB_CLUSTER` | Yes | Cluster host only, without `mongodb+srv://` |
| `MDB_NAME1` | No | Database holding users (default `Users`) |
| `MDB_NAME2` | No | Database holding movies (default `sample_mflix`) |
| `PORT` | No | Server port (default `3000`) |
| `HF_TOKEN` | No | Hugging Face token. Without it, added movies are still saved but are not embedded, so they will not appear in recommendations |

### Atlas Vector Search index

Create a Vector Search index named **`Recommendations`** on the `sample_mflix.movies` collection:

```json
{
  "fields": [
    {
      "type": "vector",
      "path": "plot_embedding_hf",
      "numDimensions": 384,
      "similarity": "cosine"
    }
  ]
}
```

### Run

```bash
npm start
```

Open http://localhost:3000. When the site is opened from `localhost`, the scripts call the local server; from any other host they call the deployed Render URL. If you host the backend somewhere else, change the `API_BASE` constant at the top of `mrScript.js`, `allMovies.js`, `movie.js`, `favoriteMovies.js`, `addedMovies.js`, `movieAdder.js`, and `FAVORITES_API_BASE` in `favorites.js`.

### Generating the embeddings (one-time)

`mEmbed.py` embeds each movie's `plot` and writes it to `plot_embedding_hf`.

```bash
pip install pymongo sentence-transformers
```

Provide your connection string through the `MONGODB_URI` variable in the script. The embedding loop is commented out by default; uncomment it to embed the whole collection. The script ends with a sample vector search, so set its `index` to `Recommendations` to match your index.

## Usage

1. **Log in** from the top-right of the home page.
2. **Browse** with **Show All Movies**, and use the search box to filter by title.
3. **Click a movie** to open its details page.
4. **Click the star** on cards to favorite movies. Your **Recommended For You** list on the home page updates from your favorites.
5. Open **Favorite Movies** in the top bar to see everything you have favorited.
6. Open **Added Movies**, then **+ Add a Movie**, to add your own movie. Only the title is required; blank fields are saved as `N/A`.

## API reference

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/movies` | Compact movie list (`fields`, `limit` query params) |
| GET | `/api/movies/paged` | Paged movies; `page`, `size`, and optional `search` (title) |
| GET | `/api/movie/:id` | Full details for one movie, without the embedding |
| POST | `/api/login` | Log in with `{ username, password }` |
| GET | `/api/favorites/:username` | Ids of the user's favorite movies |
| GET | `/api/favorites/:username/movies` | Favorite movies with title, year, and poster |
| POST | `/api/favorites/toggle` | Add or remove a favorite with `{ username, movieId }` |
| GET | `/api/recommendations/:username` | The user's saved recommendations |
| POST | `/api/recommendations/:username/refresh` | Recompute the user's recommendations |
| POST | `/api/added-movies` | Add a movie with `{ username, movie }` |
| GET | `/api/added-movies/:username` | Movies the user has added |

## Database layout

**`Users.uInfo`** (one document per user)

```json
{
  "username": "demo",
  "password": "demo-password",
  "favoriteMovies": [],
  "recommendedMovies": []
}
```

**`sample_mflix.movies`** is the standard sample dataset plus:

- `plot_embedding_hf`: 384-number plot embedding
- `addedBy` and `addedAt`: set only on movies added through the app

## Known limitations and future work

- Authentication is basic: passwords are stored in plain text, there is no sign-up page, and the server trusts the username sent by the browser. Hashed passwords and real sessions would be the first improvement.
- Added movies cannot be edited or deleted yet.
- Recommendations are based on plot similarity only; genres, cast, and ratings are not used.

## Author

**[Your Name]** ([@NosamRed](https://github.com/NosamRed)) — project for [course name].

## License

ISC, as declared in `package.json`.

## Acknowledgments

- Movie data from the MongoDB Atlas [`sample_mflix`](https://www.mongodb.com/docs/atlas/sample-data/sample-mflix/) sample dataset
- Embedding model [`sentence-transformers/all-MiniLM-L6-v2`](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- README structure based on [Make a README](https://www.makeareadme.com/)
