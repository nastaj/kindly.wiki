# How It Works

```
Browser: React client (port 5173)
  |
  |-- axios --> Kindly server: Express (port 4000) --> MongoDB Atlas (kindly database)
  |
  |-- axios --> Open Library API
```

- The **client** is a React app built with Vite. React Router gives each page its own address, and Axios sends every request.
- The **server** is an Express app. Its routes are in `server/routes/bookRoutes.js` and are mounted at `/api/books`.
- **Mongoose** defines what a book looks like in `server/models/Book.js` and checks the data before it's saved.
- **Open Library** is called straight from the browser, so the server doesn't need a route for it.

## Pages

| Address | Page |
|---|---|
| `/` | Home |
| `/shelf` | Shelf |
| `/add` | Add book |
| `/books/:id` | Book details |
| `/edit/:id` | Edit book |
| `/stats` | Stats |

## REST API

| Method | Path | What it does | Success |
|---|---|---|---|
| GET | `/api/books` | Gets all books, newest first | 200 |
| GET | `/api/books/:id` | Gets one book | 200 |
| POST | `/api/books` | Adds a book | 201 |
| PUT | `/api/books/:id` | Edits a book or changes its shelf | 200 |
| DELETE | `/api/books/:id` | Removes a book | 200 |

Errors come back as JSON with a `message`: 400 for an invalid id or data that breaks the rules below, 404 when the book doesn't exist, and 500 when something goes wrong on the server.

## A book

| Field | Type | Rules |
|---|---|---|
| `title` | String | Required |
| `author` | String | Required |
| `cover` | String | Image link from Open Library |
| `pages` | Number | At least 1 |
| `minutes` | Number | At least 1, for audiobooks |
| `format` | String | `print`, `ebook` or `audiobook`. Defaults to `print`. |
| `status` | String | `want-to-read`, `reading` or `finished`. Defaults to `want-to-read`. |
| `rating` | Number | 1 to 5 |
| `description` | String | Optional |
| `genres` | List of strings | Optional |
| `tags` | List of strings | Optional |

MongoDB adds an `_id` to every book, and Mongoose timestamps add `createdAt` and `updatedAt`.

## Keeping the password safe

The Atlas connection string is kept in `server/.env` and read with dotenv. That file is gitignored, so the repository only contains `server/.env.example` with a placeholder.
