# backend_tutorial

**A small, readable Node.js backend: users with passwords, posts with full CRUD, MongoDB and Express 5.**

This repo is the code from a backend tutorial. It is deliberately small. Each layer is in its own file, so you can follow one request from the route to the controller to the model.

---

## What it has

| Layer | Files |
|---|---|
| Entry | `backend/src/index.js` — loads `.env`, connects to MongoDB, starts the server |
| App | `backend/src/app.js` — Express app, JSON body parser, routes |
| Routes | `backend/src/routes/user.routes.js`, `post.route.js` |
| Controllers | `backend/src/controllers/user.controller.js`, `post.controller.js` |
| Models | `backend/src/models/user.model.js`, `post.model.js` (Mongoose) |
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

Passwords are hashed with `bcrypt`. Tokens are not implemented — this is a learning project, not a production auth system.

## Run locally

```bash
npm install
cp .env.example .env       # set MONGODB_URI
npm run dev                # nodemon, restarts on change
npm start                  # plain node
```

The server listens on `PORT` or `8000`. The `.env` file is read from the folder you run the command in, so keep it at the repo root.

### Environment

| Variable | Example |
|---|---|
| `MONGODB_URI` | `mongodb+srv://user:pass@cluster.mongodb.net/backend_tutorial` |
| `PORT` | `8000` |

## Project layout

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
