# 3-Tier Web Application

A modern 3-tier web application with React.js frontend, Node.js/Express backend, and PostgreSQL database.

## Project Structure

```
3tier-app/
├── frontend/         # React.js frontend
├── backend/          # Node.js/Express backend
└── db/               # Database migrations and seeds
```

## Prerequisites

- Node.js (v14 or later)
- npm or yarn
- PostgreSQL (v12 or later)
- Git

## Getting Started

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the backend directory with the following content:
   ```env
   PORT=5000
   DB_USER=your_db_username
   DB_PASSWORD=your_db_password
   DB_NAME=3tier_app
   DB_HOST=localhost
   JWT_SECRET=your_jwt_secret
   ```

4. Start the backend server:
   ```bash
   npm run dev
   ```

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

### Database Setup

1. Make sure PostgreSQL is running
2. Create a new database named `3tier_app`
3. The backend will automatically create the necessary tables on startup

## Available Scripts

- `npm start` - Start the production server
- `npm run dev` - Start the development server with hot-reload
- `npm test` - Run tests
- `npm run lint` - Run linter

## License

This project is licensed under the MIT License.
