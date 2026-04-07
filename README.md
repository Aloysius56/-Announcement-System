# 🎓 UnivConnect — Real-Time University Event Information Retrieval & Notification System

A full-stack, production-ready platform connecting Universities, Mentors, Students, and Parents with real-time event updates, result alerts, attendance monitoring, and instant notifications.

---

## 🚀 Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Frontend   | React.js, Tailwind CSS, MUI, Axios  |
| Backend    | Node.js, Express.js                 |
| Database   | MongoDB (Mongoose ODM)              |
| Real-Time  | Socket.io                           |
| Auth       | JWT + bcryptjs                      |
| Email      | Nodemailer                          |
| Charts     | Recharts                            |
| Deploy     | Vercel (FE) + Render (BE) + Atlas   |

---

## 📁 Project Structure

```
univconnect/
├── client/                     # React frontend
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   └── common/
│   │   │       ├── MainLayout.js         # Sidebar + topbar layout
│   │   │       └── NotificationBell.js   # Realtime notification dropdown
│   │   ├── context/
│   │   │   ├── AuthContext.js            # Authentication state
│   │   │   └── NotificationContext.js    # Notification state + socket
│   │   ├── pages/
│   │   │   ├── LandingPage.js
│   │   │   ├── LoginPage.js
│   │   │   ├── RegisterPage.js
│   │   │   ├── EventsPage.js
│   │   │   ├── EventDetailPage.js
│   │   │   ├── CreateEventPage.js
│   │   │   ├── AnnouncementsPage.js
│   │   │   ├── NotificationsPage.js
│   │   │   ├── AttendancePage.js
│   │   │   ├── ResultsPage.js
│   │   │   ├── ProfilePage.js
│   │   │   ├── dashboards/
│   │   │   │   ├── AdminDashboard.js
│   │   │   │   ├── StudentDashboard.js
│   │   │   │   ├── ParentDashboard.js
│   │   │   │   └── MentorDashboard.js
│   │   │   └── admin/
│   │   │       ├── UsersPage.js
│   │   │       └── CreateUserPage.js
│   │   ├── services/
│   │   │   ├── api.js                    # All Axios API calls
│   │   │   └── socket.js                 # Socket.io client
│   │   ├── styles/
│   │   │   └── index.css                 # Tailwind + global styles
│   │   ├── App.js
│   │   └── index.js
│   ├── tailwind.config.js
│   └── package.json
│
└── server/                     # Node.js backend
    ├── config/
    │   ├── db.js                         # MongoDB connection
    │   ├── socket.js                     # Socket.io setup
    │   └── upload.js                     # Multer file uploads
    ├── controllers/
    │   ├── authController.js
    │   ├── userController.js
    │   ├── eventController.js
    │   ├── notificationController.js
    │   ├── attendanceController.js
    │   ├── resultController.js
    │   ├── announcementController.js
    │   └── dashboardController.js
    ├── middleware/
    │   └── auth.js                       # JWT protect + authorize
    ├── models/
    │   ├── User.js
    │   ├── Event.js
    │   ├── Notification.js
    │   ├── Attendance.js
    │   ├── Result.js
    │   └── Announcement.js
    ├── routes/
    │   ├── auth.js
    │   ├── users.js
    │   ├── events.js
    │   ├── notifications.js
    │   ├── attendance.js
    │   ├── results.js
    │   ├── announcements.js
    │   └── dashboard.js
    ├── utils/
    │   ├── email.js                      # Nodemailer + templates
    │   └── notificationService.js        # Socket + DB notifications
    ├── uploads/                          # Auto-created on first upload
    ├── seed.js                           # Demo data seeder
    ├── index.js
    └── package.json
```

---

## ⚡ Quick Start (Local Development)

### Prerequisites
- Node.js v18+
- MongoDB Atlas account (free tier works)
- npm or yarn

### 1. Clone & Install

```bash
git clone https://github.com/yourusername/univconnect.git
cd univconnect
npm run install:all
```

### 2. Configure Backend

```bash
cd server
cp .env.example .env
```

Edit `server/.env`:
```env
PORT=5000
MONGODB_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/univconnect
JWT_SECRET=your_super_secret_key_min_32_chars
JWT_EXPIRE=7d
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your@gmail.com
EMAIL_PASS=your_app_password
CLIENT_URL=http://localhost:3000
NODE_ENV=development
```

> **Gmail Setup**: Enable 2FA → Google Account → Security → App Passwords → Generate password

### 3. Configure Frontend

```bash
cd client
cp .env.example .env
```

Edit `client/.env`:
```env
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_SOCKET_URL=http://localhost:5000
```

### 4. Seed Demo Data

```bash
npm run seed
```

This creates 4 demo accounts, sample events, and announcements.

### 5. Start Development Servers

```bash
# From root - starts both frontend and backend
npm run dev
```

- **Frontend**: http://localhost:3000
- **Backend**: http://localhost:5000
- **API Health**: http://localhost:5000/api/health

---

## 🔐 Demo Login Credentials

| Role    | Email                        | Password   |
|---------|------------------------------|------------|
| Admin   | admin@university.edu         | admin123   |
| Mentor  | mentor@university.edu        | mentor123  |
| Student | student@university.edu       | student123 |
| Parent  | parent@university.edu        | parent123  |

---

## 🌐 API Reference

### Authentication
| Method | Endpoint              | Access  | Description           |
|--------|-----------------------|---------|-----------------------|
| POST   | /api/auth/register    | Public  | Register new user     |
| POST   | /api/auth/login       | Public  | Login and get token   |
| GET    | /api/auth/me          | Private | Get current user      |
| PUT    | /api/auth/profile     | Private | Update profile        |
| PUT    | /api/auth/change-password | Private | Change password   |

### Events
| Method | Endpoint         | Access        | Description       |
|--------|------------------|---------------|-------------------|
| GET    | /api/events      | All auth      | List events       |
| GET    | /api/events/:id  | All auth      | Get event detail  |
| POST   | /api/events      | Admin, Mentor | Create event      |
| PUT    | /api/events/:id  | Admin, Mentor | Update event      |
| DELETE | /api/events/:id  | Admin, Mentor | Delete event      |

### Notifications
| Method | Endpoint                      | Access        | Description           |
|--------|-------------------------------|---------------|-----------------------|
| GET    | /api/notifications            | All auth      | Get my notifications  |
| POST   | /api/notifications            | Admin, Mentor | Send notification     |
| PUT    | /api/notifications/:id/read   | All auth      | Mark as read          |
| PUT    | /api/notifications/read-all   | All auth      | Mark all as read      |

### Attendance
| Method | Endpoint                          | Access        | Description           |
|--------|-----------------------------------|---------------|-----------------------|
| POST   | /api/attendance/update            | Admin, Mentor | Update attendance     |
| GET    | /api/attendance/student/:id       | All auth      | Get student attendance|
| GET    | /api/attendance/mentor            | Mentor, Admin | Get all students      |
| POST   | /api/attendance/alert             | Admin, Mentor | Send manual alert     |

### Results
| Method | Endpoint                  | Access        | Description       |
|--------|---------------------------|---------------|-------------------|
| POST   | /api/results/publish      | Admin         | Publish results   |
| GET    | /api/results/student/:id  | All auth      | Get student results|
| GET    | /api/results              | Admin, Mentor | Get all results   |

### Announcements
| Method | Endpoint               | Access        | Description            |
|--------|------------------------|---------------|------------------------|
| GET    | /api/announcements     | All auth      | Get announcements      |
| POST   | /api/announcements     | Admin, Mentor | Create announcement    |
| PUT    | /api/announcements/:id | Admin, Mentor | Update announcement    |
| DELETE | /api/announcements/:id | Admin         | Delete announcement    |

### Dashboard
| Method | Endpoint             | Access  | Description         |
|--------|----------------------|---------|---------------------|
| GET    | /api/dashboard/admin | Admin   | Admin stats         |
| GET    | /api/dashboard/student | Student | Student overview  |
| GET    | /api/dashboard/parent | Parent  | Parent overview   |
| GET    | /api/dashboard/mentor | Mentor  | Mentor overview   |

### Users (Admin)
| Method | Endpoint          | Access  | Description       |
|--------|-------------------|---------|-------------------|
| GET    | /api/users        | Admin   | List all users    |
| POST   | /api/users/create | Admin   | Create user       |
| PUT    | /api/users/:id    | Admin   | Update user       |
| DELETE | /api/users/:id    | Admin   | Deactivate user   |

---

## 🔔 Real-Time Events (Socket.io)

| Event         | Direction      | Payload                              |
|---------------|----------------|--------------------------------------|
| `join`        | Client → Server| `userId`                             |
| `join_role`   | Client → Server| `role`                               |
| `notification`| Server → Client| `{title, message, type, priority...}`|

---

## 🚀 Production Deployment

### Backend → Render.com

1. Push code to GitHub
2. Create new **Web Service** on Render
3. Connect your GitHub repo
4. Set **Root Directory** to `server`
5. **Build Command**: `npm install`
6. **Start Command**: `node index.js`
7. Add Environment Variables (same as .env)

### Frontend → Vercel

1. Create new project on Vercel
2. Connect GitHub repo
3. Set **Root Directory** to `client`
4. Add Environment Variables:
   ```
   REACT_APP_API_URL=https://your-render-app.onrender.com/api
   REACT_APP_SOCKET_URL=https://your-render-app.onrender.com
   ```
5. Deploy!

### Database → MongoDB Atlas

1. Create free cluster at mongodb.com/atlas
2. Create database user (username + password)
3. Whitelist IP: `0.0.0.0/0` (for Render)
4. Get connection string → paste in `MONGODB_URI`

---

## 🔒 Security Features

- ✅ JWT authentication with expiry
- ✅ bcrypt password hashing (12 salt rounds)
- ✅ Role-based access control on every route
- ✅ Express-rate-limit (100 req/15min general, 10 req/15min auth)
- ✅ Input validation with express-validator
- ✅ Helmet-ready (add `npm i helmet` and `app.use(require('helmet')())`)
- ✅ CORS configured for specific origins
- ✅ File upload type and size validation

---

## 📧 Email Configuration (Gmail)

1. Enable 2-Factor Authentication in Google Account
2. Go to: myaccount.google.com → Security → App Passwords
3. Create app password for "Mail"
4. Use that 16-char password as `EMAIL_PASS`

---

## 🎨 UI Highlights

- **Landing Page**: Dark glassmorphism design with animated gradients
- **Dashboards**: Role-specific with real data charts (Recharts)
- **Responsive**: Mobile-first Tailwind layout with collapsible sidebar
- **Notification Bell**: Live badge count, dropdown preview, instant toast
- **Event Cards**: Image posters, type badges, date/venue details
- **Attendance**: Visual progress bars, color-coded status (red < 75%)
- **Results**: Expandable subject tables with grade color coding

---

## 🤝 Contributing

1. Fork the repo
2. Create feature branch: `git checkout -b feature/my-feature`
3. Commit: `git commit -m 'Add my feature'`
4. Push: `git push origin feature/my-feature`
5. Open a Pull Request

---

## 📄 License

MIT License — feel free to use for academic and commercial purposes.

---

Built with ❤️ using React • Node.js • MongoDB • Socket.io
