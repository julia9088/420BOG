# 420BOG Database Schemas

## Collections

### Users
- username (String, unique)
- email (String, unique)
- password (String, hashed)
- firstName (String)
- lastName (String)
- bio (String)
- avatar (String, URL)
- age (Number)
- location (String)
- interests (Array of Strings)
- createdAt (Date)
- updatedAt (Date)

### Matches
- user1_id (ObjectId)
- user2_id (ObjectId)
- status (String)
- createdAt (Date)

### Messages
- sender_id (ObjectId)
- recipient_id (ObjectId)
- content (String)
- read (Boolean)
- createdAt (Date)

### LiveSessions
- host_id (ObjectId)
- viewers (Array)
- title (String)
- startTime (Date)
- endTime (Date)
- status (String)
