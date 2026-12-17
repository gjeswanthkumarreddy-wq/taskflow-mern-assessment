# TaskFlow – Personal Task Management App

A small MERN application for managing daily tasks. Users can create, view, edit, delete, complete, search, and filter tasks. Task data is stored in MongoDB.

## Features
- Create tasks with a required title and optional description
- View all tasks and filter by all, pending, or completed
- Search tasks by title or description
- Edit task details and mark tasks complete or pending
- Delete tasks
- Dashboard summary with total, pending, completed, and completion progress
- Server-side validation and error handling

## Technology stack
- MongoDB with Mongoose
- Node.js and Express.js REST API
- React 18 with Vite
- CSS and Lucide React icons

## Project structure
```text
.devcontainer/devcontainer.json
.github/workflows/ci.yml
client/
  src/
    services/taskService.js
    App.jsx
    App.css
    main.jsx
  index.html
  vite.config.js
server/
  config/db.js
  controllers/taskController.js
  middleware/errorMiddleware.js
  models/Task.js
  routes/taskRoutes.js
  tests/taskModel.test.js
  server.js
```

## Run in GitHub Codespaces (no Windows project folder needed)
1. Open this repository on GitHub.
2. Select **Code → Codespaces → Create codespace on main**.
3. The included dev-container setup installs the backend and frontend dependencies and recommends the required Code0 extension.
4. Create a MongoDB Atlas database (or use another reachable MongoDB instance). In the Codespaces terminal, create `server/.env` with:
   ```env
   PORT=5000
   MONGO_URI=your_private_mongodb_connection_string
   CLIENT_URL=http://localhost:5173
   ```
   Keep the real connection string private; never commit `.env`.
5. In one terminal:
   ```bash
   cd server
   npm run dev
   ```
6. In a second terminal:
   ```bash
   cd client
   npm run dev -- --host 0.0.0.0
   ```
7. Open the forwarded frontend port 5173. If the browser reports a CORS error, set `CLIENT_URL` in `server/.env` to the exact forwarded frontend URL shown by Codespaces, then restart the backend.

## Run locally (optional)
Requires Node.js 18+ and a reachable MongoDB instance. Install dependencies in `server` and `client`, configure `server/.env`, then run `npm run dev` in each folder. The frontend normally uses `http://localhost:5173` and the API uses port 5000.

## Environment variables
Backend (`server/.env`):
- `PORT` – API port (default `5000`)
- `MONGO_URI` – MongoDB connection string
- `CLIENT_URL` – allowed frontend origin (default `http://localhost:5173`)

Frontend (`client/.env`, optional):
- `VITE_API_URL` – API base URL (default `http://localhost:5000/api`)

Never commit real `.env` files or credentials.

## API endpoints
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | API health check |
| GET | `/api/tasks` | List tasks |
| POST | `/api/tasks` | Create a task |
| PUT | `/api/tasks/:id` | Update task fields |
| DELETE | `/api/tasks/:id` | Delete a task |

Task fields: `title` (required string), `description` (optional string), and `completed` (boolean).

## Tests and automated checks
Backend model validation tests:
```bash
cd server
npm test
```
Frontend production build:
```bash
cd client
npm run build
```
A GitHub Actions workflow runs both checks on pushes and pull requests to `main`. Check the **Actions** tab for the actual result. Also manually verify create, list, edit, complete, delete, search, and filter, and confirm data remains after refreshing. Do not report manual workflows as tested until they have actually been run.

## Screenshots / demo
Add screenshots captured from the running application before submission. Do not use mockups as proof of a working app.

## AI-assisted development (Code0)
The assessment requires 3–5 genuine Code0 activities. Record only activities you personally completed with the Code0 extension, including the actual prompt, what it suggested, what you independently checked, and the outcome. Do not claim AI-assisted activities that did not happen.

Suggested activity log:
1. Component development — actual prompt, suggestion, independent checks, outcome.
2. API integration — actual prompt, suggestion, independent checks, outcome.
3. Database integration — actual prompt, suggestion, independent checks, outcome.
4. Debugging/refactoring — actual prompt, suggestion, independent checks, outcome.
5. Testing — actual prompt, suggestion, independent checks, outcome.

## Current limitations
- Authentication and multi-user accounts are outside the scope of this small assessment app.
- A live MongoDB connection, full browser workflow verification, screenshots, and the genuine Code0 activity log must be completed before submission.
