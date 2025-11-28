TaskFlow - Employee Task Tracker (Starter)

Quick start:

1. Backend
   cd backend
   npm install
   cp .env.example .env
   # edit .env and set MONGO_URI (use local MongoDB or MongoDB Atlas)
   npm run dev
   # optional: create some employees via POST /api/employees or use MongoDB GUI

2. Frontend
   cd frontend
   npm install
   cp .env.example .env
   npm run dev
   # open the URL printed by Vite (usually http://localhost:5173)

API endpoints:
GET /api/employees
POST /api/employees
GET /api/tasks
POST /api/tasks
PUT /api/tasks/:id
