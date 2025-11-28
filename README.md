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

Setup Steps:
1. Setup Steps
Backend:
 • Go to backend folder
 • Run: npm install
 • Create .env with PORT=5000 and your MongoDB Atlas MONGO_URI
 • Start server: npm run dev
Frontend:
 • Go to frontend folder
 • Run: npm install
 • Create .env with VITE_API_URL=http://localhost:5000/api
 • Start UI: npm run dev
2. Tech Stack Used
 • Frontend: React (Vite), HTML, CSS
 • Backend: Node.js, Express
 • Database: MongoDB Atlas
3. Features Implemented
 • Dashboard (Task Stats)
 • Employee List + Filter
 • Task List + Status Filter
 • Add Task Form
4. Bonus Features
 • Clean UI/UX with custom styling
 • Status Color Badges
 • Reusable API service
5. Submission Requirements
 • Complete fullstack implementation
 • Code pushed to GitHub
 • README included
