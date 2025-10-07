<!-- Page: Database-Schema -->

# Database Schema

## Overview

Campus Study Buddy uses **PostgreSQL** as its primary database with **Prisma ORM** for database management and type-safe queries. The database is designed to support a comprehensive study partner matching platform with features for user management, study groups, progress tracking, notifications, and real-time communication.

## Database Choice Justification

**PostgreSQL** was selected for the following reasons:

- **ACID Compliance**: Ensures data integrity for critical operations like user authentication and study session management
- **JSON Support**: Native JSON data types for flexible storage of study preferences, availability schedules, and notification data
- **Scalability**: Handles concurrent users and complex queries efficiently
- **Rich Data Types**: Supports arrays, JSON, and custom types for complex data structures
- **Open Source**: Cost-effective solution with strong community support
- **Prisma Compatibility**: Excellent integration with Prisma ORM for type-safe database operations

## Entity Relationship Diagram
┌─────────────────┐ ┌──────────────────┐ ┌─────────────────┐
│ User │ │ StudyGroup │ │ StudySession │
├─────────────────┤ ├──────────────────┤ ├─────────────────┤
│ id (PK) │ │ id (PK) │ │ id (PK) │
│ uid (UK) │◄───┤ createdBy (FK) │ │ userId (FK) │
│ email (UK) │ │ name │ │ groupId (FK) │
│ displayName │ │ description │ │ module │
│ photoURL │ │ module │ │ topic │
│ university │ │ topic │ │ sessionType │
│ studentId │ │ memberCount │ │ duration │
│ yearOfStudy │ │ maxMembers │ │ startTime │
│ faculty │ │ isPublic │ │ endTime │
│ modules[] │ │ tags[] │ │ completed │
│ fcmToken │ │ status │ │ rating │
│ isActive │ │ location (JSON) │ │ notes │
│ studyPrefs(JSON)│ │ schedule (JSON) │ │ location (JSON) │
│ availability(JSON)│ │ lastActivityAt │ │ activities(JSON)│
│ lastLoginAt │ │ createdAt │ │ createdAt │
│ createdAt │ │ updatedAt │ │ updatedAt │
│ updatedAt │ └──────────────────┘ └─────────────────┘
└─────────────────┘ │ │
│ │ │
│ ▼ ▼
│ ┌──────────────────┐ ┌─────────────────┐
│ │ GroupMember │ │StudySessionPart.│
│ ├──────────────────┤ ├─────────────────┤
│ │ id (PK) │ │ id (PK) │
│ │ userId (FK) │ │ sessionId (FK) │
│ │ groupId (FK) │ │ userId (FK) │
│ └──────────────────┘ └─────────────────┘
│
▼
┌─────────────────┐ ┌──────────────────┐ ┌─────────────────┐
│ Friendship │ │ Chat │ │ ChatMessage │
├─────────────────┤ ├──────────────────┤ ├─────────────────┤
│ id (PK) │ │ id (PK) │ │ id (PK) │
│ requesterId(FK) │ │ participant1Id(FK)│ │ chatId (FK) │
│ receiverId (FK) │ │ participant2Id(FK)│ │ senderId (FK) │
│ status │ │ lastMessageAt │ │ content │
│ message │ │ createdAt │ │ messageType │
│ requestedAt │ │ updatedAt │ │ attachments(JSON)│
│ respondedAt │ └──────────────────┘ │ replyToId (FK) │
│ acceptedAt │ │ │ isRead │
│ createdAt │ ▼ │ readAt │
│ updatedAt │ ┌──────────────────┐ │ edited │
└─────────────────┘ │ GroupMessage │ │ editedAt │
│ ├──────────────────┤ │ reactions (JSON)│
│ │ id (PK) │ │ createdAt │
│ │ groupId (FK) │ │ updatedAt │
│ │ senderId (FK) │ └─────────────────┘
│ │ senderName │
│ │ message │
│ │ messageType │
│ │ attachments[] │
│ │ replyTo │
│ │ edited │
│ │ editedAt │
│ │ reactions (JSON) │
│ │ createdAt │
│ │ updatedAt │
│ └──────────────────┘
│
▼
┌─────────────────┐ ┌──────────────────┐ ┌─────────────────┐
│ProgressTracking │ │ Notification │ │ CourseworkFile │
├─────────────────┤ ├──────────────────┤ ├─────────────────┤
│ id (PK) │ │ id (PK) │ │ id (PK) │
│ userId (FK) │ │ userId (FK) │ │ fileName │
│ module │ │ senderId │ │ storagePath │
│ topic │ │ senderName │ │ downloadUrl │
│ status │ │ title │ │ uploadedBy (FK) │
│ completion% │ │ body │ │ fileSize │
│ studyHours │ │ type │ │ mimeType │
│ lastStudied │ │ data (JSON) │ │ isPublic │
│ difficulty │ │ read │ │ tags[] │
│ confidence │ │ readAt │ │ description │
│ notes │ │ sentAt │ │ courseCode │
│ resources(JSON) │ │ fcmMessageId │ │ topic │
│ milestones(JSON)│ │ createdAt │ │ downloadCount │
│ createdAt │ └──────────────────┘ │ lastDownloadedAt│
│ updatedAt │ │ uploadedAt │
└─────────────────┘ │ updatedAt │
└─────────────────┘

## Core Tables

### Users Table
**Primary table for user authentication and profile management**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | String | Primary Key, CUID | Internal unique identifier |
| `uid` | String | Unique, Not Null | Firebase Authentication UID |
| `email` | String | Unique, Not Null | User's email address |
| `displayName` | String | Not Null | User's display name |
| `photoURL` | String | Nullable | Profile picture URL |
| `university` | String | Not Null | University name |
| `studentId` | String | Not Null | Student identification number |
| `yearOfStudy` | Integer | Not Null | Academic year (1-4) |
| `faculty` | String | Not Null | Faculty/department |
| `modules` | String[] | Not Null | Array of enrolled modules |
| `fcmToken` | String | Nullable | Firebase Cloud Messaging token |
| `isActive` | Boolean | Default: true | Account status |
| `lastLoginAt` | DateTime | Nullable | Last login timestamp |
| `studyPreferences` | JSON | Nullable | Study preferences object |
| `availability` | JSON | Nullable | Weekly availability schedule |
| `createdAt` | DateTime | Default: now() | Account creation timestamp |
| `updatedAt` | DateTime | Auto-updated | Last modification timestamp |

**Indexes:**
- Primary Key: `id`
- Unique Index: `uid`
- Unique Index: `email`

### StudyGroup Table
**Manages study groups and their metadata**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | String | Primary Key, CUID | Group unique identifier |
| `name` | String | Not Null | Group name |
| `description` | String | Nullable | Group description |
| `module` | String | Not Null | Associated module |
| `topic` | String | Not Null | Study topic |
| `createdBy` | String | Foreign Key | Creator's UID |
| `createdByName` | String | Not Null | Creator's display name |
| `memberCount` | Integer | Default: 0 | Current member count |
| `maxMembers` | Integer | Default: 10 | Maximum allowed members |
| `isPublic` | Boolean | Default: true | Group visibility |
| `tags` | String[] | Not Null | Searchable tags |
| `status` | String | Default: "active" | Group status |
| `lastActivityAt` | DateTime | Default: now() | Last activity timestamp |
| `location` | JSON | Nullable | Meeting location data |
| `schedule` | JSON | Nullable | Meeting schedule data |
| `createdAt` | DateTime | Default: now() | Creation timestamp |
| `updatedAt` | DateTime | Auto-updated | Last modification timestamp |

**Relationships:**
- `createdBy` → `User.uid` (Many-to-One)
- `members` → `GroupMember` (One-to-Many)
- `messages` → `GroupMessage` (One-to-Many)
- `joinRequests` → `GroupJoinRequest` (One-to-Many)

### StudySession Table
**Tracks individual and group study sessions**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | String | Primary Key, CUID | Session unique identifier |
| `userId` | String | Foreign Key | Session creator's UID |
| `groupId` | String | Foreign Key, Nullable | Associated group ID |
| `module` | String | Not Null | Study module |
| `topic` | String | Not Null | Study topic |
| `sessionType` | String | Not Null | Type of session |
| `duration` | Integer | Not Null | Duration in minutes |
| `startTime` | DateTime | Not Null | Session start time |
| `endTime` | DateTime | Not Null | Session end time |
| `completed` | Boolean | Default: false | Completion status |
| `rating` | Integer | Nullable | Session rating (1-5) |
| `notes` | String | Nullable | Session notes |
| `location` | JSON | Nullable | Location information |
| `activities` | JSON | Nullable | Session activities |
| `createdAt` | DateTime | Default: now() | Creation timestamp |
| `updatedAt` | DateTime | Auto-updated | Last modification timestamp |

**Relationships:**
- `userId` → `User.uid` (Many-to-One)
- `participants` → `StudySessionParticipant` (One-to-Many)

### ProgressTracking Table
**Monitors individual study progress and achievements**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | String | Primary Key, CUID | Progress record ID |
| `userId` | String | Foreign Key | User's UID |
| `module` | String | Not Null | Study module |
| `topic` | String | Not Null | Study topic |
| `status` | String | Not Null | Progress status |
| `completionPercentage` | Integer | Default: 0 | Completion percentage |
| `studyHours` | Float | Default: 0.0 | Hours spent studying |
| `lastStudied` | DateTime | Nullable | Last study session |
| `difficulty` | Integer | Nullable | Difficulty rating (1-5) |
| `confidence` | Integer | Nullable | Confidence rating (1-5) |
| `notes` | String | Nullable | Progress notes |
| `resources` | JSON | Nullable | Study resources |
| `milestones` | JSON | Nullable | Achievement milestones |
| `createdAt` | DateTime | Default: now() | Creation timestamp |
| `updatedAt` | DateTime | Auto-updated | Last modification timestamp |

**Constraints:**
- Unique constraint on `(userId, module, topic)`

### Notification Table
**Manages user notifications and reminders**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | String | Primary Key, CUID | Notification ID |
| `userId` | String | Foreign Key | Recipient's UID |
| `senderId` | String | Not Null | Sender's UID |
| `senderName` | String | Not Null | Sender's display name |
| `title` | String | Not Null | Notification title |
| `body` | String | Not Null | Notification body |
| `type` | String | Not Null | Notification type |
| `data` | JSON | Nullable | Additional data |
| `read` | Boolean | Default: false | Read status |
| `readAt` | DateTime | Nullable | Read timestamp |
| `sentAt` | DateTime | Default: now() | Sent timestamp |
| `fcmMessageId` | String | Nullable | FCM message ID |
| `createdAt` | DateTime | Default: now() | Creation timestamp |

**Relationships:**
- `userId` → `User.uid` (Many-to-One)

## Supporting Tables

### Friendship Table
**Manages friend relationships and requests**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | String | Primary Key, CUID | Friendship ID |
| `requesterId` | String | Foreign Key | Requester's UID |
| `receiverId` | String | Foreign Key | Receiver's UID |
| `status` | String | Default: "pending" | Request status |
| `message` | String | Nullable | Request message |
| `requestedAt` | DateTime | Default: now() | Request timestamp |
| `respondedAt` | DateTime | Nullable | Response timestamp |
| `acceptedAt` | DateTime | Nullable | Acceptance timestamp |
| `createdAt` | DateTime | Default: now() | Creation timestamp |
| `updatedAt` | DateTime | Auto-updated | Last modification timestamp |

**Constraints:**
- Unique constraint on `(requesterId, receiverId)`

### Chat & ChatMessage Tables
**Real-time messaging system**

**Chat Table:**
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | String | Primary Key, CUID | Chat ID |
| `participant1Id` | String | Foreign Key | First participant's UID |
| `participant2Id` | String | Foreign Key | Second participant's UID |
| `lastMessageAt` | DateTime | Nullable | Last message timestamp |
| `createdAt` | DateTime | Default: now() | Creation timestamp |
| `updatedAt` | DateTime | Auto-updated | Last modification timestamp |

**ChatMessage Table:**
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | String | Primary Key, CUID | Message ID |
| `chatId` | String | Foreign Key | Chat ID |
| `senderId` | String | Foreign Key | Sender's UID |
| `content` | String | Not Null | Message content |
| `messageType` | String | Default: "text" | Message type |
| `attachments` | JSON | Nullable | Attachment data |
| `replyToId` | String | Foreign Key, Nullable | Reply to message ID |
| `isRead` | Boolean | Default: false | Read status |
| `readAt` | DateTime | Nullable | Read timestamp |
| `edited` | Boolean | Default: false | Edit status |
| `editedAt` | DateTime | Nullable | Edit timestamp |
| `reactions` | JSON | Nullable | Message reactions |
| `createdAt` | DateTime | Default: now() | Creation timestamp |
| `updatedAt` | DateTime | Auto-updated | Last modification timestamp |

### CourseworkFile Table
**File management and sharing**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | String | Primary Key, CUID | File ID |
| `fileName` | String | Not Null | Original filename |
| `storagePath` | String | Not Null | Storage path |
| `downloadUrl` | String | Not Null | Download URL |
| `uploadedBy` | String | Foreign Key | Uploader's UID |
| `fileSize` | Integer | Not Null | File size in bytes |
| `mimeType` | String | Not Null | MIME type |
| `isPublic` | Boolean | Default: false | Public visibility |
| `tags` | String[] | Not Null | File tags |
| `description` | String | Nullable | File description |
| `courseCode` | String | Not Null | Course code |
| `topic` | String | Not Null | Topic |
| `downloadCount` | Integer | Default: 0 | Download count |
| `lastDownloadedAt` | DateTime | Nullable | Last download timestamp |
| `uploadedAt` | DateTime | Default: now() | Upload timestamp |
| `updatedAt` | DateTime | Auto-updated | Last modification timestamp |

### Bug Table
**Bug tracking and reporting**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | String | Primary Key, CUID | Bug ID |
| `title` | String | Not Null | Bug title |
| `description` | String | Not Null | Bug description |
| `severity` | String | Not Null | Severity level |
| `category` | String | Not Null | Bug category |
| `status` | String | Default: "open" | Bug status |
| `priority` | Integer | Default: 3 | Priority level |
| `reporterId` | String | Foreign Key | Reporter's UID |
| `reporterName` | String | Not Null | Reporter's name |
| `reporterEmail` | String | Not Null | Reporter's email |
| `assignedTo` | String | Nullable | Assignee's UID |
| `assignedToName` | String | Nullable | Assignee's name |
| `stepsToReproduce` | String | Nullable | Reproduction steps |
| `expectedBehavior` | String | Nullable | Expected behavior |
| `actualBehavior` | String | Nullable | Actual behavior |
| `attachments` | String[] | Not Null | Attachment URLs |
| `tags` | String[] | Not Null | Bug tags |
| `votes` | Integer | Default: 0 | Vote count |
| `voters` | String[] | Not Null | Voter UIDs |
| `watchers` | String[] | Not Null | Watcher UIDs |
| `resolvedAt` | DateTime | Nullable | Resolution timestamp |
| `environment` | JSON | Nullable | Environment data |
| `comments` | JSON | Nullable | Bug comments |
| `createdAt` | DateTime | Default: now() | Creation timestamp |
| `updatedAt` | DateTime | Auto-updated | Last modification timestamp |

## Database Relationships

### Primary Relationships
1. **User → StudyGroup**: One-to-Many (User can create multiple groups)
2. **User → StudySession**: One-to-Many (User can create multiple sessions)
3. **User → ProgressTracking**: One-to-Many (User has multiple progress records)
4. **User → Notification**: One-to-Many (User receives multiple notifications)
5. **StudyGroup → GroupMember**: One-to-Many (Group has multiple members)
6. **StudyGroup → GroupMessage**: One-to-Many (Group has multiple messages)
7. **StudySession → StudySessionParticipant**: One-to-Many (Session has multiple participants)

### Many-to-Many Relationships
1. **User ↔ User** (Friendship): Many-to-Many through Friendship table
2. **User ↔ StudyGroup**: Many-to-Many through GroupMember table
3. **User ↔ StudySession**: Many-to-Many through StudySessionParticipant table

## Indexes and Performance

### Primary Indexes
- All tables have primary key indexes on `id` fields
- Unique indexes on `uid` and `email` in Users table
- Unique composite indexes on relationship tables

### Performance Considerations
- **JSON Fields**: Used for flexible data storage (preferences, availability, location)
- **Array Fields**: Used for tags, modules, and other list data
- **Cascade Deletes**: Properly configured to maintain referential integrity
- **Timestamp Indexes**: Created on frequently queried date fields

## Database Deployment

### Development Environment
- **Local PostgreSQL**: Version 14+ for development
- **Connection**: Via `DATABASE_URL` environment variable
- **Migrations**: Managed through Prisma migrations

### Production Environment
- **Hosted PostgreSQL**: Managed database service
- **Connection Pooling**: Configured for optimal performance
- **Backup Strategy**: Automated daily backups with point-in-time recovery
- **Monitoring**: Database performance monitoring and alerting

### Migration Strategy
- **Prisma Migrations**: Version-controlled schema changes
- **Zero-Downtime Deployments**: Careful migration planning
- **Rollback Procedures**: Tested rollback strategies for failed migrations

## Data Integrity and Constraints

### Referential Integrity
- All foreign key relationships properly defined
- Cascade delete rules configured appropriately
- Unique constraints prevent duplicate relationships

### Data Validation
- **Application Level**: Prisma schema validation
- **Database Level**: PostgreSQL constraints and triggers
- **Business Logic**: Custom validation in application code

### Security Considerations
- **Data Encryption**: Sensitive data encrypted at rest
- **Access Control**: Role-based access through application layer
- **Audit Trail**: Comprehensive logging of data changes
- **GDPR Compliance**: Data retention and deletion policies implemented
