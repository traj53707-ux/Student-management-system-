# Student Management System

A beginner-friendly web application to manage student records (CRUD) built with **Node.js, Express.js, MongoDB (Mongoose)** and a **Bootstrap 5** frontend.

## Features
- Dashboard with total students and students per department
- Add, view, edit and delete students (delete asks for confirmation)
- Search by name or student ID, filter by department
- Form validation (browser + server), success/error messages
- Loading spinner and empty-state message
- Responsive layout (sidebar turns into a top bar on phones)
- RESTful JSON API with proper HTTP status codes

## Technology stack
| Part | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript, Bootstrap 5 |
| Backend | Node.js, Express.js |
| Database | MongoDB with Mongoose |
| API testing | Postman |

## Folder structure
```
student-management-system/
├── config/db.js                  # MongoDB connection
├── controllers/studentController.js  # CRUD logic
├── middleware/errorHandler.js    # 404 + error handling
├── models/Student.js             # Mongoose schema
├── routes/studentRoutes.js       # API routes
├── public/                       # Frontend
│   ├── index.html
│   ├── css/style.css
│   └── js/app.js
├── postman/                      # Importable Postman collection
├── sample-students.json          # Sample data
├── seed.js                       # Loads sample data
├── server.js                     # Entry point
├── package.json
├── .env.example
└── README.md
```

## Installation
1. Install [Node.js](https://nodejs.org) (v18 or newer) and VS Code.
2. Open the project folder in VS Code, then in the terminal run:
   ```bash
   npm install
   ```

## MongoDB setup
**Option A: Local MongoDB**
1. Install MongoDB Community Server and start it (Windows: it runs as a service; Mac/Linux: `mongod`).
2. Use `MONGO_URI=mongodb://127.0.0.1:27017/student_management`.

**Option B: MongoDB Atlas (free cloud)**
1. Create a free cluster at mongodb.com/atlas and a database user.
2. Under Network Access, allow your IP address.
3. Click Connect > Drivers and copy the connection string into `MONGO_URI` (replace `<username>` and `<password>`).

## Environment variables
Copy `.env.example` to `.env` (a default `.env` is already included for local MongoDB):
```
PORT=3000
MONGO_URI=mongodb://127.0.0.1:27017/student_management
```
`.env` is listed in `.gitignore`, so credentials are never committed or exposed to frontend code.

## Start the server
```bash
npm run seed    # optional: loads 10 sample students (deletes existing students!)
npm start       # or: npm run dev (auto-restart with nodemon)
```
Open **http://localhost:3000** in the browser.

## API endpoints
| Method | Endpoint | Purpose | Success code |
|---|---|---|---|
| POST | /api/students | Create a student | 201 |
| GET | /api/students | Get all (optional `?search=` and `?department=`) | 200 |
| GET | /api/students/:id | Get one student | 200 |
| PUT | /api/students/:id | Update a student | 200 |
| DELETE | /api/students/:id | Delete a student | 200 |

Error codes: `400` validation / invalid ID, `404` student not found, `409` duplicate student ID or email, `500` server error.

## Testing with Postman
1. Start the server.
2. In Postman choose **Import** and select `postman/Student-Management-System.postman_collection.json`.
3. Run **Create student**, copy the `_id` from the response into the collection variable `studentId`, then run Get one, Update and Delete.

### Sample request: POST /api/students
```json
{
  "studentId": "CS2021011",
  "name": "Ishaan Rao",
  "email": "ishaan.rao@example.com",
  "phone": "9876543220",
  "department": "Computer Science",
  "course": "B.Tech CSE",
  "semester": 3,
  "dob": "2004-06-12"
}
```

### Sample response: 201 Created
```json
{
  "success": true,
  "message": "Student created successfully",
  "data": {
    "_id": "665f1c2e9b1d4a0012ab34cd",
    "studentId": "CS2021011",
    "name": "Ishaan Rao",
    "email": "ishaan.rao@example.com",
    "phone": "9876543220",
    "department": "Computer Science",
    "course": "B.Tech CSE",
    "semester": 3,
    "dob": "2004-06-12T00:00:00.000Z",
    "createdAt": "2026-12-07T10:00:00.000Z",
    "updatedAt": "2026-12-07T10:00:00.000Z"
  }
}
```

### Sample error: 409 Conflict (duplicate email)
```json
{ "success": false, "message": "Email already exists", "errors": ["Email already exists"] }
```

## How CRUD works
- **Create**: the Add Student form sends `POST /api/students`. `Student.create()` validates and saves the document.
- **Read**: the dashboard calls `GET /api/students` (list, with search/filter) and `GET /api/students/:id` (details and edit form). `Student.find()` / `findById()`.
- **Update**: the Edit form sends `PUT /api/students/:id`. `findByIdAndUpdate()` with `runValidators: true` keeps validation active.
- **Delete**: after the confirmation dialog, `DELETE /api/students/:id` runs `findByIdAndDelete()`.

Every change is stored in MongoDB, so data stays after refreshing the page or restarting the server.

## Troubleshooting
- **MongoDB connection failed**: MongoDB is not running, or `MONGO_URI` is wrong.
- **Port already in use**: change `PORT` in `.env`.
- **Page looks unstyled**: Bootstrap loads from a CDN, so you need internet access.
