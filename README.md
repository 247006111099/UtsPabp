# Taskflow — Full-Stack App (UTS Platform App 2025/2026)

**Mahasiswa:** [Nama] | [NPM] | [Kelas]  
**Mata Kuliah:** KP70064006 - Pengembangan Aplikasi Berbasis Platform  
**Dosen:** Muhammad Sidik Asyaky, S.T., M.T.

---

## Deskripsi Aplikasi

**Taskflow** adalah aplikasi manajemen tugas (task manager) full-stack dengan:
- **Backend**: Node.js + Express (REST API + JWT Authentication)
- **Frontend**: Vanilla HTML + CSS + JavaScript (Single Page Application)
- **Resource**: Task (Tugas) dengan field: title, description, priority, status, dueDate

---

## Stack & Struktur

```
app/
├── backend/
│   ├── src/
│   │   ├── index.js              # Entry point, Express setup
│   │   ├── models/store.js       # In-memory data store
│   │   ├── middleware/
│   │   │   ├── auth.js           # JWT authenticate middleware
│   │   │   └── errorHandler.js   # Global error handler
│   │   ├── routes/
│   │   │   ├── auth.js           # Auth endpoints
│   │   │   └── tasks.js          # Tasks CRUD endpoints
│   │   └── utils/jwt.js          # JWT generate/verify utils
│   ├── .env
│   └── package.json
└── frontend/
    └── index.html                # SPA frontend
```

---

## Cara Menjalankan

### Backend
```bash
cd backend
npm install
npm start
# Server: http://localhost:3000
```

### Frontend
Buka `frontend/index.html` di browser, atau gunakan Live Server extension di VS Code.

> **Pastikan backend sudah berjalan di port 3000 sebelum menggunakan frontend.**

---

## API Endpoints

### Auth

| Method | Endpoint | Auth | Deskripsi |
|--------|----------|------|-----------|
| POST | `/api/auth/register` | ❌ | Registrasi user baru |
| POST | `/api/auth/login` | ❌ | Login, dapat access & refresh token |
| POST | `/api/auth/refresh` | ❌ | Perbarui access token |
| POST | `/api/auth/logout` | ✅ | Logout, invalidasi refresh token |
| GET | `/api/auth/me` | ✅ | Data user saat ini |

### Tasks (semua butuh Bearer Token)

| Method | Endpoint | Deskripsi |
|--------|----------|-----------|
| GET | `/api/tasks` | List semua tugas (filter: status, priority, search) |
| GET | `/api/tasks/:id` | Detail satu tugas |
| POST | `/api/tasks` | Buat tugas baru |
| PUT | `/api/tasks/:id` | Update tugas |
| DELETE | `/api/tasks/:id` | Hapus tugas |

---

## Format Request & Response

### POST /api/auth/register
```json
// Request
{ "name": "John Doe", "email": "john@example.com", "password": "secret123" }

// Response 201
{ "success": true, "message": "User registered successfully", "data": { "user": {...} } }
```

### POST /api/auth/login
```json
// Response 200
{
  "success": true,
  "data": {
    "user": { "id": "uuid", "name": "...", "email": "..." },
    "accessToken": "eyJ...",
    "refreshToken": "eyJ..."
  }
}
```

### POST /api/tasks
```json
// Request (Authorization: Bearer <token>)
{ "title": "Kerjakan UTS", "description": "...", "priority": "high", "dueDate": "2026-03-13" }

// Response 201
{ "success": true, "message": "Task created", "data": { "task": { "id": "uuid", "status": "todo", ... } } }
```

---

## Best Practices yang Diterapkan

1. **JWT Access + Refresh Token** — access token 15m, refresh token 7d
2. **Password Hashing** — bcrypt dengan salt rounds 12
3. **Input Validation** — express-validator pada semua endpoint
4. **HTTP Status Codes** — 200, 201, 400, 401, 403, 404, 409, 500
5. **Middleware Auth** — semua resource endpoint dilindungi
6. **Data Ownership** — user hanya bisa akses task miliknya sendiri
7. **Error Handler** — global error handler terpisah
8. **CORS** — mengizinkan cross-origin request dari frontend
9. **Logging** — morgan untuk request logging
10. **Auto Token Refresh** — frontend otomatis refresh saat token expired

---

## Link

- 📹 Video Demonstrasi: [link video]
- 📁 Repository: [link repo]
