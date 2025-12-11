# Quick Start Guide

## Prerequisites
- Node.js installed
- MongoDB running (local or remote)

## Step 1: Backend Setup

```bash
cd backend
npm install
```

Create `.env` file:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/admin_platform
JWT_SECRET=your_secret_key_change_in_production
JWT_EXPIRE=7d
```

Create admin user:
```bash
node scripts/createAdmin.js
```

Start backend:
```bash
npm run dev
```

Backend runs on: http://localhost:5000

## Step 2: Frontend Setup

Open a new terminal:

```bash
cd frontend
npm install
```

Create `.env` file:
```
VITE_API_URL=http://localhost:5000/api
```

Start frontend:
```bash
npm run dev
```

Frontend runs on: http://localhost:5173

## Step 3: Login

1. Open http://localhost:5173
2. Login with:
   - Email: `admin@admin.com`
   - Password: `admin123`

## Step 4: Create Your First Role

1. Go to Roles page
2. Click "Create Role"
3. Enter role name (e.g., "Manager")
4. Set permissions:
   - Tasks: Create ✓, Update ✓, Delete ✓
   - Roles: Create ✓, Update ✓
   - Users: Create ✓, Update ✓
5. Click Create

## Step 5: Create a User

1. Go to Users page
2. Click "Create User"
3. Fill in user details
4. Assign the role you created
5. Check "Grant Access"
6. Click Create

## Step 6: Create Tasks

1. Go to Tasks page
2. Click "Create Task"
3. Fill in task details
4. Assign to a user (optional)
5. Click Create

## Notes

- New users have `hasAccess: false` by default
- Admin must grant access for users to use the platform
- Users can only perform actions based on their role permissions
- Admin has full access to everything

