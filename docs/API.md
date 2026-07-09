# 420BOG API Documentation

## Base URL
http://localhost:5000/api

## Authentication
All protected routes require JWT token in Authorization header:
Authorization: Bearer <token>

## Endpoints

### Authentication
- POST /auth/register - Register a new user
- POST /auth/login - Login user
- POST /auth/logout - Logout user

### Users
- GET /users/:id - Get user profile
- PUT /users/:id - Update user profile
- GET /users/discover - Get user discovery list

### Matches
- POST /matches/:userId - Like/match with user
- GET /matches - Get all matches
- PUT /matches/:matchId - Update match status

### Messages
- GET /messages/:userId - Get messages with user
- POST /messages/:userId - Send message
- GET /conversations - Get all conversations

### Live
- POST /live/start - Start live session
- GET /live/active - Get active live sessions
- POST /live/:sessionId/join - Join live session
