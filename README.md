# Fullstack Todo Application

A modern, feature-rich todo application built with React, TypeScript, Node.js, Express, and MongoDB. Features include user authentication, task management, dark/light themes, and beautiful animations.

## Features

### Frontend
- **React + TypeScript**: Modern React application with full TypeScript support
- **Authentication**: Secure login/register with JWT tokens
- **Task Management**: Create, edit, delete, and organize tasks with priorities and due dates
- **Dashboard**: Overview with task statistics and completion rates
- **Dark/Light Theme**: Toggle between themes with system preference detection
- **Responsive Design**: Optimized for mobile, tablet, and desktop
- **Smooth Animations**: Framer Motion animations for enhanced user experience

### Backend
- **Node.js + Express**: RESTful API with TypeScript
- **MongoDB + Mongoose**: NoSQL database with schema validation
- **JWT Authentication**: Secure token-based authentication
- **Password Security**: bcrypt hashing for password protection
- **Input Validation**: Comprehensive validation and error handling
- **CORS & Security**: Helmet, rate limiting, and CORS protection

## Quick Start

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local installation or MongoDB Atlas account)

### Backend Setup

1. **Navigate to backend directory**
```bash
cd backend
```

2. **Install dependencies**
```bash
npm install
```

3. **Environment Configuration**
Copy `.env.example` to `.env` and configure:
```bash
cp .env.example .env
```

Update the `.env` file with your values:
```env
MONGO_URI=mongodb://localhost:27017/todoapp
JWT_SECRET=your-super-secret-jwt-key-here
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
```

4. **Start the backend server**
```bash
npm run dev
```

The backend will start on http://localhost:5000

### Frontend Setup

1. **Install dependencies** (from project root)
```bash
npm install
```

2. **Start the development server**
```bash
npm run dev
```

The frontend will start on http://localhost:5173

## Project Structure

```
├── src/                    # Frontend React application
│   ├── components/         # Reusable UI components
│   ├── contexts/          # React contexts (Auth, Theme)
│   ├── pages/             # Page components
│   ├── services/          # API service layer
│   ├── types/             # TypeScript type definitions
│   └── main.tsx           # Application entry point
├── backend/               # Backend Node.js application
│   ├── src/
│   │   ├── config/        # Database configuration
│   │   ├── controllers/   # Route controllers
│   │   ├── middleware/    # Custom middleware
│   │   ├── models/        # Mongoose models
│   │   ├── routes/        # API routes
│   │   ├── types/         # TypeScript types
│   │   ├── utils/         # Utility functions
│   │   └── server.ts      # Express server
│   └── package.json       # Backend dependencies
└── README.md
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login

### Tasks (Protected)
- `GET /api/tasks` - Get user tasks (with optional filters)
- `POST /api/tasks` - Create new task
- `PUT /api/tasks/:id` - Update task
- `DELETE /api/tasks/:id` - Delete task
- `GET /api/tasks/stats` - Get task statistics

### Health Check
- `GET /api/health` - Server health status

## Technologies Used

### Frontend
- React 18 with TypeScript
- React Router for navigation
- Tailwind CSS for styling
- Framer Motion for animations
- Context API for state management

### Backend
- Node.js with Express
- TypeScript for type safety
- MongoDB with Mongoose ODM
- JWT for authentication
- bcrypt for password hashing
- Helmet for security headers
- CORS for cross-origin requests
- Rate limiting for API protection

## Development

### Backend Development
```bash
cd backend
npm run dev        # Start with nodemon (auto-reload)
npm run build      # Build TypeScript
npm start          # Start production server
```

### Frontend Development
```bash
npm run dev        # Start Vite dev server
npm run build      # Build for production
npm run preview    # Preview production build
```

## MongoDB Setup

### Local MongoDB
1. Install MongoDB Community Edition
2. Start MongoDB service
3. Use connection string: `mongodb://localhost:27017/todoapp`

### MongoDB Atlas (Cloud)
1. Create account at [MongoDB Atlas](https://cloud.mongodb.com)
2. Create a new cluster
3. Get connection string and update `MONGO_URI` in `.env`

## Security Features

- Password hashing with bcrypt (12 salt rounds)
- JWT token authentication with 7-day expiration
- Rate limiting (100 requests per 15 minutes per IP)
- CORS protection
- Helmet security headers
- Input validation and sanitization
- MongoDB injection prevention

## Demo Account

For testing purposes, you can create an account with:
- Username: demo
- Email: demo@example.com
- Password: demo123

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.