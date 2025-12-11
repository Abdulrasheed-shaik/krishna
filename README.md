# Admin Platform

A full-stack admin management system with role-based access control.

## Features

- **Authentication**: Login and Register system with JWT
- **User Management**: Create, Read, Update, Delete users with role assignment
- **Task Management**: Create, Read, Update, Delete tasks
- **Role Management**: Create roles with granular CRUD permissions
- **Access Control**: New users have no access until admin grants it
- **Role-Based Permissions**: Fine-grained permissions for Tasks, Roles, and Users

## Tech Stack

### Backend
- Express.js
- MongoDB with Mongoose
- JWT for authentication
- bcryptjs for password encryption
- MVC architecture

### Frontend
- React + TypeScript
- Vite
- React Router
- Axios
- CSS (no frameworks)

## Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (running locally or connection string)

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file:
```bash
PORT=5000
MONGODB_URI=mongodb://localhost:27017/admin_platform
JWT_SECRET=your_jwt_secret_key_here_change_in_production
JWT_EXPIRE=7d
```

4. Create admin user:
```bash
node scripts/createAdmin.js
```

5. Start the server:
```bash
npm run dev
```

Backend will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file:
```bash
VITE_API_URL=http://localhost:5000/api
```

4. Start the development server:
```bash
npm run dev
```

Frontend will run on `http://localhost:5173`

## Default Admin Credentials

- **Email**: admin@admin.com
- **Password**: admin123

**Important**: Change the admin password after first login!

## Usage

1. Login with admin credentials
2. Create roles with specific permissions (e.g., Manager role with create/update permissions)
3. Create users and assign roles
4. Grant access to users
5. Create and manage tasks
6. Users can only access features based on their role permissions

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Get current user

### Users
- `GET /api/users` - Get all users
- `GET /api/users/:id` - Get single user
- `POST /api/users` - Create user
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user

### Tasks
- `GET /api/tasks` - Get all tasks
- `GET /api/tasks/:id` - Get single task
- `POST /api/tasks` - Create task
- `PUT /api/tasks/:id` - Update task
- `DELETE /api/tasks/:id` - Delete task

### Roles
- `GET /api/roles` - Get all roles
- `GET /api/roles/:id` - Get single role
- `POST /api/roles` - Create role
- `PUT /api/roles/:id` - Update role
- `DELETE /api/roles/:id` - Delete role

All endpoints (except auth) require authentication token in the Authorization header:
```
Authorization: Bearer <token>
```

## Project Structure

```
.
├── backend/
│   ├── controllers/    # Request handlers
│   ├── models/         # Database models
│   ├── routes/         # API routes
│   ├── middleware/     # Auth & permission middleware
│   ├── scripts/        # Utility scripts (createAdmin)
│   └── server.js       # Entry point
│
└── frontend/
    ├── src/
    │   ├── components/  # Reusable components
    │   ├── context/     # React context
    │   ├── pages/       # Page components
    │   ├── services/    # API services
    │   └── App.tsx      # Main app
    └── package.json
```

## License

ISC

