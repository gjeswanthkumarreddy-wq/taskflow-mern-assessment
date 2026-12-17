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

## Requirements
- Node.js 18 or newer
- npm
- MongoDB Community Server running locally, or a MongoDB connection URI

## Setup
1. Clone this repository.
2. Install backend dependencies:
   ```bash
   cd server
   npm install
   ```
3. Copy `.env.example` to `.env` inside the `server` folder and configure `MONGO_URI`.
4. Start the backend:
   ```bash
   npm run dev
   ```
5. Open a second terminal from the project root, install frontend dependencies, and start Vite:
   ```bash
   cd client
   npm install
   npm run dev
   ```
6. Open the local URL printed by Vite (normally `http://localhost:5173`). The API uses port 5000 by default.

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

## Tests and manual verification
Run the backend model validation tests:
```bash
cd server
npm test
```
These tests cover required titles, trimming whitespace, the default pending state, and field length limits. Also verify the complete browser workflow locally: create, list, edit, complete, delete, search, and filter tasks. Confirm created data remains after refreshing the page. Do not report manual workflows as tested until you have run them.

## Screenshots / demo
Add screenshots captured from your running local application here before submission.

## AI-assisted development (Code0)
Use the Code0 VS Code extension as required by the assessment. Fill this section with 3–5 activities you actually performed with Code0. Keep your real prompts, what Code0 suggested, what you independently checked, and the outcome. Do not claim work you did not perform.

Suggested activity log format:
1. **Component development** — Prompt: [actual prompt]. Code0 suggestion: [summary]. Independent verification: [checks]. Outcome: [actual result].
2. **API integration** — Prompt: [actual prompt]. Code0 suggestion: [summary]. Independent verification: [checks]. Outcome: [actual result].
3. **Database integration** — Prompt: [actual prompt]. Code0 suggestion: [summary]. Independent verification: [checks]. Outcome: [actual result].
4. **Debugging/refactoring** — Prompt: [actual prompt]. Code0 suggestion: [summary]. Independent verification: [checks]. Outcome: [actual result].
5. **Testing** — Prompt: [actual prompt]. Code0 suggestion: [summary]. Independent verification: [checks]. Outcome: [actual result].

## Current limitations
- Authentication and multi-user accounts are outside the scope of this small assessment app.
- Screenshots and the Code0 activity log need to be completed from the actual local development session.
