# AnExpressAPI

A minimal Express.js API serving a small dataset of startups. This repo provides two simple endpoints to retrieve all data or filter by a field and search term.

**Features**

- Lightweight Express server
- CORS enabled
- Two API routes: list all data, search by path parameters

**Prerequisites**

- Node.js v14 or newer
- npm

**Install**

```bash
npm install
```

**Run**

Start the server with the npm `start` script (defined in `package.json`) or directly with Node:

```bash
npm start
# or
node server.js
```

By default the server prints the listening port in the console. The router is mounted under `/api`.

**API Endpoints**

Base URL (local): `http://localhost:<PORT>/api`

- GET `/api/` — Returns the whole dataset.

  Example:

  ```bash
  curl http://localhost:3000/api/
  ```

- GET `/api/:field/:term` — Returns items where the given `field` matches `term` (path params). Example fields depend on the dataset in `data/data.js`.

  Example:

  ```bash
  curl http://localhost:3000/api/name/Acme
  ```

**Project Structure**

- `server.js` — Entry point; mounts the API router and starts the server.
- `routes/apiRoutes.js` — Defines the API routes (`/` and `/:field/:term`).
- `controllers/getAllData.js` — Controller returning all data.
- `controllers/getDataByPathParams.js` — Controller handling the `:field/:term` search.
- `data/data.js` — The dataset used by the API.
- `package.json` — Project metadata and `start` script.

**Notes**

- The API uses simple path-parameter filtering; validate `field` values against the dataset keys to avoid empty results.
- If you want to change the port, set the `PORT` environment variable before running.

**Contributing**

- Open an issue or submit a PR with improvements or additional endpoints.

**License**

- ISC (see `package.json`)
