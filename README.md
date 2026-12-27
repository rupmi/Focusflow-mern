# FocusFlow — MERN Smart Task Manager

FocusFlow is a lightweight task-management application built with the **MERN stack**: MongoDB, Express.js, React.js and Node.js. It helps users organize work, prioritize tasks, track progress and manage deadlines from a single dashboard.

> **Project status:** Core CRUD functionality and validation unit tests are included. Before submission, run the application against MongoDB, verify the complete browser workflows, add screenshots, and complete the Code0 activity log with genuine usage evidence.

## Features

- Create, view, edit and delete tasks.
- Set priorities: Low, Medium and High.
- Track statuses: Pending, In Progress and Completed.
- Search task titles and descriptions.
- Filter tasks by status and priority.
- Assign due dates and highlight overdue unfinished tasks.
- View total, pending, in-progress and completed task counts.
- Persist task records in MongoDB using Mongoose.
- Use a responsive, dark-themed React interface.
- Validate input on the server and return useful API errors.

## Technology stack

| Technology | Purpose |
|---|---|
| MongoDB | NoSQL database |
| Express.js | REST API and HTTP routing |
| React.js | Interactive frontend |
| Node.js | Backend JavaScript runtime |
| Mongoose | MongoDB object modelling |
| Vite | Frontend development server and build |
| CSS | Responsive interface styling |
| Node.js test runner | Backend validation unit tests |

## Application architecture

```text
React + Vite frontend
        | HTTP / JSON
        v
Express + Node.js API
Routes -> Controllers -> Validation -> Error handler
        | Mongoose
        v
     MongoDB
```

The React client sends requests to the Express API. Controllers validate input and use Mongoose models to read or modify MongoDB records. Centralized middleware formats errors.

## Project structure

```text
focusflow-mern/
├── client/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── api.js
│   │   ├── main.jsx
│   │   └── styles.css
│   ├── index.html
│   └── package.json
├── server/
│   ├── src/
│   │   ├── config/db.js
│   │   ├── controllers/taskController.js
│   │   ├── middleware/errorHandler.js
│   │   ├── models/Task.js
│   │   ├── routes/taskRoutes.js
│   │   ├── utils/validateTask.js
│   │   └── server.js
│   ├── test/validateTask.test.js
│   ├── .env.example
│   └── package.json
├── CODE0_ACTIVITY_LOG.md
└── README.md
```

## Prerequisites

- Node.js 18 or later recommended.
- npm.
- MongoDB Community Server running locally, or a MongoDB Atlas cluster.
- Visual Studio Code or another code editor.

## Installation and setup

### 1. Get the source code

```bash
git clone https://github.com/YOUR_USERNAME/focusflow-mern.git
cd focusflow-mern
```

Replace `YOUR_USERNAME` with your GitHub username. Alternatively, extract the project ZIP and open the extracted folder.

### 2. Configure and start the backend

```bash
cd server
npm install
```

Copy `.env.example` to `.env`.

macOS/Linux:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Set the values in `server/.env`:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/focusflow
CLIENT_ORIGIN=http://localhost:5173
```

For MongoDB Atlas, replace `MONGODB_URI` with your Atlas connection string. Keep credentials private; never commit `.env` to GitHub.

Start the backend:

```bash
npm run dev
```

The API runs at `http://localhost:5000`. Check the health endpoint at `http://localhost:5000/api/health`. Expected response:

```json
{"status":"ok"}
```

### 3. Configure and start the frontend

Open a second terminal from the project root:

```bash
cd client
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

The frontend uses `http://localhost:5000/api` by default. If your API runs elsewhere, create `client/.env`:

```env
VITE_API_URL=http://localhost:5000/api
```

Restart Vite after changing environment variables.

### 4. Run both parts

Keep the backend and frontend running in separate terminals:

| Terminal | Directory | Command |
|---|---|---|
| 1 | `server/` | `npm run dev` |
| 2 | `client/` | `npm run dev` |

Ensure MongoDB is running and the backend reports a successful database connection.

### 5. Production frontend build

```bash
cd client
npm run build
npm run preview
```

## API documentation

Base URL: `http://localhost:5000/api`

All request and response bodies use JSON.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/tasks` | Retrieve tasks |
| GET | `/tasks/:id` | Retrieve one task |
| POST | `/tasks` | Create a task |
| PATCH | `/tasks/:id` | Update a task |
| DELETE | `/tasks/:id` | Delete a task |
| GET | `/health` | Check API status |

### Query parameters

`GET /tasks` supports:

| Parameter | Description | Example |
|---|---|---|
| `q` | Search title and description | `?q=project` |
| `status` | Filter by status | `?status=Pending` |
| `priority` | Filter by priority | `?priority=High` |

Example: `GET /api/tasks?q=project&priority=High`

### Create a task

`POST /api/tasks`

```json
{
  "title": "Prepare project presentation",
  "description": "Create slides and rehearse the demo",
  "priority": "High",
  "status": "In Progress",
  "dueDate": "2027-01-15"
}
```

The title is required. Other fields are optional and receive defaults when omitted.

### Update a task

`PATCH /api/tasks/:id`

Send only the fields to change:

```json
{"status":"Completed"}
```

### Delete a task

`DELETE /api/tasks/:id`

Returns a confirmation message when the record is deleted.

### Error responses

Validation errors return HTTP `400`, invalid IDs return `400`, missing tasks return `404`, and unexpected server errors return `500`.

Example:

```json
{
  "message": "Validation failed",
  "errors": {"title": "Title is required"}
}
```

## Data model

| Field | Type | Rules / default |
|---|---|---|
| `title` | String | Required, trimmed, maximum 100 characters |
| `description` | String | Optional, maximum 1,000 characters |
| `priority` | String | Low, Medium or High; defaults to Medium |
| `status` | String | Pending, In Progress or Completed; defaults to Pending |
| `dueDate` | String or null | Optional `YYYY-MM-DD` date |
| `createdAt` | Date | Managed by Mongoose timestamps |
| `updatedAt` | Date | Managed by Mongoose timestamps |

## Validation and error handling

The backend validates incoming task data before database writes. It checks required titles, text lengths, supported priority and status values, and due-date format. Partial updates do not require a title when only another field is being changed.

The Express application also includes JSON parsing with a request-size limit, CORS configuration, invalid-route handling, centralized Mongoose error handling and generic responses for unexpected server errors.

## Testing

Run the backend validation tests:

```bash
cd server
npm install
npm test
```

The current unit test suite covers:

1. Valid task data.
2. Missing or blank titles.
3. Unsupported priority and status values.
4. Oversized descriptions.
5. Partial update validation.
6. Malformed due dates.

**Test scope:** These are unit tests for the reusable validation function. They do not replace API integration tests against MongoDB or end-to-end browser tests. Run the command in your own environment and record the actual result before submission.

### Manual workflow checklist

- [ ] Create a task with a title and description.
- [ ] Try each priority level.
- [ ] Edit and save a task.
- [ ] Move a task through all three statuses.
- [ ] Search by title and description.
- [ ] Filter by status and priority.
- [ ] Set a due date and verify overdue display.
- [ ] Delete a task.
- [ ] Refresh the page and confirm records persist in MongoDB.
- [ ] Stop MongoDB or the API and verify the UI displays an error.

## Screenshots and demo

Capture screenshots from your running application and add them to a `docs/` folder, for example:

```text
docs/
├── dashboard.png
├── create-task.png
└── task-filters.png
```

Embed them in this README:

```markdown
![FocusFlow dashboard](docs/dashboard.png)
![Create task form](docs/create-task.png)
![Task filters](docs/task-filters.png)
```

**Demo video:** Add your public demonstration URL here after recording and uploading a short walkthrough. Do not leave placeholder links or screenshots presented as real evidence.

## Code0 development activities

The assignment requires the Code0 extension in Visual Studio Code and documentation of 3–5 development activities. Use Code0 during your actual development and complete `CODE0_ACTIVITY_LOG.md`.

For each activity, record:

- The prompt or task given to Code0.
- The suggestion or code it generated.
- What you independently reviewed or tested.
- What you accepted, changed or rejected.
- The final outcome.

**Evidence note:** Do not claim Code0 was used unless you actually used it. The activity log is a template until completed with genuine development evidence.

## Known limitations and future improvements

Current limitations:

- No user authentication or account-based task ownership.
- No reminders, recurring tasks or notifications.
- No pagination for large task collections.
- No automated API integration or end-to-end test suite included.
- No production deployment configuration included.
- Due dates are date-only values; overdue display uses the browser's local date.

Potential improvements:

- Add JWT authentication and authorization.
- Add pagination and server-side sorting.
- Add integration tests with a dedicated test database.
- Add reminders and recurring tasks.
- Add deployment configuration and secure environment variables.
- Add accessibility checks and automated UI tests.

## License

This project is provided for learning and portfolio purposes. Add a license file if you intend to distribute it under specific terms.

𝐴𝑟𝑐ℎ𝑖𝑡𝑒𝑐𝑡𝑢𝑟𝑒:
          React Frontend
                 ↓
   Dashboard · Task Forms · Filters
                 ↓
      Express + Node.js API
                 ↓
 Routes · Controllers · Validation
          · Error Handling
                 ↓
         MongoDB Database
                 ↓
 Mongoose Task Model · Persistent Records
