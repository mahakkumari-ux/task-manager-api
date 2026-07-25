# Task Manager API

A REST API for managing personal tasks, with JWT-based authentication.
Built with Node.js and Express.

## Features

- User registration and login (JWT auth, hashed passwords with bcrypt)
- Full CRUD for tasks (create, read, update, delete)
- Each user only sees their own tasks
- Filter tasks by completion status or priority
- Input validation and consistent JSON error responses
- Automated test suite (Jest + Supertest)

## Tech Stack

- Node.js, Express
- JWT (`jsonwebtoken`) for authentication
- `bcryptjs` for password hashing
- File-based JSON storage (no external database required — easy to run anywhere)
- Jest + Supertest for testing

## Getting Started

```bash
# 1. Clone the repo
git clone https://github.com/<your-username>/task-manager-api.git
cd task-manager-api

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env
# then edit .env and set a real JWT_SECRET

# 4. Run the server
npm start
# or, for auto-restart during development:
npm run dev
```

The server runs on `http://localhost:3000` by default.

## Running Tests

```bash
npm test
```

## API Reference

### Auth

| Method | Endpoint             | Description         | Auth required |
|--------|-----------------------|----------------------|----------------|
| POST   | `/api/auth/register`  | Create a new account | No             |
| POST   | `/api/auth/login`     | Log in, get a token  | No             |

**Register**
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Mahak","email":"mahak@example.com","password":"password123"}'
```

**Login**
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"mahak@example.com","password":"password123"}'
```

Both return a JSON response with a `token` — send this as
`Authorization: Bearer <token>` on all task requests below.

### Tasks

| Method | Endpoint          | Description                          |
|--------|-------------------|----------------------------------------|
| GET    | `/api/tasks`      | List your tasks (supports filters)     |
| GET    | `/api/tasks/:id`  | Get a single task                      |
| POST   | `/api/tasks`      | Create a task                          |
| PATCH  | `/api/tasks/:id`  | Update a task                          |
| DELETE | `/api/tasks/:id`  | Delete a task                          |

**Create a task**
```bash
curl -X POST http://localhost:3000/api/tasks \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"title":"Finish onboarding","priority":"high"}'
```

**List tasks, optionally filtered**
```bash
curl "http://localhost:3000/api/tasks?completed=false&priority=high" \
  -H "Authorization: Bearer <token>"
```

**Mark a task complete**
```bash
curl -X PATCH http://localhost:3000/api/tasks/1 \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"completed":true}'
```

## Project Structure

```
task-manager-api/
├── src/
│   ├── app.js            # Express app + route wiring
│   ├── server.js         # Entry point
│   ├── middleware/
│   │   └── auth.js       # JWT verification middleware
│   ├── models/
│   │   └── db.js         # File-based JSON storage layer
│   ├── routes/
│   │   ├── auth.js       # Register / login endpoints
│   │   └── tasks.js      # Task CRUD endpoints
│   └── data/              # JSON "database" files (gitignored)
├── tests/
│   └── api.test.js       # Auth + task test suite
├── .env.example
└── README.md
```

## Possible Next Steps

- Swap the JSON file storage for PostgreSQL/MongoDB
- Add pagination on `GET /api/tasks`
- Add rate limiting on auth routes
- Deploy to Render/Railway and add the live URL here

## License

MIT
