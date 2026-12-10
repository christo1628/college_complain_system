# College Complaint Management System

A secure, database-backed complaint management platform for students and college administrators.

The system allows students to submit complaints, verify complaint routing, track complaint status, and receive updates. Administrators can view and manage complaints assigned to their responsible authority.

---

## 1. Project Overview

The College Complaint Management System is designed around four major principles:

1. **Student-friendly complaint submission**
2. **Database-backed complaint routing**
3. **Role-based administrative access**
4. **Auditable complaint lifecycle management**

The application is divided into:

- React frontend
- Node.js/Express backend
- MongoDB database
- Optional Python text-processing service

---

## 2. Technology Stack

### Frontend

- React
- TypeScript
- Vite
- React Router
- Axios
- CSS

### Backend

- Node.js
- Express
- MongoDB
- Mongoose
- JWT
- bcryptjs
- Zod
- Helmet
- CORS
- Express Rate Limit

### Optional Python Service

- Python 3.11+
- Python standard library

### Deployment

- Docker
- Docker Compose
- Nginx
- MongoDB

---

## 3. Main User Roles

### Student

Students can:

- Create an account
- Log in
- Manage their profile
- Submit complaints
- Verify complaint routing
- View their complaints
- View complaint status
- View complaint history
- Receive notifications

### Administrator

Administrators can:

- Create an administrator account
- Log in
- Manage their profile
- View complaints assigned to their authority
- View complaint details
- Add remarks
- Update complaint status
- Reassign complaints where authorized
- View complaint history
- Receive notifications

---

## 4. Student Registration

Student registration collects:

- Name
- PRN
- Password
- Student type

Student types:

### Dayscholar

Additional information:

- Bus number

### Hosteler

Additional information:

- Gender
- Hostel

Female hostels:

- Devasagayam
- Therasa

Male hostels:

- Cicily
- Sofia
- Francis
- Alfonsa

The backend validates the relationship between gender and hostel.

---

## 5. Administrator Registration

Administrator registration collects:

- Name
- Employee number
- Gmail ID
- Password
- Department
- Authority

Supported authorities:

- CEO
- CFO
- Dean
- Dean Coordinator
- Canteen Manager
- Hostel Manager
- Transport Manager
- Academic Coordinator
- IT Manager
- Administration

Administrator access is protected by backend role-based authorization.

---

## 6. Complaint Categories

The system supports:

- Hostel
- Mess
- Classroom
- Canteen
- Transport / Bus
- Academic
- Infrastructure
- Cleanliness
- Security
- Electricity
- Water
- Internet
- Other

Each category has database-backed routing information.

---

## 7. Complaint Routing

Complaint routing is not trusted from the frontend.

The process is:

```text
Student selects category
        ↓
Backend retrieves category
        ↓
Backend determines responsible authority
        ↓
Student sees routing preview
        ↓
Student verifies routing
        ↓
Backend independently verifies routing
        ↓
Complaint is created
```

The backend remains the source of truth for routing.

---

## 8. Complaint Lifecycle

Complaints use the following statuses:

```text
submitted
    ↓
under_review
    ↓
in_progress
    ↓
resolved
```

A complaint can also be:

```text
rejected
```

The backend validates allowed status transitions.

---

## 9. Complaint ID

Every complaint receives a human-readable identifier.

Format:

```text
CMP-YYYYMMDD-XXXXXX
```

Example:

```text
CMP-20260927-A7K92P
```

The MongoDB document ID remains separate from the human-readable complaint ID.

---

## 10. Audit Logging

Important actions are recorded in the audit log.

Examples include:

- Student registration
- Administrator registration
- Login
- Logout
- Complaint creation
- Routing verification
- Complaint view
- Status changes
- Remarks
- Reassignment
- Resolution
- Rejection

Audit records can include:

- Actor
- Actor role
- Action
- Complaint
- Previous status
- New status
- IP address
- User agent
- Timestamp

---

## 11. Project Structure

```text
college-complaint-system/
│
├── frontend/
│
├── backend/
│   ├── node-api/
│   └── python-service/
│
├── database/
│
├── docs/
│
├── docker/
│
├── docker-compose.yml
│
├── README.md
│
└── .gitignore
```

---

## 12. Backend Structure

```text
backend/node-api/
│
├── config/
├── models/
├── controllers/
├── routes/
├── middleware/
├── services/
├── validators/
├── utils/
├── seed/
│
├── server.js
├── package.json
└── .env
```

The backend follows a layered architecture:

```text
Routes
  ↓
Middleware
  ↓
Controllers
  ↓
Services
  ↓
Models
  ↓
MongoDB
```

Business rules remain in services rather than being duplicated across routes or frontend components.

---

## 13. Frontend Structure

```text
frontend/src/
│
├── assets/
├── components/
├── pages/
├── layouts/
├── routes/
├── services/
├── hooks/
├── context/
├── types/
├── constants/
├── styles/
│
├── App.tsx
└── main.tsx
```

The frontend is responsible for:

- User interface
- Navigation
- Form interaction
- API communication
- Client-side validation
- Displaying server responses

The frontend is **not** the authority for security-sensitive decisions.

---

## 14. Security Architecture

The application uses several security mechanisms.

### Password security

Passwords are hashed using bcrypt.

Passwords are never stored as plaintext.

### Authentication

Authentication uses:

```text
JWT
+
Secure HTTP-only cookie
```

### Authorization

Backend role checks determine whether a user may access an operation.

Roles:

```text
student
admin
```

### Validation

Request data is validated using Zod.

### HTTP security

Helmet is enabled.

### Rate limiting

Authentication-sensitive API endpoints are protected against excessive requests.

### CORS

The backend restricts requests according to the configured frontend origin.

### Database

MongoDB is the persistent source of application data.

---

## 15. Development Requirements

Recommended:

```text
Node.js 22+
npm 10+
MongoDB 8+
Python 3.11+
Docker Desktop
```

---

## 16. Local Backend Setup

Navigate to:

```powershell
cd C:\Users\Christo\Documents\mithun\college-complaint-system\backend\node-api
```

Install dependencies:

```powershell
npm install
```

Make sure `.env` contains valid configuration.

Example:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/college_complaints
JWT_SECRET=CHANGE_THIS_TO_A_LONG_RANDOM_SECRET_KEY
JWT_EXPIRES_IN=1d
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
```

Start development server:

```powershell
npm run dev
```

---

## 17. Database Seeding

Seed authorities and categories using:

```powershell
node seed/seedDatabase.js
```

The seed process is designed to be idempotent.

Running it again should update or preserve the intended seed records rather than blindly creating duplicates.

---

## 18. Frontend Setup

Navigate to:

```powershell
cd C:\Users\Christo\Documents\mithun\college-complaint-system\frontend
```

Install dependencies:

```powershell
npm install
```

Start the development server:

```powershell
npm run dev
```

The Vite development server normally runs at:

```text
http://localhost:5173
```

---

## 19. Backend Health Check

Once the backend is running:

```text
http://localhost:5000/api/health
```

The endpoint should report that the API is running.

---

## 20. Python Service

The Python service is optional.

Navigate to:

```powershell
cd C:\Users\Christo\Documents\mithun\college-complaint-system\backend\python-service
```

Run:

```powershell
python main.py
```

Health endpoint:

```text
http://127.0.0.1:8000/health
```

Text analysis endpoint:

```text
POST /api/text/analyze
```

The Python service is not required for the core complaint-management workflow.

---

## 21. Docker Development

From the project root:

```powershell
cd C:\Users\Christo\Documents\mithun\college-complaint-system
```

Before starting the production-style Docker stack, provide a strong JWT secret.

PowerShell example:

```powershell
$env:JWT_SECRET="replace-with-a-long-random-production-secret"
```

Start the services:

```powershell
docker compose up --build
```

Stop the services:

```powershell
docker compose down
```

Stop services while preserving MongoDB volume:

```powershell
docker compose down
```

Do not use:

```powershell
docker compose down -v
```

unless you intentionally want to remove the MongoDB Docker volume and its stored data.

---

## 22. Docker Services

The Docker Compose stack contains:

```text
frontend
    Port 80

backend
    Port 5000

mongodb
    Port 27017

python-service
    Port 8000
```

Internal communication uses Docker service names.

For example:

```text
backend → mongodb:27017
```

---

## 23. Data Persistence

MongoDB data is stored in the Docker volume:

```text
college-complaint-mongodb-data
```

Application data should not be stored in application memory.

MongoDB remains the source of truth for:

- Students
- Administrators
- Complaints
- Authorities
- Categories
- Audit logs
- Notifications

---

## 24. API Design

The backend API is organized around:

```text
/api/auth
/api/students
/api/admin
/api/complaints
```

Authentication and authorization are enforced by backend middleware.

The frontend should never assume that hiding a UI element provides security.

---

## 25. Complaint Routing Security

Complaint routing must be independently verified by the backend.

A client cannot safely submit:

```json
{
  "responsibleAuthority": "some-admin-id"
}
```

and expect the backend to trust it.

Instead, the backend derives the responsible authority from the database-backed category configuration.

This prevents a modified frontend request from redirecting complaints to an unauthorized authority.

---

## 26. Development Workflow

Recommended implementation order:

```text
1. Project configuration
2. MongoDB configuration
3. Database models
4. Authentication
5. Authorization
6. Complaint routing
7. Complaint APIs
8. Admin APIs
9. React application integration
10. Student interface
11. Admin interface
12. Visual design
13. Testing
14. Security verification
15. Deployment
```

---

## 27. Testing Strategy

Testing should include:

### Backend

- Model validation
- Authentication
- Password hashing
- JWT authentication
- Role authorization
- Complaint routing
- Complaint creation
- Status transitions
- Admin access control
- Audit logging
- Notification creation

### Frontend

- Routing
- Authentication state
- Protected routes
- Student flows
- Admin flows
- Form validation
- API error handling

### Integration

```text
Frontend
   ↓
Node API
   ↓
MongoDB
```

The complete workflow should be tested rather than testing the frontend in isolation.

---

## 28. Important Security Rule

The frontend must never be treated as a trusted security boundary.

For every protected operation:

```text
Browser request
      ↓
Authentication check
      ↓
Role check
      ↓
Resource ownership/authority check
      ↓
Validation
      ↓
Business logic
      ↓
Database
```

---

## 29. Production Considerations

Before production deployment:

- Replace development JWT secrets.
- Use HTTPS.
- Configure secure cookies.
- Configure the correct frontend origin.
- Restrict MongoDB network access.
- Review rate limits.
- Review CORS.
- Disable development error details.
- Configure production logging.
- Back up MongoDB.
- Test authentication expiration.
- Test authorization boundaries.
- Test complaint-routing integrity.
- Review audit logs.
- Run frontend and backend production builds.

---

## 30. Current Development Status

The project currently contains:

- Backend architecture
- MongoDB models
- Authentication services
- Complaint services
- Routing services
- Audit logging
- Notification model/service
- API routes
- Frontend type definitions
- Frontend services
- Authentication context
- Protected routes
- Student/admin layouts
- Reusable UI components
- Docker configuration
- Optional Python text-processing service

The next phase is **integration and verification**.

Existing code should be compiled and tested before adding more functionality.

---

## 31. Important Rule for Future Development

Do not bypass the established architecture by placing business logic directly into UI components.

Prefer:

```text
Component
    ↓
Hook / Service
    ↓
API
    ↓
Controller
    ↓
Service
    ↓
Model
    ↓
MongoDB
```

This keeps the system maintainable and makes authorization and validation enforceable on the server.

---

## License

This project is currently intended for educational and institutional use.