# 🏠 PG Manager Pro

Production-grade, mobile-first Paying Guest Management System.
Built for low-literacy PG owners — icon-heavy, color-coded, big buttons.

---

## ✨ Features

| Module | What's included |
|--------|----------------|
| 🔐 Auth | JWT login, role-based (Owner / Worker / Tenant) |
| 👥 Tenants | Add/edit/remove, photo + ID upload, room allocation, pagination |
| 💰 Payments | Mark paid/unpaid, monthly reports, dashboard stats |
| 💬 Chat | Real-time 1:1 messaging via WebSocket + **E2E encryption** (ECDH + AES-GCM) |
| 🔔 Notifications | Real-time push for rent & messages via Socket.IO |
| 📁 Files | Upload/download with access control |
| ⚙️ Settings | Language (EN/TE/HI), Theme (Light/Dark/High Contrast), notification prefs |
| 📱 PWA | Install to home screen, works offline |

---

## 🚀 Quick Start

### 1. Create virtual environment (Python 3.13)
```bash
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux
```

### 2. Install
```bash
pip install -r requirements.txt
```

### 3. Run
```bash
python app.py
```

### 4. Open on phone (same WiFi)
```
http://<YOUR_PC_IP>:5000
```

**Demo credentials:** Phone: `9999900000` | Password: `owner123`

---

## 📁 Folder Structure

```
pg-manager-pro/
├── app.py                  ← Entry point (Flask app factory)
├── config.py               ← Dev / Production config
├── extensions.py           ← Shared Flask extensions
├── db_models.py            ← All SQLAlchemy models
├── requirements.txt
├── .gitignore
├── api/
│   ├── auth.py             ← Login, register, JWT
│   ├── tenants.py          ← Tenant & Room CRUD + pagination
│   ├── payments.py         ← Payment tracking + reports
│   ├── chat.py             ← Chat REST endpoints
│   └── misc.py             ← Notifications, Files, Settings
├── sockets/
│   └── chat_socket.py      ← Socket.IO real-time events
├── static/
│   ├── sw.js               ← PWA Service Worker
│   ├── manifest.json       ← PWA Manifest
│   └── uploads/            ← Tenant photos (auto-created)
└── templates/
    └── index.html          ← Complete SPA frontend
```

---

## 🌐 Deploy to Render (Free)

1. Push to GitHub
2. New Web Service on Render → connect repo
3. Set:
   - **Build**: `pip install -r requirements.txt`
   - **Start**: `gunicorn --worker-class eventlet -w 1 app:app`
     - If Python 3.13: `gunicorn -w 1 -k gevent app:app`
     - Safest: `gunicorn -w 1 --threads 4 "app:app"`
4. Environment variables:
   ```
   FLASK_ENV=production
   SECRET_KEY=your-random-secret-here
   JWT_SECRET_KEY=your-jwt-secret-here
   DATABASE_URL=postgresql://... (from Render Postgres add-on)
   ```

---

## 🔌 Full API Reference

### Auth
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/register` | ❌ | Register new user |
| POST | `/api/auth/login` | ❌ | Login → JWT tokens |
| POST | `/api/auth/refresh` | Refresh | Get new access token |
| GET | `/api/auth/me` | ✅ | Current user profile |
| POST | `/api/auth/update-key` | ✅ | Store ECDH public key |
| GET | `/api/auth/users` | Owner | List all users |

### Tenants
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/tenants?page=1&per_page=20&search=&paid=` | Owner | Paginated tenant list |
| POST | `/api/tenants` | Owner | Add tenant (multipart) |
| GET | `/api/tenants/<id>` | Owner | Single tenant + history |
| PUT | `/api/tenants/<id>` | Owner | Edit tenant |
| DELETE | `/api/tenants/<id>` | Owner | Remove tenant (soft delete) |
| GET | `/api/tenants/rooms` | Owner | List rooms |
| POST | `/api/tenants/rooms` | Owner | Add room |
| GET | `/api/tenants/me` | Tenant | Own profile |

### Payments
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/payments/dashboard` | ✅ | Stats for home screen |
| POST | `/api/payments/<tenant_id>/mark` | Owner | Mark paid/unpaid |
| GET | `/api/payments/report?month=YYYY-MM-01` | Owner | Monthly report |
| GET | `/api/payments/<tenant_id>/history` | ✅ | Last 24 months |

### Chat
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/chat/conversations` | ✅ | Conversation list |
| GET | `/api/chat/history/<peer_id>` | ✅ | Message history |
| POST | `/api/chat/send` | ✅ | Send message (REST fallback) |
| GET | `/api/chat/pubkey/<user_id>` | ✅ | Get ECDH public key |

### Notifications
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/notifications` | ✅ | List notifications |
| POST | `/api/notifications/read-all` | ✅ | Mark all read |
| POST | `/api/notifications/<id>/read` | ✅ | Mark one read |

### Files
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/files/upload` | ✅ | Upload file |
| GET | `/api/files/download/<filename>` | ✅ | Download file |
| GET | `/api/files` | ✅ | List files |

### Settings
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/settings` | ✅ | Get settings |
| PUT | `/api/settings` | ✅ | Update settings |

---

## 🔒 Security Notes

- Passwords hashed with **bcrypt**
- JWT tokens (7-day access, 30-day refresh)
- Chat messages encrypted with **ECDH + AES-GCM** (client-side, server only sees ciphertext)
- File uploads validated by extension
- Role-based access on every endpoint
- Soft deletes (data preserved)

---

## ⚠️ Important Notes

- `db_models.py` NOT `models.py` — avoids PyPI `models` package conflict
- Python 3.13: uses `async_mode="threading"` (no eventlet)
- SQLite for dev → PostgreSQL for production (just change `DATABASE_URL`)
- Upload folder `static/uploads/` — **back this up** in production (use S3 for cloud)

---

## 🔮 Phase 3 Roadmap

- WhatsApp Business API rent reminders
- Multi-PG support (one owner, many properties)
- Automated monthly payment reminders
- QR code-based rent payment (UPI)
- Export monthly PDF reports
- Full Telugu / Hindi UI translation
