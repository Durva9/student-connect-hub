# 🎓 Student Connect Hub

A full-stack student networking and collaboration platform built using React, TypeScript, Python, FastAPI, and PostgreSQL.

Student Connect Hub provides a common platform where students can connect with other students, discover teammates, share posts, publish blogs, and communicate through a messaging system.

The application aims to make student collaboration, networking, and knowledge sharing easier through a single web-based platform.

## 📌 Project Overview

Student Connect Hub is a full-stack web application designed to bring students together in a collaborative digital environment.

Students can create profiles, explore other students, find teammates for projects, share ideas, publish articles, and communicate through private chat.

The application consists of three major components:

- **Frontend:** React and TypeScript-based user interface.
- **Backend:** Python FastAPI application providing REST APIs.
- **Database:** PostgreSQL for persistent data storage.

## ✨ Features

### 1. 🔐 User Authentication
- User registration and login.
- JWT-based authentication.
- Secure password hashing using Bcrypt.
- Authenticated API access.

### 2. 👤 Student Profiles
- Create and update student profiles.
- Add personal biography.
- Add academic major and year of study.
- Display interests and technical skills.
- Add LinkedIn and GitHub profile links.
- Upload or set profile avatars.

### 3. 🔎 Student Discovery
- Browse registered student profiles.
- Search students by name and email.
- Filter students by academic major.
- Filter by year of study.
- Discover students based on interests and skills.

### 4. 🤝 Teammate Matching
- Discover potential project teammates.
- Send teammate requests.
- Accept or reject teammate requests.
- Manage teammate relationships.
- Connect with students for collaboration.

### 5. 📝 Social Feed
- Create and share posts.
- Share text and images.
- Like posts.
- Comment on posts.
- Explore content shared by other students.

### 6. 📚 Blogging Platform
- Create and publish blogs.
- Read articles written by students.
- Like blog posts.
- Comment on articles.
- Browse educational and technical content.

### 7. 💬 Private Chat System
- Communicate with other students.
- Send and receive messages.
- View message timestamps.
- Track message delivery and read status.
- Reply to specific messages.
- Forward messages.
- Pin important messages.
- Delete individual messages.
- Search messages within conversations.

### 8. 📎 File and Media Sharing
- Share images.
- Upload documents such as PDF, Word, and Excel files.
- Share audio files.
- Access shared files through a media gallery.
- Download shared media.

### 9. 🛡️ Chat Management
- Block and unblock users.
- Clear conversations.
- Pin important chats.
- Display unread message counts.
- Sort conversations by recent activity.
- View message information and timestamps.

### 10. 📱 Responsive UI
- Modern user interface.
- Responsive chat layout.
- Desktop, tablet, and mobile support.
- Interactive UI components.

## 🛠️ Technologies Used

### Frontend

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| TypeScript | Type-safe JavaScript |
| Vite | Development server and build tool |
| Tailwind CSS | Styling |
| Shadcn UI | UI components |
| Radix UI | Accessible UI primitives |
| React Router | Client-side routing |
| React Query | Server state management |
| React Hook Form | Form handling |
| Zod | Data validation |
| Lucide React | Icons |

### Backend

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API development |
| Uvicorn | ASGI server |
| Psycopg | PostgreSQL connectivity |
| PostgreSQL | Database |
| JWT | Authentication |
| Bcrypt | Password hashing |
| Pydantic | Request validation |
| Python-dotenv | Environment configuration |

## 🏗️ Application Architecture

```text
                 STUDENT CONNECT HUB
                         |
          +--------------+--------------+
          |                             |
      FRONTEND                       BACKEND
          |                             |
    React + TypeScript              FastAPI
          |                             |
       Vite UI                    REST APIs
          |                             |
          +-------------+---------------+
                        |
                   PostgreSQL
                        |
             Persistent Application Data
```

## 📂 Project Structure

```text
student-connect-hub/
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── .env
│
├── database/
│   └── schema.sql
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── lib/
│   │   └── ...
│   │
│   ├── package.json
│   ├── vite.config.ts
│   └── ...
│
├── CHATROOM_FEATURES.md
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Install the following before running the application:

- Node.js (LTS recommended)
- npm
- Python 3.10 or newer
- PostgreSQL
- Git
- VS Code (recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/Durva9/student-connect-hub.git
```

Navigate to the project:

```bash
cd student-connect-hub
```

### Step 2: Configure PostgreSQL Database

Open PostgreSQL or pgAdmin and create a database:

```sql
CREATE DATABASE student_connect;
```

Run the database schema from the project root:

```bash
psql -U postgres -d student_connect -f database/schema.sql
```

This creates the required database tables for:

- Users
- Profiles
- Posts
- Blogs
- Likes and comments
- Teammate requests
- Chat messages
- Chat management

### Step 3: Configure Backend Environment

Navigate to the backend directory:

```bash
cd backend
```

Create a `.env` file:

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=yourpassword
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=student_connect

JWT_SECRET=your-long-random-secret-key
JWT_EXPIRE_MINUTES=10080
```

Replace the database credentials with your local PostgreSQL configuration.

### Step 4: Install Backend Dependencies

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

### Step 5: Start Backend Server

Run the following command inside the backend directory:

```bash
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Backend server:

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

Health check:

```text
http://127.0.0.1:8000/api/health
```

### Step 6: Install Frontend Dependencies

Open a new terminal and navigate to the frontend directory:

```bash
cd student-connect-hub/frontend
```

Install dependencies:

```bash
npm install
```

### Step 7: Start Frontend Server

Run:

```bash
npm run dev
```

The frontend development server will start at:

```text
http://localhost:5173
```

Open this URL in your browser to access Student Connect Hub.

**Important:** Keep both the backend and frontend terminals running while using the application.

The Vite development configuration automatically forwards `/api` requests to the backend at `http://127.0.0.1:8000`.

## 🚀 How to Use

1. Open the application in your browser.
2. Register a new student account.
3. Log in using your credentials.
4. Create your student profile.
5. Explore the student directory.
6. Search for students based on academic interests and skills.
7. Send teammate requests to potential collaborators.
8. Create posts and share ideas.
9. Publish blogs and read articles.
10. Start private conversations with other students.
11. Share documents, images, and other supported media in chats.

## 🗄️ Database

The application uses PostgreSQL for storing persistent application data.

Major database tables include:

| Table | Purpose |
|---|---|
| users | User authentication details |
| profiles | Student profile information |
| posts | Social feed posts |
| post_likes | Post likes |
| post_comments | Post comments |
| blogs | Published articles |
| blog_likes | Blog likes |
| blog_comments | Blog comments |
| teammate_requests | Collaboration requests |
| chat_messages | Private messages |
| chat_known_peers | Known chat contacts |
| chat_message_hidden | Hidden messages |
| chat_blocks | Blocked users |

## 🔌 Backend API

The backend exposes REST API endpoints through FastAPI.

Some important endpoints include:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/health` | GET | Check API health |
| `/api/auth/register` | POST | Register a student |
| `/api/auth/login` | POST | Authenticate a student |
| `/api/profile` | GET | Retrieve profile |
| `/api/profile` | PUT | Update profile |
| `/api/profiles/search` | GET | Search students |
| `/api/profiles/public/{user_id}` | GET | View public profile |
| `/api/teammate-requests` | POST | Send teammate request |

For the complete list of API endpoints, visit:

```text
http://127.0.0.1:8000/docs
```

## 🧪 Development Commands

### Frontend

Start development server:

```bash
npm run dev
```

Create production build:

```bash
npm run build
```

Run linting:

```bash
npm run lint
```

Run tests:

```bash
npm run test
```

### Backend

Start backend:

```bash
python -m uvicorn main:app --reload --port 8000
```

## ⚠️ Troubleshooting

### 1. PostgreSQL Connection Error

Check:
- PostgreSQL service is running.
- Database `student_connect` exists.
- Credentials in `backend/.env` are correct.
- Database schema has been executed.

### 2. Backend Dependency Error

Activate your virtual environment and run:

```bash
pip install -r requirements.txt
```

### 3. Frontend Dependency Error

Navigate to the frontend directory:

```bash
npm install
```

### 4. API Connection Error

Make sure:
- Backend is running on port 8000.
- Frontend is running on port 5173.
- Vite API proxy is configured correctly.

### 5. Port Already in Use

If port 5173 or 8000 is occupied, stop the other process or configure an alternative port.

## 🔐 Security Considerations

- Passwords are hashed using Bcrypt.
- JWT tokens are used for authenticated requests.
- Database credentials should be kept in environment variables.
- Never commit `.env` files or production secrets.
- Use a strong JWT secret in production.
- Configure CORS appropriately before deployment.
- Use HTTPS when deploying the application.

## 🎯 Learning Outcomes

This project demonstrates practical knowledge of:

- Full-stack web development.
- React and TypeScript.
- Python backend development.
- REST API development using FastAPI.
- PostgreSQL database management.
- JWT authentication.
- Password hashing and security.
- Social networking application development.
- Chat and messaging systems.
- Database design and relationships.
- Responsive frontend development.

## 🔮 Future Enhancements

Potential improvements include:

- Real-time messaging using WebSockets.
- Push notifications.
- Advanced teammate recommendation system.
- Group chat and project workspaces.
- Video and voice calling.
- Improved media storage and management.
- Cloud deployment.
- Advanced student search and filtering.

## 📜 License

This repository does not currently specify a license. Please contact the repository owner before redistributing or reusing the project.

---

**Project Name:** Student Connect Hub

**Project Type:** Full-Stack Web Application

**Frontend:** React, TypeScript, Vite

**Backend:** Python, FastAPI

**Database:** PostgreSQL

**Purpose:** Student Networking, Communication and Collaboration Platform
