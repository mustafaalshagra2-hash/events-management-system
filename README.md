# Events Management System

A simple full-stack web application for browsing and managing events. Visitors can view events, and registered users can create, edit, and delete their own events.

This project was built as a student-friendly solution for the **MIS 457 – Week 9 (Authentication and Web Security)** assignment.

## Technologies Used

### Backend
- Node.js (20.6 or newer recommended)
- Express.js
- Prisma ORM
- PostgreSQL
- bcryptjs (password hashing)
- jsonwebtoken (JWT authentication)
- cors
- dotenv (environment variable loading)

### Frontend
- React (with Vite)
- React Router
- React Context API (authentication state)
- JavaScript (JSX)
- CSS

## Main Features

- User registration with hashed passwords
- User login with JWT (2-hour expiration)
- User logout (clears stored session on the frontend)
- Public event listing and event details
- Protected event creation, editing, and deletion
- Backend ownership checks (only the event organizer can edit/delete their event)
- Simple Privacy Notice
- Input validation and basic error handling

## Project Structure

```text
events-management-system/
├── backend/
│   ├── prisma/
│   │   └── schema.prisma
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   └── eventController.js
│   │   ├── middleware/
│   │   │   ├── requireAuth.js
│   │   │   └── errorHandler.js
│   │   ├── routes/
│   │   │   ├── authRoutes.js
│   │   │   └── eventRoutes.js
│   │   ├── app.js
│   │   └── server.js
│   ├── .env.example
│   ├── .gitignore
│   └── package.json
├── frontend/
│   ├── index.html
│   ├── vite.config.js
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   ├── EventCard.jsx
│   │   │   └── ProtectedRoute.jsx
│   │   ├── pages/
│   │   │   ├── HomePage.jsx
│   │   │   ├── LoginPage.jsx
│   │   │   ├── RegisterPage.jsx
│   │   │   ├── EventDetailsPage.jsx
│   │   │   ├── CreateEventPage.jsx
│   │   │   ├── EditEventPage.jsx
│   │   │   └── NotFoundPage.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── .env.example
│   ├── .gitignore
│   └── package.json
├── README.md
└── .gitignore
```

## Requirements

- Node.js 20.6 or newer
- npm (comes with Node.js)
- PostgreSQL (installed and running locally, or accessible remotely)

## Database Setup (PostgreSQL)

1. Make sure PostgreSQL is installed and running.
2. Create a database named `events_db` (you can use pgAdmin or the `psql` command line).

Example using `psql`:

```sql
CREATE DATABASE events_db;
```

3. Note your PostgreSQL username and password. You will use them in the backend `.env` file.

## Backend Setup

1. Open a terminal and go to the backend folder:

```bash
cd backend
```

2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file by copying the example:

```bash
# Windows (PowerShell)
Copy-Item .env.example .env

# macOS/Linux
cp .env.example .env
```

4. Open `backend/.env` and set your real values:

```env
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/events_db"
JWT_SECRET="replace-with-a-long-random-secret"
PORT=3000
```

> **Important:** Use a long, random value for `JWT_SECRET`. Never commit your real `.env` file to GitHub.

5. Run the Prisma migration to create the database tables:

```bash
npx prisma migrate dev --name init
```

6. (Optional) Generate the Prisma client if needed:

```bash
npx prisma generate
```

7. Start the backend server:

```bash
npm run dev
```

The backend will run on `http://localhost:3000` by default.

## Frontend Setup

1. Open a **second terminal** and go to the frontend folder:

```bash
cd frontend
```

2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file by copying the example:

```bash
# Windows (PowerShell)
Copy-Item .env.example .env

# macOS/Linux
cp .env.example .env
```

4. Confirm `frontend/.env` contains:

```env
VITE_API_URL="http://localhost:3000/api"
```

5. Start the frontend development server:

```bash
npm run dev
```

Vite will show a local URL (usually `http://localhost:5173`). Open it in your browser.

## Running the Application

- The **backend** and **frontend** run in **separate terminals**.
- Start the backend first (`npm run dev` in `backend/`), then the frontend (`npm run dev` in `frontend/`).

## Environment Variables

### Backend (`backend/.env`)
| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Secret key used to sign JWT tokens (keep private) |
| `PORT` | Port for the backend server (default: 3000) |

### Frontend (`frontend/.env`)
| Variable | Description |
|---|---|
| `VITE_API_URL` | Base URL of the backend API (e.g. `http://localhost:3000/api`) |

## API Endpoints

### Authentication
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Register a new user |
| POST | `/api/auth/login` | Public | Log in and receive a JWT |

### Events
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/api/events` | Public | List all events |
| GET | `/api/events/:id` | Public | Get a single event by ID |
| POST | `/api/events` | JWT required | Create a new event (owner set from token) |
| PUT | `/api/events/:id` | JWT required | Update an event (owner only) |
| DELETE | `/api/events/:id` | JWT required | Delete an event (owner only) |

### Authentication Header Format

For protected endpoints, send:

```
Authorization: Bearer <your-jwt-token>
```

## Authentication and Ownership

- Passwords are hashed with **bcryptjs** (10 salt rounds) before being stored in the database.
- On login, the server returns a **JWT** that expires in **2 hours**. The token payload contains `userId` and `name`.
- The frontend stores the token and username in `localStorage` for this lab (as demonstrated in the Week 9 guide).
- Protected routes require a valid `Authorization: Bearer <token>` header. The `requireAuth` middleware verifies the token and attaches the decoded user to `req.user`.
- When creating an event, the backend sets `organizerId` from `req.user.userId` (the frontend value is never trusted).
- When updating or deleting an event, the backend checks that the event's `organizerId` matches the logged-in user's `userId`. If not, the API returns **403 Forbidden**.
- Hiding Edit/Delete buttons in the frontend is a convenience only; **real authorization is enforced on the backend**.

## Security Features

- Password hashing with bcryptjs (no plain-text passwords stored)
- JWT-based authentication with 2-hour expiration
- `JWT_SECRET` loaded from backend `.env` (never hardcoded, never exposed to frontend)
- `.env` files ignored by Git
- Backend input validation for registration, login, and event data
- Ownership checks on update/delete (403 for non-owners)
- 401 responses for missing, invalid, or expired tokens
- Prisma ORM used for database queries (parameterized queries; no unsafe SQL string concatenation)
- No `dangerouslySetInnerHTML` used in React (user content is rendered as plain text)
- Password hashes (`passwordHash`) are never returned in API responses
- CORS configured to allow the frontend origin

### Note on Token Storage
For this university lab, the JWT is stored in `localStorage` to match the Week 9 lab guide. For a real production application, an **HttpOnly, Secure, SameSite cookie** is generally preferable because it reduces exposure to cross-site scripting (XSS) token theft.

## Privacy Notice

### What data is collected
- Name
- Email address
- Password (stored as a secure hash, not in plain text)
- Event information created by users (title, description, date, location)

### Why it is collected
- To create and manage user accounts
- To authenticate users
- To allow users to create and manage their own events

### How long it is retained
- Account information is retained while the account remains active.
- Event information is retained while the event or the associated account remains active.
- Data can be deleted when it is no longer needed, subject to applicable requirements.

This application does **not** collect unnecessary personal information such as home address, religion, birth date, or phone number.

## Known Limitations

- This is a student project, not a production system.
- Token storage uses `localStorage` (see security note above).
- There is no password reset, email verification, or admin role.
- There is no pagination or search for events.
- Error messages are intentionally simple and user-friendly.
- The app assumes a single trusted PostgreSQL database configured by the developer.

## License

This project is created for educational purposes (MIS 457 coursework).
