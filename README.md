# Teleport - Real-Time Messaging Application

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React Native"/>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB"/>
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=JSON%20web%20tokens&logoColor=white" alt="JWT"/>
</p>

Teleport is a full-stack real-time messaging application built with React Native for the mobile frontend and Spring Boot for the backend. The application enables users to connect through friend requests, engage in one-on-one conversations, and participate in group chats with seamless real-time messaging capabilities.

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [API Documentation](#api-documentation)
- [Project Structure](#project-structure)
- [Security](#security)
- [Contributing](#contributing)

---

## Features

### User Management
- **User Registration**: Create new accounts with email and password
- **User Authentication**: Secure login with JWT token-based authentication
- **User Discovery**: Browse and search for other users on the platform

### Friend System
- **Send Friend Requests**: Initiate connections with other users
- **Accept Friend Requests**: Approve incoming connection requests
- **Follow Status Tracking**: View mutual follow status (MESSAGE vs FOLLOW_BACK actions)
- **Friend List Management**: View all accepted friendships and their statuses

### Messaging
- **One-on-One Messaging**: Send private messages to friends
- **Real-Time Communication**: Instant message delivery between users
- **Message History**: Retrieve conversation history between two participants

### Group Chat
- **Create Groups**: Form group conversations with multiple members
- **Add Members**: Invite additional users to existing groups
- **Group Messaging**: Send messages visible to all group members
- **Member Management**: View all members of a group
- **Message History**: Access complete message history within groups

---

## Architecture

```
┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
│                 │         │                 │         │                 │
│  React Native   │◄───────►│  Spring Boot    │◄───────►│    MongoDB      │
│  Mobile App     │  REST   │  Backend API    │         │    Database     │
│                 │  API    │                 │         │                 │
└─────────────────┘         └─────────────────┘         └─────────────────┘
                                    │
                                    ▼
                            ┌─────────────────┐
                            │  Spring Security │
                            │  + JWT Auth      │
                            └─────────────────┘
```

---

## Tech Stack

### Frontend
| Technology | Purpose |
|------------|---------|
| React Native | Cross-platform mobile development |
| React Navigation | Screen navigation and routing |
| Axios | HTTP client for API requests |
| AsyncStorage | Local data persistence |

### Backend
| Technology | Purpose |
|------------|---------|
| Spring Boot | RESTful API framework |
| Spring Security | Authentication and authorization |
| JWT (JSON Web Tokens) | Stateless authentication |
| MongoDB | NoSQL database for data persistence |
| Maven | Dependency management and build tool |

---

## Getting Started

### Prerequisites

- **Node.js** (v16 or higher)
- **Java JDK** (v17 or higher)
- **MongoDB** (v6.0 or higher)
- **Maven** (v3.8 or higher)
- **React Native CLI** or **Expo CLI**

### Backend Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/teleport.git
   cd teleport/backend
   ```

2. **Configure MongoDB connection**
   
   Update `application.properties`:
   ```properties
   spring.data.mongodb.uri=mongodb://localhost:27017/teleport
   spring.data.mongodb.database=teleport
   ```

3. **Configure JWT settings**
   ```properties
   jwt.secret=your-secret-key
   jwt.expiration=86400000
   ```

4. **Build and run the backend**
   ```bash
   mvn clean install
   mvn spring-boot:run
   ```
   
   The server will start on `http://localhost:8080`

### Frontend Setup

1. **Navigate to the frontend directory**
   ```bash
   cd teleport/frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure API endpoint**
   
   Update the API base URL in your configuration:
   ```javascript
   const API_BASE_URL = 'http://localhost:8080/api';
   ```

4. **Run the application**
   ```bash
   # For iOS
   npx react-native run-ios
   
   # For Android
   npx react-native run-android
   ```

---

## API Documentation

### Base URL
```
http://localhost:8080/api
```

---

### Authentication Endpoints

#### Register User
Creates a new user account.

```http
POST /api/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response**
```
200 OK
"User registered successfully"
```

---

#### Login
Authenticates a user and returns user details.

```http
POST /api/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response**
```json
{
  "id": "user123",
  "email": "user@example.com",
  "password": "securePassword123"
}
```

---

#### Get All Users
Retrieves a list of all registered users.

```http
GET /api/users
```

**Response**
```json
[
  {
    "id": "user123",
    "email": "user1@example.com"
  },
  {
    "id": "user456",
    "email": "user2@example.com"
  }
]
```

---

### Friend Request Endpoints

#### Send Friend Request
Sends a friend request to another user.

```http
POST /api/friends/add
Content-Type: application/json

{
  "senderId": "user123",
  "receiverId": "user456"
}
```

**Response**
```json
{
  "id": "request789",
  "senderId": "user123",
  "receiverId": "user456",
  "status": "PENDING"
}
```

---

#### Accept Friend Request
Accepts a pending friend request.

```http
POST /api/friends/accept?requestId={requestId}
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `requestId` | string | ID of the friend request to accept |

**Response**
```
200 OK
"Friend request accepted"
```

---

#### Get Follow Status
Retrieves the follow status for a specific user, showing mutual and one-way follows.

```http
GET /api/friends?userId={userId}
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `userId` | string | ID of the user to check follow status |

**Response**
```json
[
  {
    "id": "request789",
    "email": "friend@example.com",
    "receiverId": "user456",
    "action": "MESSAGE"
  },
  {
    "id": "request012",
    "email": "follower@example.com",
    "receiverId": "user789",
    "action": "FOLLOW_BACK"
  }
]
```

| Action | Description |
|--------|-------------|
| `MESSAGE` | Mutual follow - users can message each other |
| `FOLLOW_BACK` | One-way follow - waiting for the other user to follow back |

---

#### Get All Friend Requests
Retrieves all friend requests in the system.

```http
GET /api/friends
```

**Response**
```json
[
  {
    "id": "request789",
    "senderId": "user123",
    "receiverId": "user456",
    "status": "ACCEPTED"
  }
]
```

---

### Messaging Endpoints

#### Send Message
Sends a direct message to another user.

```http
POST /api/messages/send
Content-Type: application/json

{
  "senderId": "user123",
  "receiverId": "user456",
  "content": "Hello! How are you?"
}
```

**Response**
```
200 OK
"Message sent"
```

---

#### Get Messages
Retrieves all messages between two users.

```http
GET /api/messages?userId={userId}&friendId={friendId}
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `userId` | string | ID of the first participant |
| `friendId` | string | ID of the second participant |

**Response**
```json
[
  {
    "id": "msg001",
    "senderId": "user123",
    "receiverId": "user456",
    "content": "Hello!",
    "timestamp": "2024-01-15T10:30:00Z"
  },
  {
    "id": "msg002",
    "senderId": "user456",
    "receiverId": "user123",
    "content": "Hi there!",
    "timestamp": "2024-01-15T10:31:00Z"
  }
]
```

---

### Group Endpoints

#### Create Group
Creates a new group with specified members.

```http
POST /api/groups/create?name={groupName}
Content-Type: application/json

["user123", "user456", "user789"]
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | No | Group name (defaults to "Default Group") |
| Body | array | Yes | List of member user IDs |

**Response**
```json
{
  "id": "group001",
  "name": "Project Team",
  "members": ["user123", "user456", "user789"],
  "creationTime": "2024-01-15T09:00:00"
}
```

---

#### Add Member to Group
Adds a new member to an existing group.

```http
POST /api/groups/{groupId}/add-member?memberId={memberId}
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `groupId` | string | ID of the group |
| `memberId` | string | ID of the user to add |

**Response**
```json
{
  "id": "group001",
  "name": "Project Team",
  "members": ["user123", "user456", "user789", "user012"]
}
```

---

#### Send Message to Group
Sends a message to all members of a group.

```http
POST /api/groups/{groupId}/send?senderId={senderId}
Content-Type: application/json

"Hello everyone!"
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `groupId` | string | ID of the target group |
| `senderId` | string | ID of the message sender |
| Body | string | Message content |

**Response**
```
200 OK
"Message sent to the group"
```

---

#### Get Group Messages
Retrieves all messages from a group.

```http
GET /api/groups/{groupId}/messages
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `groupId` | string | ID of the group |

**Response**
```json
[
  {
    "id": "gmsg001",
    "groupId": "group001",
    "senderId": "user123",
    "content": "Hello everyone!",
    "timestamp": "2024-01-15T12:00:00Z"
  }
]
```

---

#### Get Group Members
Retrieves all members of a group.

```http
GET /api/groups/{groupId}/members
```

**Response**
```json
["user123", "user456", "user789"]
```

---

#### Get User's Groups
Retrieves all groups a user belongs to.

```http
GET /api/groups/user-groups?userId={userId}
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `userId` | string | ID of the user |

**Response**
```json
[
  {
    "id": "group001",
    "name": "Project Team",
    "members": ["user123", "user456"]
  },
  {
    "id": "group002",
    "name": "Friends",
    "members": ["user123", "user789"]
  }
]
```

---

#### Get Group by ID
Retrieves details of a specific group.

```http
GET /api/groups/{groupId}
```

**Response**
```json
{
  "id": "group001",
  "name": "Project Team",
  "members": ["user123", "user456", "user789"],
  "creationTime": "2024-01-15T09:00:00"
}
```

---

#### Get All Groups
Retrieves all groups in the system.

```http
GET /api/groups
```

**Response**
```json
[
  {
    "id": "group001",
    "name": "Project Team",
    "members": ["user123", "user456"]
  }
]
```

---

## Project Structure

```
teleport/
├── backend/
│   ├── src/main/java/com/teleport/app/
│   │   ├── controller/
│   │   │   ├── AuthController.java
│   │   │   ├── FriendController.java
│   │   │   ├── GroupController.java
│   │   │   └── MessageController.java
│   │   ├── model/
│   │   │   ├── User.java
│   │   │   ├── Message.java
│   │   │   ├── Group.java
│   │   │   └── FriendRequest.java
│   │   ├── repository/
│   │   │   ├── UserRepository.java
│   │   │   ├── MessageRepository.java
│   │   │   ├── GroupRepository.java
│   │   │   └── FriendRequestRepository.java
│   │   ├── service/
│   │   │   ├── user_service/
│   │   │   │   └── UserService.java
│   │   │   ├── message_service/
│   │   │   │   └── MessageService.java
│   │   │   ├── friend_service/
│   │   │   │   └── FriendRequestService.java
│   │   │   └── GroupService.java
│   │   ├── util/
│   │   │   └── JwtUtil.java
│   │   └── TeleportApplication.java
│   ├── src/main/resources/
│   │   └── application.properties
│   └── pom.xml
│
└── frontend/
    ├── src/
    │   ├── components/
    │   ├── screens/
    │   ├── services/
    │   └── navigation/
    ├── package.json
    └── App.js
```

---

## Security

### Authentication Flow

1. **Registration**: User submits email and password, which are stored in MongoDB
2. **Login**: User credentials are validated against the database
3. **JWT Token**: Upon successful login, a JWT token is generated (implementation available but currently disabled)
4. **Protected Routes**: JWT token can be required in the Authorization header for protected endpoints

### JWT Configuration (Optional)

The application includes JWT authentication infrastructure that can be enabled:

```java
// JwtUtil.java provides:
// - Token generation
// - Token validation
// - Claims extraction
```

To enable JWT authentication, uncomment the JWT-enabled `AuthController` implementation and configure the security filter chain.

### Security Best Practices Implemented

- Password validation on login
- Request logging for audit trails
- Separation of concerns with service layer
- Repository pattern for data access

---

## Error Handling

The API returns appropriate HTTP status codes:

| Code | Description |
|------|-------------|
| `200 OK` | Request successful |
| `400 Bad Request` | Invalid request parameters |
| `404 Not Found` | Resource not found |
| `500 Internal Server Error` | Server-side error |

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

