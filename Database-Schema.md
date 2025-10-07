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
