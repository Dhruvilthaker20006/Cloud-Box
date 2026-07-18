# ☁️ CloudBox — Google Drive Replica

A production-quality, full-stack **cloud storage** application inspired by Google Drive.
Users can register, upload and organize files into nested folders, preview and search
them, move them to trash and restore, favorite them, and share them publicly via
permission-controlled links — all wrapped in a responsive, Drive-style UI with light &
dark modes.

Built with **Node.js, Express, SQLite, Multer and JWT** on the backend and **vanilla
HTML5 / CSS3 / JavaScript** on the frontend (no frontend framework).

---

## ✨ Features

### 🔐 Authentication & Security
- Register / login / logout with **JWT** (sent via `Authorization: Bearer` header and an httpOnly cookie)
- Passwords hashed with **bcrypt**
- Protected API routes via JWT middleware
- Input validation, file-type whitelist, per-file size limit & per-user storage quota
- Users can only ever access their own files (ownership enforced on every query)

### 🗂️ File management
- Upload **single or multiple** files (drag & drop + upload progress bars)
- Download, rename, move to trash, restore, and permanently delete
- View file details (type, size, upload/last-accessed time, favorite status)
- Mark files as **favorite**
- **Search** by filename or file type
- Files stored per user under `uploads/<user_id>/`

### 📁 Folder management
- Create, rename, delete folders
- **Nested folders** with **breadcrumb navigation**

### 🔗 File sharing
- Generate unique **public share links** (`/share/<token>`)
- Permission levels: **view-only** or **download**
- Optional **expiry date**
- Public viewer page with inline preview; revoke links anytime

### 📊 Dashboard
- Total files, total folders, storage used (with quota bar)
- Recent uploads, favorites and recent activity feed

### 👁️ File preview
- Inline preview for **images**, **PDF** and **text** files

### 🖥️ User interface
- Sidebar navigation, file cards, **grid / list** views
- Global search bar, upload button
- **Dark mode** toggle (persisted)
- Fully responsive (desktop → mobile)
- Pages: Login, Register, Dashboard, File manager, Folder view, Shared, Profile, Trash

### 🧾 Activity log
- Every meaningful action (upload, delete, rename, share, folder ops, login…) is recorded

---

## 🧱 Tech Stack

| Layer     | Technology                                   |
| --------- | -------------------------------------------- |
| Backend   | Node.js, Express.js                          |
| Database  | SQLite (via `better-sqlite3`)                |
| Uploads   | Multer                                        |
| Auth      | JSON Web Tokens (`jsonwebtoken`) + `bcryptjs`|
| Frontend  | HTML5, CSS3, Vanilla JavaScript              |

> **Note on SQLite driver:** `better-sqlite3` is used for its speed and reliability.
> Its API is synchronous, which is safe inside Express handlers (no network I/O to block
> on) and keeps transactions race-free. Controllers still use `async/await` for bcrypt,
> file streaming and request handling.

---

## 📂 Project Structure

```
CloudBox/
├── backend/
│   ├── server.js               # App entry point
│   ├── config/
│   │   └── config.js           # Env-driven configuration
│   ├── database/
│   │   ├── db.js               # SQLite connection + schema
│   │   └── init.js             # Standalone DB initializer
│   ├── models/                 # Data-access layer (users, files, folders, shares, activity)
│   ├── controllers/            # Business logic (MVC controllers)
│   ├── middleware/             # auth, upload (multer), validators, error handling
│   ├── routes/                 # Express routers
│   ├── utils/                  # asyncHandler, ApiError
│   └── uploads/                # Uploaded files (per-user subfolders) — gitignored
├── frontend/
│   ├── index.html              # Login
│   ├── register.html           # Register
│   ├── dashboard.html          # Main app (dashboard, files, favorites, shared, trash, profile)
│   ├── share.html              # Public shared-file viewer
│   ├── css/style.css
│   └── js/                     # api.js, app.js, share.js, theme.js, utils.js
├── .env.example
├── package.json
└── README.md
```

The project follows an **MVC architecture**: routes → controllers → models, with
middleware for cross-cutting concerns and a thin config layer.

---

## 🚀 Installation & Setup

### Prerequisites
- **Node.js >= 18**
- npm

### Steps

```bash
# 1. Clone
git clone https://github.com/Dhruvilthaker20006/CloudBox.git
cd CloudBox

# 2. Install dependencies
npm install

# 3. Configure environment
cp .env.example .env
# then edit .env and set a strong JWT_SECRET

# 4. (Optional) initialize the database explicitly
npm run init:db

# 5. Start the server
npm start
# or, for auto-reload during development:
npm run dev
```

Then open **http://localhost:5000** in your browser.

The SQLite database and `uploads/` folder are created automatically on first run.

---

## ⚙️ Environment Variables

| Variable                | Description                                    | Default       |
| ----------------------- | ---------------------------------------------- | ------------- |
| `PORT`                  | Server port                                    | `5000`        |
| `NODE_ENV`              | `development` / `production`                    | `development` |
| `JWT_SECRET`            | Secret used to sign JWTs (**change this!**)     | dev fallback  |
| `JWT_EXPIRES_IN`        | Token lifetime                                  | `7d`          |
| `MAX_FILE_SIZE_MB`      | Max size per uploaded file                       | `25`          |
| `USER_STORAGE_QUOTA_MB` | Per-user storage quota                           | `1024`        |

---

## 📡 API Documentation

All protected endpoints require an `Authorization: Bearer <token>` header.
All responses are JSON of the shape `{ "success": true, ... }` or
`{ "success": false, "message": "..." }`.

### Authentication
| Method | Endpoint            | Auth | Description                    |
| ------ | ------------------- | ---- | ------------------------------ |
| POST   | `/api/register`     | ❌   | Register a new user            |
| POST   | `/api/login`        | ❌   | Login, returns a JWT           |
| POST   | `/api/auth/logout`  | ❌   | Clear auth cookie              |
| GET    | `/api/auth/me`      | ✅   | Current user from token        |

### Users / Profile
| Method | Endpoint             | Auth | Description            |
| ------ | -------------------- | ---- | ---------------------- |
| GET    | `/api/users/profile` | ✅   | Get profile            |
| PUT    | `/api/users/profile` | ✅   | Update name            |
| PUT    | `/api/users/password`| ✅   | Change password        |

### Files
| Method | Endpoint                     | Auth | Description                         |
| ------ | ---------------------------- | ---- | ----------------------------------- |
| POST   | `/api/files/upload`          | ✅   | Upload one or more files (`files`)  |
| GET    | `/api/files`                 | ✅   | List files (folder, sort, paginate) |
| GET    | `/api/files/search?q=`       | ✅   | Search by name / type               |
| GET    | `/api/files/trash`           | ✅   | List trashed files                  |
| GET    | `/api/files/favorites`       | ✅   | List favorite files                 |
| GET    | `/api/files/:id`             | ✅   | File details                        |
| GET    | `/api/files/:id/download`    | ✅   | Download file                       |
| GET    | `/api/files/:id/preview`     | ✅   | Inline preview stream               |
| PUT    | `/api/files/:id/rename`      | ✅   | Rename file                         |
| PATCH  | `/api/files/:id/favorite`    | ✅   | Toggle favorite                     |
| POST   | `/api/files/:id/restore`     | ✅   | Restore from trash                  |
| DELETE | `/api/files/:id`             | ✅   | Move to trash                       |
| DELETE | `/api/files/:id/permanent`   | ✅   | Delete permanently                  |

### Folders
| Method | Endpoint                 | Auth | Description                          |
| ------ | ------------------------ | ---- | ------------------------------------ |
| POST   | `/api/folders`           | ✅   | Create folder                        |
| GET    | `/api/folders`           | ✅   | List root folders                    |
| GET    | `/api/folders/:id`       | ✅   | Folder contents + breadcrumb         |
| PUT    | `/api/folders/:id/rename`| ✅   | Rename folder                        |
| DELETE | `/api/folders/:id`       | ✅   | Delete folder (cascades)             |

### Sharing
| Method | Endpoint                      | Auth | Description                    |
| ------ | ----------------------------- | ---- | ------------------------------ |
| POST   | `/api/share/:fileId`          | ✅   | Create a share link            |
| GET    | `/api/share`                  | ✅   | List my share links            |
| DELETE | `/api/share/link/:id`         | ✅   | Revoke a share link            |
| GET    | `/api/share/:token`           | ❌   | Public share metadata          |
| GET    | `/api/share/:token/preview`   | ❌   | Public inline preview          |
| GET    | `/api/share/:token/download`  | ❌   | Public download (if permitted) |

### Dashboard
| Method | Endpoint                  | Auth | Description            |
| ------ | ------------------------- | ---- | ---------------------- |
| GET    | `/api/dashboard/stats`    | ✅   | Aggregated stats       |
| GET    | `/api/dashboard/activity` | ✅   | Recent activity log    |

**Example — login**
```bash
curl -X POST http://localhost:5000/api/login \
  -H "Content-Type: application/json" \
  -d '{"email":"jane@example.com","password":"secret123"}'
```

**Example — upload**
```bash
curl -X POST http://localhost:5000/api/files/upload \
  -H "Authorization: Bearer <TOKEN>" \
  -F "files=@/path/to/file.pdf"
```

---

## 🗄️ Database Schema

**users**
| Column | Type | Notes |
|--------|------|-------|
| id | INTEGER | PK |
| name | TEXT | |
| email | TEXT | unique |
| password_hash | TEXT | bcrypt |
| created_at | TEXT | |

**folders**
| Column | Type | Notes |
|--------|------|-------|
| id | INTEGER | PK |
| user_id | INTEGER | FK → users |
| folder_name | TEXT | |
| parent_folder_id | INTEGER | FK → folders (nullable, nested) |
| created_at | TEXT | |

**files**
| Column | Type | Notes |
|--------|------|-------|
| id | INTEGER | PK |
| user_id | INTEGER | FK → users |
| folder_id | INTEGER | FK → folders (nullable) |
| filename | TEXT | display name |
| filepath | TEXT | on-disk relative path |
| filesize | INTEGER | bytes |
| file_type | TEXT | mime type |
| is_favorite | INTEGER | 0/1 |
| is_deleted | INTEGER | 0/1 (soft delete / trash) |
| uploaded_at | TEXT | |
| accessed_at | TEXT | last download/preview |

**shared_files**
| Column | Type | Notes |
|--------|------|-------|
| id | INTEGER | PK |
| file_id | INTEGER | FK → files |
| share_token | TEXT | unique |
| permission | TEXT | `view` / `download` |
| created_at | TEXT | |
| expiry_date | TEXT | nullable |

**activity_logs**
| Column | Type | Notes |
|--------|------|-------|
| id | INTEGER | PK |
| user_id | INTEGER | FK → users |
| action | TEXT | |
| filename | TEXT | nullable |
| timestamp | TEXT | |

---

## 🖼️ Screenshots

> Screenshots of the running application.

| Login | Dashboard |
| ----- | --------- |
| _add screenshot_ | _add screenshot_ |

| File manager | Shared link page |
| ------------ | ---------------- |
| _add screenshot_ | _add screenshot_ |

---

## 🔒 Security Notes
- Passwords are never stored in plaintext (bcrypt hashing).
- JWT secret must be set via `JWT_SECRET` in production.
- Upload extension whitelist: `pdf, doc, docx, xls, xlsx, jpg, jpeg, png, zip, txt`.
- File size and per-user storage quota enforced.
- Every file/folder query is scoped to the authenticated user's `id`.

---

## 🛣️ Future Improvements
- File versioning & move-between-folders
- Thumbnails generation service for images/PDFs
- Sharing with specific registered users (not just public links)
- Two-factor authentication (2FA)
- Trash auto-empty after N days
- Chunked/resumable uploads for very large files
- Full-text search inside documents
- Unit & integration test suite (Jest + Supertest)

---

## 📄 License
MIT © Dhruvil Thaker
