# Installation Instructions

## Prerequisites
- Node.js 16+ (recommended 18+)
- npm 8+ or yarn
- MongoDB (local or MongoDB Atlas)

## Quick Start

### Backend Installation

```bash
cd backend
npm install
```

Packages installed:
- express - Web framework
- dotenv - Environment variables
- cors - Cross-Origin Resource Sharing
- mongoose - MongoDB ODM
- bcryptjs - Password hashing
- jsonwebtoken - JWT authentication
- nodemon (dev) - Auto-reload
- jest (dev) - Testing

### Backend Configuration

```bash
cd backend
cp .env.example .env
```

Edit `.env` with your settings:
```
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/420bog
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRE=7d
CLIENT_URL=http://localhost:3000
```

### Start Backend

```bash
cd backend
npm run dev
```

Server runs on `http://localhost:5000`

### Frontend Installation

```bash
cd frontend
npm install
```

Packages installed:
- react - UI library
- react-dom - DOM rendering
- react-router-dom - Client routing
- axios - HTTP client
- react-scripts - Build tools

### Start Frontend

```bash
cd frontend
npm start
```

App opens on `http://localhost:3000`

## Full Stack Setup

```bash
# Terminal 1 - Backend
cd backend
cp .env.example .env
npm install
npm run dev

# Terminal 2 - Frontend
cd frontend
npm install
npm start
```

## Verify Installation

### Check Backend
```bash
curl http://localhost:5000/api/health
# Should return: {"status":"Server is running","timestamp":"..."}
```

### Check Frontend
Visit http://localhost:3000 in your browser

## Troubleshooting

### Clear cache and reinstall
```bash
rm -rf node_modules package-lock.json
npm install
```

### Port already in use
- Backend: Update PORT in backend/.env
- Frontend: `PORT=3001 npm start`

### MongoDB connection error
- Ensure MongoDB is running
- Check MONGODB_URI in backend/.env

## Development Commands

Backend:
- `npm run dev` - Start with auto-reload
- `npm start` - Start production
- `npm test` - Run tests

Frontend:
- `npm start` - Development server
- `npm build` - Production build
- `npm test` - Run tests
