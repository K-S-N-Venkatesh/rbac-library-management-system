
**Simple Library Management System**

**Description:** A small Express + MongoDB REST API for managing books and users with role-based access (admin, staff, user). Implements user registration, JWT-based authentication, book CRUD, borrow/return flows, and reporting endpoints.

**Tech Stack:**
- **Runtime:** Node.js + Express
- **Database:** MongoDB (via Mongoose)
- **Auth:** JSON Web Tokens (JWT)

**Quick Start**
- **Prerequisites:** Node.js, npm, and a running MongoDB instance.
- **Install dependencies:**

```bash
cd "Project - Simple Library Management System/source code"
npm install
```

- **Run:**

```bash
npm start
# or for development with auto-reload:
npm run dev
```

**Files of Interest:**
- **Server entry:** [source code/server.js](Project - Simple Library Management System/source code/server.js)
- **Models:** [source code/models/User.js](Project - Simple Library Management System/source code/models/User.js), [source code/models/book.js](Project - Simple Library Management System/source code/models/book.js)
- **Middleware:** [source code/middleware/auth.js](Project - Simple Library Management System/source code/middleware/auth.js), [source code/middleware/checkRole.js](Project - Simple Library Management System/source code/middleware/checkRole.js)

**Environment / Configuration**
- The app connects to MongoDB at `mongodb://localhost:27017/library` (see server.js). Change this if your DB runs elsewhere.
- The JWT signing secret is currently the literal string `secret` inside `auth.js` / `server.js`. Replace it with a secure secret and consider loading it from an environment variable for production.

**API Endpoints (summary)**
- **POST /register**: Register a user. Body: `{ username, password, role }` (role optional, defaults to `user`).
- **POST /login**: Login. Body: `{ username, password }`. Returns `{ token, username, role }`.
- **GET /admin/users**: Admin-only. List users (excluding admins).
- **POST /books**: Add a book (admin/staff). Body: `{ bookId, title, author, copies }`.
- **DELETE /books/:bookId**: Delete a book (admin).
- **PUT /books/:bookId**: Update a book (admin/staff).
- **GET /books/:bookId/availability**: Check availability.
- **POST /books/:bookId/borrow**: Borrow a book (authenticated users). Reduces copies, adds borrow history.
- **POST /books/:bookId/return**: Return a book (authenticated users). Increases copies, adds return history.
- **GET /books/:bookId/history**: Get borrow/return history (authenticated).
- **GET /books/:bookId/status**: Borrow status (staff/admin).
- **GET /books/overdue**: List overdue entries (authenticated).
- **GET /books**: List all books.
- **GET /books/count**: Count books.
- **GET /books/search?q=...**: Search by title/author.
- **GET /books/available**: List available books.
- **GET /books/unavailable**: List unavailable books.

**Auth**
- Endpoints that require authentication expect an `Authorization` header with a bearer token: `Authorization: Bearer <token>` (see [source code/middleware/auth.js](Project - Simple Library Management System/source code/middleware/auth.js)).
- Role checks are performed by `checkRole` middleware (see [source code/middleware/checkRole.js](Project - Simple Library Management System/source code/middleware/checkRole.js)).

**Data Models**
- `User` model fields: `username` (unique), `password` (hashed), `role` (`admin|staff|user`). See [source code/models/User.js](Project - Simple Library Management System/source code/models/User.js).
- `Book` model fields: `bookId` (unique), `title`, `author`, `copies`, `borrowHistory` (entries with `user`, `action`, `date`, `dueDate`). See [source code/models/book.js](Project - Simple Library Management System/source code/models/book.js).

- **Notes & Next Steps**
- `package.json` is included in the `source code` folder; use `npm install` there to install dependencies.
- Move secrets and DB URL to environment variables (e.g., `process.env.JWT_SECRET`, `process.env.MONGODB_URI`).
- Move secrets and DB URL to environment variables (e.g., `process.env.JWT_SECRET`, `process.env.MONGODB_URI`).
- Add basic input validation and error handling for production readiness.
- Consider adding tests and a Postman collection for the API.

**License & Attribution**
- This is a student/sample project. Adapt and secure before production use.