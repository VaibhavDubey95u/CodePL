# CodePL

Full-stack coding practice platform featuring problem browsing, an in-browser Monaco code editor, code execution and submission tracking, AI-assisted doubt solving, video editorials, and an admin management panel.

## Features

- **Authentication & Role-Based Access:** User registration, login, logout, session validation, and profile deletion using JWT cookies, `bcrypt`, and Redis, with separate admin-protected routes.
- **Coding Workspace:** Interactive problem pages powered by `@monaco-editor/react` with code run, submission endpoints, and submission history tracking.
- **AI Doubt Solver:** Integrated chat endpoint (`/ai/chat`) powered by Google Gemini (`@google/genai`) to help users resolve coding doubts.
- **Video Editorials:** Admin upload signature generation, metadata persistence, and deletion for solution videos backed by Cloudinary.
- **Admin Dashboard:** Dedicated admin views to create, update, and delete coding problems, manage solution videos, and register new admins.

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** (`frontend/`) | React 19, Vite 6, Tailwind CSS v4, DaisyUI v5, Redux Toolkit, React Router v7, Monaco Editor, React Hook Form, Zod, Axios, Lucide React |
| **Backend** (`backend/`) | Node.js, Express 5, Mongoose, Redis, JWT, `bcrypt`, `cookie-parser`, `cors`, `dotenv`, `validator`, `axios` |
| **Database & Storage** | MongoDB, Redis, Cloudinary |
| **AI** | Google Gemini (`@google/genai`) |

## Project Structure

```text
CodePL/
├── backend/
│   ├── package.json
│   └── src/
│       ├── index.js                  # Express entry point & DB/Redis initialization
│       ├── config/                   # MongoDB (db.js) & Redis (redis.js) configs
│       ├── controllers/              # Auth, problem, submission, AI chat, video handlers
│       ├── middleware/               # userMiddleware.js, adminMiddleware.js
│       ├── models/                   # user.js, problem.js, submission.js, solutionVideo.js
│       ├── routes/                   # userAuth, problemCreator, submit, aiChatting, videoCreator
│       └── utils/                    # problemUtility.js, validator.js
└── frontend/
    ├── package.json
    └── src/
        ├── App.jsx                   # Routes & auth hydration
        ├── authSlice.js
        ├── components/               # Admin CRUD/video, ChatAi, Editorial, SubmissionHistory
        ├── pages/                    # Homepage, ProblemPage, Admin, Login, Signup
        ├── store/
        └── utils/
```

## API Endpoints

### Auth (`/user`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/user/register` | Public | Register a new user |
| `POST` | `/user/login` | Public | Login user |
| `POST` | `/user/logout` | User | Logout current session |
| `GET` | `/user/check` | User | Validate current authenticated user |
| `DELETE` | `/user/deleteProfile` | User | Delete user profile |
| `POST` | `/user/admin/register` | Admin | Register a new admin account |

### Problems (`/problem`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/problem/getAllProblem` | User | List all problems |
| `GET` | `/problem/problemById/:id` | User | Get problem details |
| `GET` | `/problem/problemSolvedByUser` | User | Get problems solved by current user |
| `GET` | `/problem/submittedProblem/:pid` | User | Get user submissions for a problem |
| `GET` | `/problem/adminProblemById/:id` | Admin | Get problem details for editing |
| `POST` | `/problem/create` | Admin | Create a problem |
| `PUT` | `/problem/update/:id` | Admin | Update a problem |
| `DELETE` | `/problem/delete/:id` | Admin | Delete a problem |

### Submissions (`/submission`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/submission/run/:id` | User | Run code against a problem |
| `POST` | `/submission/submit/:id` | User | Submit code for evaluation |

### AI Chat (`/ai`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/ai/chat` | User | Ask coding doubts via AI assistant |

### Solution Videos (`/video`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/video/create/:problemId` | Admin | Generate Cloudinary upload signature |
| `POST` | `/video/save` | Admin | Save uploaded video metadata |
| `DELETE` | `/video/delete/:problemId` | Admin | Delete solution video |

## Frontend Routes

- `/` — Homepage (redirects unauthenticated users to `/signup`)
- `/login` — Login page
- `/signup` — Signup page
- `/problem/:problemId` — Coding workspace (editor, run/submit, AI chat, editorial)
- `/admin` — Admin dashboard *(admin only)*
- `/admin/create`, `/admin/update`, `/admin/delete` — Problem management *(admin only)*
- `/admin/video`, `/admin/upload/:problemId` — Video editorial management *(admin only)*

## Local Setup

### 1. Clone the repository

```bash
git clone [https://github.com/VaibhavDubey95u/CodePL.git](https://github.com/VaibhavDubey95u/CodePL.git)
cd CodePL
```

### 2. Run the backend

```bash
cd backend
npm install
```

Create a `backend/.env` file with your local credentials (including `PORT`, `DB_CONNECT_STRING`, `REDIS_PASS`, `FRONTEND_URL`, plus your JWT, Gemini, Cloudinary, and code-execution env variables).

```bash
npm run dev
# or
npm start
```

### 3. Run the frontend

```bash
cd ../frontend
npm install
npm run dev
```

### Available Frontend Scripts (`frontend/`)

- `npm run dev` — Start Vite development server
- `npm run build` — Build for production
- `npm run lint` — Run ESLint
- `npm run preview` — Preview production build locally
