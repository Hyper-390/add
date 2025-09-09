# Todo App Backend

A robust Node.js backend API for a Todo application built with Express, TypeScript, and MongoDB.

## Features

- **Authentication**: JWT-based authentication with bcrypt password hashing
- **Task Management**: Complete CRUD operations for tasks
- **Data Validation**: Comprehensive input validation
- **Security**: Helmet, CORS, and rate limiting protection
- **Database**: MongoDB with Mongoose ODM
- **TypeScript**: Full TypeScript support with type safety

## Quick Start

1. **Install Dependencies**
```bash
npm install
```

2. **Environment Setup**
Copy `.env.example` to `.env` and update the values:
```bash
cp .env.example .env
```

Required environment variables:
- `MONGO_URI`: Your MongoDB connection string
- `JWT_SECRET`: A secure secret key for JWT tokens
- `PORT`: Server port (default: 5000)
- `FRONTEND_URL`: Frontend URL for CORS (default: http://localhost:5173)

3. **Start Development Server**
```bash
npm run dev
```

The server will start on http://localhost:5000

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user

### Tasks (Protected Routes)
- `GET /api/tasks` - Get all user tasks
- `POST /api/tasks` - Create a new task
- `PUT /api/tasks/:id` - Update a task
- `DELETE /api/tasks/:id` - Delete a task
- `GET /api/tasks/stats` - Get task statistics

### Health Check
- `GET /api/health` - Server health status

## Project Structure

```
backend/
├── src/
│   ├── config/          # Database configuration
│   ├── controllers/     # Route controllers
│   ├── middleware/      # Custom middleware
│   ├── models/          # Mongoose models
│   ├── routes/          # API routes
│   ├── types/           # TypeScript type definitions
│   ├── utils/           # Utility functions
│   └── server.ts        # Main server file
├── package.json
├── tsconfig.json
└── .env.example
```

## Database Models

### User Model
```typescript
{
  username: string;
  email: string;
  passwordHash: string;
  timestamps: true;
}
```

### Task Model
```typescript
{
  userId: ObjectId;
  title: string;
  description?: string;
  status: 'pending' | 'in-progress' | 'completed';
  priority: 'low' | 'medium' | 'high';
  dueDate?: Date;
  category?: string;
  tags?: string[];
  timestamps: true;
}
```

## Scripts

- `npm run dev` - Start development server with nodemon
- `npm run build` - Build TypeScript to JavaScript
- `npm start` - Start production server