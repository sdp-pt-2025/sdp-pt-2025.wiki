# API Documentation

## Overview

The Campus Study Buddy API provides comprehensive endpoints for study partner matching, group management, progress tracking, and notifications. All endpoints require authentication via Firebase ID tokens.

**Base URL**: `https://api.campusstudybuddy.com`  
**Authentication**: Bearer token (Firebase ID token)  
**Content-Type**: `application/json`

## Authentication

All API endpoints require authentication using Firebase ID tokens in the Authorization header:

```http
Authorization: Bearer <firebase-id-token>
```

## Partner Matching API

### Get User Profiles

Search and filter user profiles to find potential study partners.

```http
GET /api/users/profiles
```

**Query Parameters:**
- `module` (string, optional): Filter by course module (e.g., "COMS3011")
- `modules` (string, optional): Filter by multiple modules (comma-separated)
- `modulesAll` (string, optional): Filter by all specified modules
- `notModule` (string, optional): Exclude users with specific module
- `yearOfStudy` (number, optional): Filter by year of study (1-4)
- `faculty` (string, optional): Filter by faculty
- `studyPreferences` (string, optional): Filter by study preferences
- `page` (number, optional): Page number for pagination (default: 1)
- `limit` (number, optional): Results per page (default: 10, max: 50)

**Example Request:**
```bash
curl -X GET "https://api.campusstudybuddy.com/api/users/profiles?module=COMS3011&yearOfStudy=3&page=1&limit=10" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json"
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "results": [
      {
        "id": "user123",
        "name": "Alice Johnson",
        "email": "alice@example.com",
        "modules": ["COMS3011", "COMS3028"],
        "yearOfStudy": 3,
        "faculty": "Engineering",
        "studyPreferences": ["group", "library"],
        "availability": ["Monday", "Wednesday", "Friday"],
        "rating": 4.8,
        "totalStudyHours": 120,
        "profilePicture": "https://example.com/profile.jpg",
        "bio": "Passionate about software engineering",
        "lastActive": "2025-01-20T10:30:00Z"
      }
    ],
    "page": 1,
    "limit": 10,
    "total": 25,
    "totalPages": 3
  },
  "message": "Profiles retrieved successfully"
}
```

**Error Responses:**
- `400 Bad Request`: Invalid query parameters
- `401 Unauthorized`: Missing or invalid authentication token
- `500 Internal Server Error`: Server error

### Get User Profile by ID

Retrieve detailed information about a specific user.

```http
GET /api/users/:id
```

**Path Parameters:**
- `id` (string, required): User ID

**Example Request:**
```bash
curl -X GET "https://api.campusstudybuddy.com/api/users/user123" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json"
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "user123",
    "name": "Alice Johnson",
    "email": "alice@example.com",
    "modules": ["COMS3011", "COMS3028"],
    "yearOfStudy": 3,
    "faculty": "Engineering",
    "studyPreferences": ["group", "library"],
    "availability": {
      "Monday": ["14:00", "16:00"],
      "Wednesday": ["10:00", "12:00"],
      "Friday": ["14:00", "16:00"]
    },
    "rating": 4.8,
    "totalStudyHours": 120,
    "completedTopics": 45,
    "studyStreak": 7,
    "profilePicture": "https://example.com/profile.jpg",
    "bio": "Passionate about software engineering",
    "joinedGroups": 3,
    "createdAt": "2024-09-01T00:00:00Z",
    "lastActive": "2025-01-20T10:30:00Z"
  },
  "message": "User profile retrieved successfully"
}
```

**Error Responses:**
- `404 Not Found`: User not found
- `401 Unauthorized`: Missing or invalid authentication token

### Update User Preferences

Update user's study preferences and matching criteria.

```http
PUT /api/users/:id/preferences
```

**Path Parameters:**
- `id` (string, required): User ID

**Request Body:**
```json
{
  "studyPreferences": ["group", "online", "library"],
  "availability": {
    "Monday": ["14:00", "16:00"],
    "Wednesday": ["10:00", "12:00"]
  },
  "bio": "Updated bio text",
  "profilePicture": "https://example.com/new-profile.jpg"
}
```

**Example Request:**
```bash
curl -X PUT "https://api.campusstudybuddy.com/api/users/user123/preferences" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "studyPreferences": ["group", "online"],
    "availability": {
      "Monday": ["14:00", "16:00"]
    },
    "bio": "Updated bio"
  }'
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "user123",
    "studyPreferences": ["group", "online"],
    "availability": {
      "Monday": ["14:00", "16:00"]
    },
    "bio": "Updated bio",
    "updatedAt": "2025-01-20T11:00:00Z"
  },
  "message": "Preferences updated successfully"
}
```

**Error Responses:**
- `400 Bad Request`: Invalid request data
- `403 Forbidden`: User can only update own preferences
- `404 Not Found`: User not found

### Get Study Partner Matches

Get AI-recommended study partners based on compatibility algorithm.

```http
GET /api/matches
```

**Query Parameters:**
- `minScore` (number, optional): Minimum compatibility score (0.0-1.0, default: 0.5)
- `limit` (number, optional): Number of matches to return (default: 10, max: 20)

**Example Request:**
```bash
curl -X GET "https://api.campusstudybuddy.com/api/matches?minScore=0.7&limit=5" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json"
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "matches": [
      {
        "partner": {
          "id": "user456",
          "name": "Bob Smith",
          "modules": ["COMS3011", "COMS3028"],
          "yearOfStudy": 3,
          "rating": 4.9,
          "studyPreferences": ["group", "library"]
        },
        "compatibilityScore": 0.92,
        "reasons": [
          "Perfect module match",
          "Compatible study preferences",
          "Good availability overlap"
        ],
        "recommendationType": "high_compatibility"
      }
    ],
    "total": 15,
    "averageScore": 0.78
  },
  "message": "Matches retrieved successfully"
}
```

## Group Session API

### Create Study Group

Create a new study group.

```http
POST /api/groups
```

**Request Body:**
```json
{
  "name": "COMS3011 Study Group",
  "description": "Advanced Software Engineering study group",
  "module": "COMS3011",
  "topic": "Design Patterns",
  "maxMembers": 8,
  "schedule": ["Monday 2-4pm", "Wednesday 3-5pm"],
  "location": "Library Study Room 3",
  "tags": ["design-patterns", "software-engineering"],
  "isPublic": true
}
```

**Example Request:**
```bash
curl -X POST "https://api.campusstudybuddy.com/api/groups" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "COMS3011 Study Group",
    "description": "Advanced Software Engineering study group",
    "module": "COMS3011",
    "maxMembers": 8,
    "schedule": ["Monday 2-4pm", "Wednesday 3-5pm"],
    "location": "Library Study Room 3"
  }'
```

**Success Response (201):**
```json
{
  "success": true,
  "data": {
    "id": "group123",
    "name": "COMS3011 Study Group",
    "description": "Advanced Software Engineering study group",
    "module": "COMS3011",
    "topic": "Design Patterns",
    "maxMembers": 8,
    "currentMembers": 1,
    "createdBy": "user123",
    "createdByName": "Alice Johnson",
    "members": [
      {
        "id": "user123",
        "name": "Alice Johnson",
        "role": "admin"
      }
    ],
    "schedule": ["Monday 2-4pm", "Wednesday 3-5pm"],
    "location": "Library Study Room 3",
    "tags": ["design-patterns", "software-engineering"],
    "status": "active",
    "isPublic": true,
    "createdAt": "2025-01-20T12:00:00Z"
  },
  "message": "Study group created successfully"
}
```

**Error Responses:**
- `400 Bad Request`: Invalid request data or missing required fields
- `401 Unauthorized`: Missing or invalid authentication token

### List Study Groups

Get a list of study groups with filtering and pagination.

```http
GET /api/groups
```

**Query Parameters:**
- `module` (string, optional): Filter by course module
- `status` (string, optional): Filter by group status ("active", "inactive")
- `search` (string, optional): Search by group name or description
- `page` (number, optional): Page number (default: 1)
- `limit` (number, optional): Results per page (default: 10)

**Example Request:**
```bash
curl -X GET "https://api.campusstudybuddy.com/api/groups?module=COMS3011&status=active&page=1&limit=5" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json"
```

**Success Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "group123",
      "name": "COMS3011 Study Group",
      "description": "Advanced Software Engineering study group",
      "module": "COMS3011",
      "maxMembers": 8,
      "currentMembers": 5,
      "createdBy": "user123",
      "createdByName": "Alice Johnson",
      "schedule": ["Monday 2-4pm", "Wednesday 3-5pm"],
      "location": "Library Study Room 3",
      "status": "active",
      "createdAt": "2025-01-20T12:00:00Z",
      "lastActivity": "2025-01-20T15:30:00Z"
    }
  ],
  "count": 12,
  "pagination": {
    "page": 1,
    "limit": 5,
    "total": 12,
    "totalPages": 3
  }
}
```

### Get Group Details

Get detailed information about a specific study group.

```http
GET /api/groups/:id
```

**Path Parameters:**
- `id` (string, required): Group ID

**Example Request:**
```bash
curl -X GET "https://api.campusstudybuddy.com/api/groups/group123" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json"
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "group123",
    "name": "COMS3011 Study Group",
    "description": "Advanced Software Engineering study group",
    "module": "COMS3011",
    "topic": "Design Patterns",
    "maxMembers": 8,
    "currentMembers": 5,
    "createdBy": "user123",
    "createdByName": "Alice Johnson",
    "members": [
      {
        "id": "user123",
        "name": "Alice Johnson",
        "role": "admin",
        "joinedAt": "2025-01-20T12:00:00Z"
      },
      {
        "id": "user456",
        "name": "Bob Smith",
        "role": "member",
        "joinedAt": "2025-01-20T13:00:00Z"
      }
    ],
    "schedule": ["Monday 2-4pm", "Wednesday 3-5pm"],
    "location": "Library Study Room 3",
    "tags": ["design-patterns", "software-engineering"],
    "status": "active",
    "isPublic": true,
    "createdAt": "2025-01-20T12:00:00Z",
    "lastActivity": "2025-01-20T15:30:00Z"
  },
  "message": "Group details retrieved successfully"
}
```

### Join Study Group

Join an existing study group.

```http
POST /api/groups/:id/members
```

**Path Parameters:**
- `id` (string, required): Group ID

**Example Request:**
```bash
curl -X POST "https://api.campusstudybuddy.com/api/groups/group123/members" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json"
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "group123",
    "name": "COMS3011 Study Group",
    "currentMembers": 6,
    "members": [
      {
        "id": "user789",
        "name": "Carol Davis",
        "role": "member",
        "joinedAt": "2025-01-20T16:00:00Z"
      }
    ]
  },
  "message": "Successfully joined study group"
}
```

**Error Responses:**
- `400 Bad Request`: Group is full or user already a member
- `404 Not Found`: Group not found
- `403 Forbidden`: Group is private and user not invited

### Leave Study Group

Leave a study group.

```http
DELETE /api/groups/:id/members/:userId
```

**Path Parameters:**
- `id` (string, required): Group ID
- `userId` (string, required): User ID

**Example Request:**
```bash
curl -X DELETE "https://api.campusstudybuddy.com/api/groups/group123/members/user789" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json"
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "group123",
    "name": "COMS3011 Study Group",
    "currentMembers": 5
  },
  "message": "Successfully left study group"
}
```

### Schedule Study Session

Schedule a study session for a group.

```http
POST /api/groups/:id/sessions
```

**Path Parameters:**
- `id` (string, required): Group ID

**Request Body:**
```json
{
  "title": "Design Patterns Review",
  "description": "Review Singleton, Factory, and Observer patterns",
  "startTime": "2025-01-22T14:00:00Z",
  "endTime": "2025-01-22T16:00:00Z",
  "location": "Library Study Room 3",
  "agenda": [
    "Singleton pattern discussion",
    "Factory pattern examples",
    "Observer pattern implementation"
  ]
}
```

**Example Request:**
```bash
curl -X POST "https://api.campusstudybuddy.com/api/groups/group123/sessions" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Design Patterns Review",
    "description": "Review Singleton, Factory, and Observer patterns",
    "startTime": "2025-01-22T14:00:00Z",
    "endTime": "2025-01-22T16:00:00Z",
    "location": "Library Study Room 3"
  }'
```

**Success Response (201):**
```json
{
  "success": true,
  "data": {
    "id": "session456",
    "groupId": "group123",
    "title": "Design Patterns Review",
    "description": "Review Singleton, Factory, and Observer patterns",
    "startTime": "2025-01-22T14:00:00Z",
    "endTime": "2025-01-22T16:00:00Z",
    "location": "Library Study Room 3",
    "agenda": [
      "Singleton pattern discussion",
      "Factory pattern examples",
      "Observer pattern implementation"
    ],
    "createdBy": "user123",
    "status": "scheduled",
    "createdAt": "2025-01-20T16:30:00Z"
  },
  "message": "Study session scheduled successfully"
}
```

### Get Group Chat Messages

Retrieve chat messages for a study group.

```http
GET /api/groups/:id/chat
```

**Path Parameters:**
- `id` (string, required): Group ID

**Query Parameters:**
- `limit` (number, optional): Number of messages to retrieve (default: 50, max: 100)
- `offset` (number, optional): Number of messages to skip (default: 0)

**Example Request:**
```bash
curl -X GET "https://api.campusstudybuddy.com/api/groups/group123/chat?limit=20" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json"
```

**Success Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "msg789",
      "groupId": "group123",
      "userId": "user123",
      "userName": "Alice Johnson",
      "message": "Hi everyone! Ready for our study session tomorrow?",
      "timestamp": "2025-01-20T09:00:00Z",
      "messageType": "text",
      "attachments": null,
      "edited": false
    },
    {
      "id": "msg790",
      "groupId": "group123",
      "userId": "user456",
      "userName": "Bob Smith",
      "message": "Yes! I'll bring the design patterns notes.",
      "timestamp": "2025-01-20T09:05:00Z",
      "messageType": "text",
      "attachments": null,
      "edited": false
    }
  ],
  "count": 15,
  "pagination": {
    "limit": 20,
    "offset": 0,
    "hasMore": false
  }
}
```

### Send Group Chat Message

Send a message to a study group chat.

```http
POST /api/groups/:id/chat
```

**Path Parameters:**
- `id` (string, required): Group ID

**Request Body:**
```json
{
  "message": "Hello everyone! Looking forward to our study session.",
  "messageType": "text",
  "attachments": [
    {
      "type": "file",
      "name": "study-notes.pdf",
      "url": "https://example.com/files/study-notes.pdf"
    }
  ]
}
```

**Example Request:**
```bash
curl -X POST "https://api.campusstudybuddy.com/api/groups/group123/chat" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Hello everyone! Looking forward to our study session.",
    "messageType": "text"
  }'
```

**Success Response (201):**
```json
{
  "success": true,
  "data": {
    "id": "msg791",
    "groupId": "group123",
    "userId": "user789",
    "userName": "Carol Davis",
    "message": "Hello everyone! Looking forward to our study session.",
    "timestamp": "2025-01-20T16:45:00Z",
    "messageType": "text",
    "attachments": null,
    "edited": false
  },
  "message": "Message sent successfully"
}
```

## Progress Tracking API

### Log Study Topic

Log completion of a study topic.

```http
POST /api/progress/topics
```

**Request Body:**
```json
{
  "topic": "Design Patterns",
  "module": "COMS3011",
  "hours": 2.5,
  "notes": "Completed Singleton, Factory, and Observer patterns",
  "completed": true,
  "difficulty": 4,
  "confidence": 5,
  "tags": ["important", "exam-topic"]
}
```

**Example Request:**
```bash
curl -X POST "https://api.campusstudybuddy.com/api/progress/topics" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "Design Patterns",
    "module": "COMS3011",
    "hours": 2.5,
    "notes": "Completed Singleton, Factory, and Observer patterns",
    "completed": true,
    "difficulty": 4,
    "confidence": 5
  }'
```

**Success Response (201):**
```json
{
  "success": true,
  "data": {
    "id": "progress123",
    "userId": "user123",
    "topic": "Design Patterns",
    "module": "COMS3011",
    "hours": 2.5,
    "notes": "Completed Singleton, Factory, and Observer patterns",
    "completed": true,
    "difficulty": 4,
    "confidence": 5,
    "tags": ["important", "exam-topic"],
    "date": "2025-01-20T17:00:00Z"
  },
  "message": "Study progress logged successfully"
}
```

### Get Completed Topics

Retrieve user's study progress and completed topics.

```http
GET /api/progress/topics
```

**Query Parameters:**
- `module` (string, optional): Filter by course module
- `completed` (boolean, optional): Filter by completion status
- `page` (number, optional): Page number (default: 1)
- `limit` (number, optional): Results per page (default: 20)

**Example Request:**
```bash
curl -X GET "https://api.campusstudybuddy.com/api/progress/topics?module=COMS3011&completed=true" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json"
```

**Success Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "progress123",
      "topic": "Design Patterns",
      "module": "COMS3011",
      "hours": 2.5,
      "notes": "Completed Singleton, Factory, and Observer patterns",
      "completed": true,
      "difficulty": 4,
      "confidence": 5,
      "tags": ["important", "exam-topic"],
      "date": "2025-01-20T17:00:00Z"
    },
    {
      "id": "progress124",
      "topic": "Software Architecture",
      "module": "COMS3011",
      "hours": 3.0,
      "notes": "Reviewed architectural patterns and principles",
      "completed": true,
      "difficulty": 5,
      "confidence": 4,
      "tags": ["architecture", "patterns"],
      "date": "2025-01-19T15:30:00Z"
    }
  ],
  "count": 12,
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 12,
    "totalPages": 1
  }
}
```

### Update Topic Completion

Update the completion status of a study topic.

```http
PUT /api/progress/topics/:id
```

**Path Parameters:**
- `id` (string, required): Progress entry ID

**Request Body:**
```json
{
  "completed": true,
  "hours": 3.0,
  "notes": "Updated notes with additional insights",
  "confidence": 5
}
```

**Example Request:**
```bash
curl -X PUT "https://api.campusstudybuddy.com/api/progress/topics/progress123" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "completed": true,
    "hours": 3.0,
    "notes": "Updated notes with additional insights",
    "confidence": 5
  }'
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "progress123",
    "topic": "Design Patterns",
    "module": "COMS3011",
    "hours": 3.0,
    "notes": "Updated notes with additional insights",
    "completed": true,
    "difficulty": 4,
    "confidence": 5,
    "updatedAt": "2025-01-20T18:00:00Z"
  },
  "message": "Progress updated successfully"
}
```

### Log Study Hours

Log study hours for a specific session.

```http
POST /api/progress/hours
```

**Request Body:**
```json
{
  "hours": 2.5,
  "module": "COMS3011",
  "activity": "group_study",
  "notes": "Group study session on design patterns",
  "sessionType": "focused",
  "effectiveness": 4
}
```

**Example Request:**
```bash
curl -X POST "https://api.campusstudybuddy.com/api/progress/hours" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "hours": 2.5,
    "module": "COMS3011",
    "activity": "group_study",
    "notes": "Group study session on design patterns",
    "sessionType": "focused",
    "effectiveness": 4
  }'
```

**Success Response (201):**
```json
{
  "success": true,
  "data": {
    "id": "session789",
    "userId": "user123",
    "hours": 2.5,
    "module": "COMS3011",
    "activity": "group_study",
    "notes": "Group study session on design patterns",
    "sessionType": "focused",
    "effectiveness": 4,
    "date": "2025-01-20T19:00:00Z"
  },
  "message": "Study hours logged successfully"
}
```

### Get Progress Statistics

Retrieve comprehensive progress statistics and analytics.

```http
GET /api/progress/stats
```

**Query Parameters:**
- `period` (string, optional): Time period ("week", "month", "year", default: "all")
- `module` (string, optional): Filter by specific module

**Example Request:**
```bash
curl -X GET "https://api.campusstudybuddy.com/api/progress/stats?period=month&module=COMS3011" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json"
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "totalHours": 45.5,
    "completedTopics": 12,
    "totalTopics": 15,
    "averageDifficulty": 3.8,
    "averageConfidence": 4.2,
    "studyStreak": 7,
    "weeklyHours": 15.5,
    "monthlyHours": 45.5,
    "moduleBreakdown": [
      {
        "module": "COMS3011",
        "hours": 25.0,
        "topics": 8,
        "completedTopics": 6,
        "averageScore": 4.1
      },
      {
        "module": "COMS3028",
        "hours": 20.5,
        "topics": 7,
        "completedTopics": 6,
        "averageScore": 4.3
      }
    ],
    "achievements": [
      {
        "name": "Study Streak",
        "description": "7 days in a row",
        "unlockedAt": "2025-01-20T00:00:00Z"
      },
      {
        "name": "Module Master",
        "description": "Completed 6 topics in COMS3011",
        "unlockedAt": "2025-01-19T00:00:00Z"
      }
    ],
    "period": "month",
    "dateRange": {
      "start": "2024-12-20T00:00:00Z",
      "end": "2025-01-20T23:59:59Z"
    }
  },
  "message": "Progress statistics retrieved successfully"
}
```

## Notifications API

### List Notifications

Retrieve user's notifications with filtering and pagination.

```http
GET /api/notifications
```

**Query Parameters:**
- `read` (boolean, optional): Filter by read status
- `type` (string, optional): Filter by notification type
- `page` (number, optional): Page number (default: 1)
- `limit` (number, optional): Results per page (default: 20)

**Example Request:**
```bash
curl -X GET "https://api.campusstudybuddy.com/api/notifications?read=false&limit=10" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json"
```

**Success Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "notif123",
      "type": "group_invite",
      "title": "Study Group Invitation",
      "body": "You've been invited to join the COMS3011 Study Group",
      "data": {
        "groupId": "group123",
        "groupName": "COMS3011 Study Group",
        "invitedBy": "user456"
      },
      "read": false,
      "createdAt": "2025-01-20T10:00:00Z",
      "scheduledFor": null
    },
    {
      "id": "notif124",
      "type": "study_reminder",
      "title": "Study Session Reminder",
      "body": "Your study session for COMS3028 starts in 30 minutes",
      "data": {
        "sessionId": "session456",
        "module": "COMS3028",
        "startTime": "2025-01-20T14:00:00Z"
      },
      "read": true,
      "readAt": "2025-01-20T13:45:00Z",
      "createdAt": "2025-01-20T13:30:00Z",
      "scheduledFor": "2025-01-20T13:30:00Z"
    }
  ],
  "count": 25,
  "counts": {
    "total": 25,
    "unread": 8,
    "byType": {
      "group_invite": 3,
      "study_reminder": 12,
      "progress_achievement": 5,
      "system": 5
    }
  },
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 25,
    "totalPages": 3
  }
}
```

### Create Notification

Create a new notification or reminder.

```http
POST /api/notifications
```

**Request Body:**
```json
{
  "userId": "user123",
  "type": "study_reminder",
  "title": "Study Session Reminder",
  "body": "Don't forget about your study session at 2 PM",
  "data": {
    "sessionId": "session456",
    "module": "COMS3011"
  },
  "scheduledFor": "2025-01-22T13:30:00Z"
}
```

**Example Request:**
```bash
curl -X POST "https://api.campusstudybuddy.com/api/notifications" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "user123",
    "type": "study_reminder",
    "title": "Study Session Reminder",
    "body": "Don'\''t forget about your study session at 2 PM",
    "data": {
      "sessionId": "session456",
      "module": "COMS3011"
    },
    "scheduledFor": "2025-01-22T13:30:00Z"
  }'
```

**Success Response (201):**
```json
{
  "success": true,
  "data": {
    "id": "notif125",
    "userId": "user123",
    "type": "study_reminder",
    "title": "Study Session Reminder",
    "body": "Don't forget about your study session at 2 PM",
    "data": {
      "sessionId": "session456",
      "module": "COMS3011"
    },
    "read": false,
    "createdAt": "2025-01-20T20:00:00Z",
    "scheduledFor": "2025-01-22T13:30:00Z",
    "status": "scheduled"
  },
  "message": "Notification created successfully"
}
```

### Mark Notification as Read

Mark a notification as read.

```http
PUT /api/notifications/:id/read
```

**Path Parameters:**
- `id` (string, required): Notification ID

**Example Request:**
```bash
curl -X PUT "https://api.campusstudybuddy.com/api/notifications/notif123/read" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json"
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "notif123",
    "read": true,
    "readAt": "2025-01-20T20:30:00Z"
  },
  "message": "Notification marked as read"
}
```

### Delete Notification

Delete a notification.

```http
DELETE /api/notifications/:id
```

**Path Parameters:**
- `id` (string, required): Notification ID

**Example Request:**
```bash
curl -X DELETE "https://api.campusstudybuddy.com/api/notifications/notif123" \
  -H "Authorization: Bearer <firebase-id-token>" \
  -H "Content-Type: application/json"
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "Notification deleted successfully"
}
```

## Error Handling

All API endpoints return consistent error responses:

### Error Response Format
```json
{
  "success": false,
  "error": "error_code",
  "message": "Human-readable error message",
  "details": {
    "field": "Additional error details"
  }
}
```

### Common HTTP Status Codes
- `200 OK`: Request successful
- `201 Created`: Resource created successfully
- `400 Bad Request`: Invalid request data or parameters
- `401 Unauthorized`: Missing or invalid authentication token
- `403 Forbidden`: Insufficient permissions
- `404 Not Found`: Resource not found
- `409 Conflict`: Resource conflict (e.g., duplicate request)
- `429 Too Many Requests`: Rate limit exceeded
- `500 Internal Server Error`: Server error

### Rate Limiting
- **Default Limit**: 100 requests per 15 minutes per user
- **Headers**: 
  - `X-RateLimit-Limit`: Request limit per window
  - `X-RateLimit-Remaining`: Remaining requests in current window
  - `X-RateLimit-Reset`: Time when the rate limit resets

## Webhooks

### Study Session Reminders
- **Endpoint**: `POST /webhooks/study-reminders`
- **Trigger**: 30 minutes before scheduled study session
- **Payload**: Session details and participant information

### Group Activity Notifications
- **Endpoint**: `POST /webhooks/group-activity`
- **Trigger**: New messages, member joins/leaves
- **Payload**: Activity details and affected users

## API Versioning

- **Current Version**: v1
- **Version Header**: `API-Version: v1`
- **Backward Compatibility**: Maintained for at least 6 months
- **Deprecation Notice**: 3 months advance notice for breaking changes