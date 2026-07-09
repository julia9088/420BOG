# 420BOG Setup Guide

## Prerequisites
- Node.js 16+
- npm or yarn
- MongoDB

## Backend Setup

1. Navigate to backend:
   cd backend

2. Install dependencies:
   npm install

3. Create .env file:
   cp .env.example .env

4. Configure environment variables

5. Start server:
   npm run dev

Server runs on http://localhost:5000

## Frontend Setup

1. Navigate to frontend:
   cd frontend

2. Install dependencies:
   npm install

3. Start development:
   npm start

App runs on http://localhost:3000

## Database Setup

1. Ensure MongoDB is running
2. Update MONGODB_URI in .env
3. Models auto-create on first use
