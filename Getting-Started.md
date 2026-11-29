# Getting Started

## What you need

- Node.js 22 or newer, which comes with npm
- A MongoDB Atlas account (the free cluster is enough)
- Internet access, for Atlas and Open Library

## 1. Get the code

```
git clone https://github.com/nastaj/kindly.git
cd kindly
```

The repository has two folders: `client` holds the React app and `server` holds the Express API.

## 2. Set up MongoDB Atlas

1. Create a cluster in Atlas.
2. Add a database user with a username and password.
3. Add your IP address to the Network Access list. Kindly cannot connect from an address that is not on the list.
4. Click **Connect** on your cluster, choose **Drivers**, and copy the connection string.

You don't need to create a database or collection yourself. Kindly uses a database called `kindly`, and MongoDB creates it, along with a `books` collection, when you add your first book.

## 3. Configure the server

```
cd server
cp .env.example .env
```

Open `server/.env` and replace the placeholder with your connection string:

```
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>/kindly
```

Atlas gives you a string that ends in `.mongodb.net/?` followed by some options. Put your password in place of `<db_password>`, and type `kindly` straight after `.mongodb.net/` so the data goes into the right database.

`.env` is listed in `.gitignore`, so your password never ends up on GitHub.

## 4. Start the server

```
npm install
npm run dev
```

When it works, the terminal shows:

```
Connected to MongoDB Atlas
Server listening on http://localhost:4000
```

Leave this terminal open. `npm run dev` runs `node --watch`, so the server restarts by itself whenever a server file changes.

## 5. Start the client

Open a second terminal in the `kindly` folder:

```
cd client
npm install
npm run dev
```

Then open http://localhost:5173 in your browser.

## Troubleshooting

| What you see | What to check |
|---|---|
| `Could not connect to MongoDB` in the server terminal | The connection string in `server/.env`, your Atlas password, and that your IP address is on the Network Access list |
| "Could not load your books" (or your shelves or stats) in the app | That the server terminal is still running on port 4000 |
| "Could not reach Open Library" | Your internet connection. Open Library can be slow, so try again. |
| "No match on Open Library" | The spelling of the title and author |
