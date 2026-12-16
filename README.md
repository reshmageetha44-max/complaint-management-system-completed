# Complaint Management System – Full Stack

A full-stack web application that allows users to submit and track complaints while support staff manage complaint resolution through a structured workflow.

The application is built using **React, Spring Boot, MongoDB Atlas, and JWT Authentication** and is deployed using Vercel and Render.

## Live Application

- **Frontend:** https://complaint-management-frontend-delta.vercel.app
- **Backend:** https://complaint-management-system-completed.onrender.com/

## Project Overview

The Complaint Management System provides a centralized platform for handling complaints efficiently. Users can register, log in, submit complaints, track their status, and provide feedback after resolution.

Support staff can view submitted complaints, update their status, and monitor complaint activity.

## Technologies Used

| Layer | Technologies |
|---|---|
| Frontend | React 18, Vite, React Router |
| API Communication | Axios, REST API |
| Backend | Java 17, Spring Boot 3.4.2 |
| Database | MongoDB Atlas |
| Authentication | Spring Security, JWT |
| Build Tool | Maven |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |
| Development Tools | VS Code, Git, GitHub |

## Project Structure

```text
complaint-management-fullstack/
│
├── backend-main/
│   └── backend/
│       ├── src/
│       │   └── main/
│       │       ├── java/
│       │       └── resources/
│       ├── pom.xml
│       └── Dockerfile
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api.js
│   │   ├── components/
│   │   └── pages/
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

## User Roles

### 1. USER

- Register and log in.
- Submit new complaints.
- View submitted complaints.
- Track complaint status.
- Submit feedback after a complaint is closed.

### 2. SUPPORT

- Log in to the support dashboard.
- View submitted complaints.
- Manage complaint status.
- View complaint activity and audit history.

Public registration creates USER accounts. To create the initial SUPPORT account, an administrator must promote an existing account through MongoDB Atlas.

## Main Features

- User registration and login.
- JWT-based authentication.
- Role-based access control.
- Complaint submission and tracking.
- Support dashboard.
- Complaint status management.
- Feedback submission after complaint closure.
- Duplicate feedback prevention.
- Complaint audit history.
- MongoDB Atlas data persistence.
- REST API integration.

## Complaint Workflow

```text
OPEN
  |
  v
IN_PROGRESS
  |
  v
CLOSED
  |
  v
USER FEEDBACK
```

The backend enforces valid complaint status transitions and feedback eligibility.

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | User login |
| GET | `/api/auth/csrf` | CSRF status endpoint |

### User Complaints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/complaints` | Submit a complaint |
| GET | `/api/complaints/my` | View user's complaints |

### Support

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/support/complaints` | View all complaints |
| PATCH | `/api/support/complaints/{id}/status` | Update complaint status |

### Feedback

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/feedback/complaints/{complaintId}` | Submit complaint feedback |

Authenticated endpoints require a JWT Bearer token.

## Database Configuration

The application uses **MongoDB Atlas** for persistent storage.

Database name:

```text
complaint_management
```

The MongoDB connection string is configured through the `MONGODB_URI` environment variable.

Never commit actual database credentials or JWT secrets to GitHub.

## Run the Project Locally

### Prerequisites

- Java 17
- Node.js and npm
- MongoDB Atlas account
- VS Code
- Git

### 1. Clone the Repository

```powershell
git clone https://github.com/reshmageetha44-max/complaint-management-system-completed.git
cd complaint-management-system-completed
```

### 2. Start the Backend

Open PowerShell:

```powershell
cd backend-main\backend
```

Configure environment variables:

```powershell
$env:MONGODB_URI="YOUR_MONGODB_ATLAS_CONNECTION_STRING"
$env:JWT_SECRET="YOUR_BASE64_SECRET"
$env:JWT_EXPIRATION_MS="86400000"
$env:DEFAULT_SLA_HOURS="48"
$env:CORS_ALLOWED_ORIGINS="http://localhost:5173"
```

Run Spring Boot:

```powershell
.\mvnw.cmd spring-boot:run
```

Backend URL:

http://localhost:8080

### 3. Start the Frontend

Open a second PowerShell terminal:

```powershell
cd frontend
```

Install dependencies:

```powershell
npm.cmd install
```

Configure the local API URL in a `.env` file:

```properties
VITE_API_BASE_URL=http://localhost:8080/api
```

Start the React application:

```powershell
npm.cmd run dev
```

Frontend URL:

http://localhost:5173

## SUPPORT Account Setup

Public registration intentionally creates USER accounts only.

To promote an account to SUPPORT:

1. Open MongoDB Atlas.
2. Select the `complaint_management` database.
3. Open the `users` collection.
4. Find the account using its email address.
5. Change its `role` field from `USER` to `SUPPORT`.
6. Log in again to obtain a fresh JWT containing the updated role.

Never expose role selection in public registration.

## Environment Variables

| Variable | Purpose |
|---|---|
| `MONGODB_URI` | MongoDB Atlas connection |
| `JWT_SECRET` | JWT signing secret |
| `JWT_EXPIRATION_MS` | JWT expiration duration |
| `DEFAULT_SLA_HOURS` | Default complaint SLA |
| `CORS_ALLOWED_ORIGINS` | Permitted frontend origins |
| `VITE_API_BASE_URL` | Frontend backend API URL |

Production environment variables are configured separately in Vercel and Render.

## Deployment

### Frontend – Vercel

- Repository: GitHub
- Root directory: `frontend`
- Framework: Vite
- Build command: `npm run build`
- Output directory: `dist`
- Production API URL: `https://complaint-management-system-completed.onrender.com/api`

### Backend – Render

- Runtime: Docker
- Root directory: `backend-main/backend`
- Java version: 17
- Database: MongoDB Atlas

Configure `CORS_ALLOWED_ORIGINS` with the deployed Vercel production domain.

## Testing Performed

- USER registration and login.
- SUPPORT login.
- Complaint submission.
- Viewing submitted complaints.
- Support complaint management.
- Status transitions from OPEN to IN_PROGRESS to CLOSED.
- Feedback submission after complaint closure.
- Duplicate feedback prevention.
- Role-based access control.

## Skills Learned

- Java and Spring Boot backend development.
- Building RESTful APIs.
- React component-based frontend development.
- Connecting frontend and backend applications.
- MongoDB Atlas database integration.
- JWT authentication and role-based authorization.
- API testing and debugging.
- Git and GitHub version control.
- Deploying full-stack applications using Vercel and Render.
- Configuring environment variables and CORS.

## Author

Developed as a full-stack application project using React, Spring Boot, and MongoDB.