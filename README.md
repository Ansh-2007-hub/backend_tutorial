<div align="center">
  <img src=".github/assets/banner.png" alt="backend_tutorial banner" width="100%" />
</div>

<h1 align="center">backend_tutorial</h1>

<p align="center"><b>A small Node.js backend you can read end to end.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-Express%205-339933?logo=nodedotjs&logoColor=white" alt="Express 5" />
  <img src="https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Auth-bcrypt-8A2BE2" alt="bcrypt" />
  <img src="https://img.shields.io/badge/License-ISC-3DA639" alt="ISC" />
</p>

<p align="center">
  <a href="#api">API</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#project-structure">Structure</a> ·
  <a href="#notes">Notes</a>
</p>

---

The code from a backend tutorial, kept deliberately small. Each layer sits in its own file, so you can follow one request from route to controller to model.

Users with hashed passwords, posts with full CRUD, MongoDB and Express 5.

## At a glance

| | |
|---|---|
| **Type** | Learning backend |
| **Stack** | Node.js, Express 5, MongoDB, Mongoose, bcrypt |
| **Size** | 7 source files |
| **Auth** | Password hashing only. No tokens |

## Layers

| Layer | Files |
|---|---|
| Entry | `backend/src/index.js` — loads `.env`, connects to MongoDB, starts the server |
| App | `backend/src/app.js` — Express app, JSON body parser, routes |
| Routes | `backend/src/routes/user.routes.js`, `post.route.js` |
| Controllers | `backend/src/controllers/user.controller.js`, `post.controller.js` |
| Models | `backend/src/models/user.model.js`, `post.model.js` |
| Config | `backend/src/config/database.js`, `constants.js` |

## API

| Method | Route | Body | Purpose |
|---|---|---|---|
| `POST` | `/api/v1/users/register` | `{ username, email, password }` | Create an account |
| `POST` | `/api/v1/users/login` | `{ email, password }` | Log in |
| `POST` | `/api/v1/users/logout` | — | Log out |
| `POST` | `/api/v1/posts/create` | `{ title, content }` | Create a post |
| `GET` | `/api/v1/posts/getposts` | — | List posts |
| `PATCH` | `/api/v1/posts/updatepost/:id` | any post field | Update a post |
| `DELETE` | `/api/v1/posts/deletepost/:id` | — | Delete a post |

Passwords are hashed with `bcrypt`. Tokens are not implemented. This is a learning project, not a production auth system.

## Quick start

```bash
npm install
cp .env.example .env       # set MONGODB_URI
npm run dev                # nodemon, restarts on change
npm start                  # plain node
```

The server listens on `PORT`, or `8000`. Keep `.env` at the repo root: it is read from the folder you run the command in.

## Configuration

| Variable | Example |
|---|---|
| `MONGODB_URI` | `mongodb+srv://user:pass@cluster.mongodb.net/backend_tutorial` |
| `PORT` | `8000` |

Never commit `.env`. It is ignored by Git.

## Project structure

```text
.
├── backend/
│   └── src/
│       ├── app.js
│       ├── index.js
│       ├── config/
│       ├── controllers/
│       ├── models/
│       └── routes/
├── package.json
└── README.md
```

## Notes

- `node_modules/` and `.env` are ignored. Install and create your own `.env` after a clone.
- The name `backend_tutorial` is kept so old links keep working.
- Good next steps: validation with `zod`, a real token flow, and tests with `node:test`.

## License

ISC
