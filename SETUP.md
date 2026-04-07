# ⚡ UnivConnect — VSCode Setup Guide

## Step 1: Open the Workspace

After unzipping, open VSCode and use:

```
File → Open Workspace from File → select univconnect.code-workspace
```

This gives you 3 folders in the Explorer panel:
- 📁 Root — workspace config files
- 🖥️ Backend (server) — Node.js API
- 🌐 Frontend (client) — React app

---

## Step 2: Install Recommended Extensions

When prompted, click **"Install All"** on the extensions popup.

Or manually: Press `Ctrl+Shift+P` → type `Extensions: Show Recommended Extensions`

**Key extensions:**
| Extension | Purpose |
|-----------|---------|
| Prettier | Auto-format on save |
| ESLint | Code linting |
| Tailwind CSS IntelliSense | Tailwind class autocomplete |
| ES7 React Snippets | React shortcuts (rfce, etc.) |
| Thunder Client | API testing (built into VSCode) |
| REST Client | Test APIs from `.http` files |
| MongoDB for VS Code | Browse your MongoDB database |
| GitLens | Git history and blame |
| Error Lens | Inline error display |
| Auto Rename Tag | HTML/JSX tag renaming |
| Color Highlight | See CSS colors inline |

---

## Step 3: Configure Environment Files

### Backend `.env`
```
cd server
cp .env.example .env
```

Open `server/.env` and fill in:
```env
PORT=5000
MONGODB_URI=mongodb+srv://USER:PASS@cluster.mongodb.net/univconnect
JWT_SECRET=at_least_32_random_characters_here
JWT_EXPIRE=7d
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=yourgmail@gmail.com
EMAIL_PASS=your_16char_app_password
CLIENT_URL=http://localhost:3000
NODE_ENV=development
```

### Frontend `.env`
```
cd client
cp .env.example .env
```

The default values work as-is for local development:
```env
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_SOCKET_URL=http://localhost:5000
```

---

## Step 4: Install Dependencies

Open the integrated terminal (`Ctrl+`` `) and run:

```bash
npm run install:all
```

This installs packages for root, server, and client.

---

## Step 5: Seed the Database

```bash
npm run seed
```

Creates 4 demo accounts + sample events + announcements.

Output:
```
✅ MongoDB Connected
🌱 Seeding database...
✅ Database seeded successfully!

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Demo Accounts:
Admin   : admin@university.edu   | admin123
Mentor  : mentor@university.edu  | mentor123
Student : student@university.edu | student123
Parent  : parent@university.edu  | parent123
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Step 6: Start Development

### Option A — Using VSCode Tasks (Recommended)

Press `Ctrl+Shift+B` → Select **🚀 Start Full Stack (Dev)**

Or `Ctrl+Shift+P` → `Tasks: Run Task` → choose any task:
- 🚀 Start Full Stack (Dev)
- 🖥️ Backend Only
- 🌐 Frontend Only
- 🌱 Seed Database
- 🏗️ Build Frontend

### Option B — Terminal

```bash
npm run dev        # Both at once
npm run dev:server # Backend only (port 5000)
npm run dev:client # Frontend only (port 3000)
```

---

## Step 7: Open in Browser

- **App**: http://localhost:3000
- **API**: http://localhost:5000/api/health

---

## Step 8: Test the API

### Using Thunder Client (VSCode extension)
1. Click the Thunder Client icon in the sidebar
2. Import collection: `.vscode/thunder-client-collection.json`
3. Set environment variable `baseUrl = http://localhost:5000/api`
4. Login first to get a token, then use it in other requests

### Using REST Client extension
1. Open `api-tests.http` in the editor
2. Click **Send Request** above any request block
3. After login, copy the token from the response and paste it at the top: `@token = ...`

---

## Step 9: Debug

Press `F5` or go to **Run & Debug** panel:

- **🖥️ Debug Backend** — Node.js debugger with breakpoints
- **🌐 Debug Frontend** — Chrome debugger
- **🚀 Full Stack Debug** — both at once

Set breakpoints by clicking the gutter next to line numbers.

---

## MongoDB Connection in VSCode

1. Install **MongoDB for VS Code** extension
2. Click the MongoDB leaf icon in sidebar
3. Add connection: `mongodb+srv://...` (same URI as .env)
4. Browse collections, run queries inline

---

## Folder Colors (with vscode-icons)

The workspace uses emoji-prefixed folder names for clarity:
```
📁 Root            — workspace root
🖥️ Backend         — server/
🌐 Frontend        — client/
```

---

## Common Issues

| Problem | Fix |
|---------|-----|
| `ECONNREFUSED 5000` | Backend not running — check `npm run dev:server` |
| `Cannot find module` | Run `npm run install:all` |
| MongoDB error | Check `MONGODB_URI` in `server/.env` |
| CORS error | Check `CLIENT_URL` matches your frontend port |
| Email not sending | Check Gmail App Password setup |
| Port 3000 in use | Kill with `npx kill-port 3000` |
| Port 5000 in use | Kill with `npx kill-port 5000` |

---

## Keyboard Shortcuts (VSCode)

| Shortcut | Action |
|----------|--------|
| `Ctrl+Shift+B` | Run build task |
| `Ctrl+Shift+P` | Command palette |
| `Ctrl+`` ` | Toggle terminal |
| `Ctrl+P` | Quick file open |
| `F5` | Start debugging |
| `Shift+F5` | Stop debugging |
| `Ctrl+Shift+F` | Search all files |
| `Alt+Shift+F` | Format document |

---

Ready to build! 🚀
