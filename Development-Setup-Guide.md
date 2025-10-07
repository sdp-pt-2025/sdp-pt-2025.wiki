<!-- Page: Development-Setup-Guide -->

# Development Setup Guide

## Overview

This guide provides step-by-step instructions for setting up the Campus Study Buddy development environment. The project consists of a React frontend and Node.js backend with PostgreSQL database, all configured for local development.

## Prerequisites

### System Requirements

- **Operating System**: macOS, Linux, or Windows
- **Node.js**: Version 20.0.0 or higher
- **npm**: Version 10.0.0 or higher (comes with Node.js)
- **Git**: Latest version
- **PostgreSQL**: Version 14 or higher
- **Firebase Account**: For authentication and storage
- **OpenWeather API Key**: For weather functionality

### Required Software

#### 1. Node.js and npm
```bash
# Check current versions
node --version  # Should be >= 20.0.0
npm --version   # Should be >= 10.0.0

# If you need to install/update Node.js:
# Visit https://nodejs.org/ and download the LTS version
# Or use a version manager like nvm:

# Install nvm (macOS/Linux)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Install and use Node.js 20
nvm install 20
nvm use 20
```

#### 2. PostgreSQL
```bash
# macOS (using Homebrew)
brew install postgresql@14
brew services start postgresql@14

# Ubuntu/Debian
sudo apt update
sudo apt install postgresql postgresql-contrib

# Windows
# Download from https://www.postgresql.org/download/windows/

# Verify installation
psql --version
```

#### 3. Git
```bash
# Check if Git is installed
git --version

# If not installed:
# macOS: brew install git
# Ubuntu/Debian: sudo apt install git
# Windows: Download from https://git-scm.com/
```

## Project Setup

### 1. Clone the Repository

```bash
# Clone the repository
git clone https://github.com/your-username/campus-study-buddy.git
cd campus-study-buddy

# Verify project structure
ls -la
# Should show: backend/, frontend/, docs/, package.json, README.md
```

### 2. Install Dependencies

#### Root Dependencies
```bash
# Install root dependencies (concurrently for running both frontend and backend)
npm install
```

#### Backend Dependencies
```bash
# Navigate to backend directory
cd backend

# Install backend dependencies
npm install

# Return to root directory
cd ..
```

#### Frontend Dependencies
```bash
# Navigate to frontend directory
cd frontend

# Install frontend dependencies
npm install

# Return to root directory
cd ..
```

## Environment Configuration

### 1. Backend Environment Variables

Create the backend environment file:

```bash
# Navigate to backend directory
cd backend

# Copy the example environment file
cp env.example .env

# Edit the .env file with your configuration
nano .env  # or use your preferred editor
```

**Backend Environment Variables** (`.env`):

```env
# Server Configuration
PORT=8080
NODE_ENV=development

# Firebase Configuration
FIREBASE_PROJECT_ID=your-firebase-project-id
GOOGLE_APPLICATION_CREDENTIALS=./service-account.json

# Database Configuration
DATABASE_URL="postgresql://username:password@localhost:5432/campus_study_buddy_dev"

# CORS Configuration
CORS_ORIGIN=http://localhost:3000,http://localhost:5173

# External API Configuration
OPENWEATHER_API_KEY=your_openweather_api_key_here
WEATHER_CACHE_DURATION=300000

# File Upload Configuration
MAX_FILE_SIZE=10485760
ALLOWED_FILE_TYPES=application/pdf,image/jpeg,image/png

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Notification Configuration
FCM_SERVER_KEY=your_fcm_server_key_here
```

### 2. Frontend Environment Variables

Create the frontend environment file:

```bash
# Navigate to frontend directory
cd frontend

# Create .env file
touch .env

# Edit the .env file
nano .env  # or use your preferred editor
```

**Frontend Environment Variables** (`.env`):

```env
# Firebase Configuration
VITE_FIREBASE_API_KEY=your-firebase-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-firebase-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your-messaging-sender-id
VITE_FIREBASE_APP_ID=your-firebase-app-id
VITE_FIREBASE_MEASUREMENT_ID=your-measurement-id

# API Configuration
VITE_API_BASE_URL=http://localhost:8080
VITE_APP_NAME=Campus Study Buddy
VITE_APP_VERSION=1.0.0
```

## Database Setup

### 1. PostgreSQL Database Creation

```bash
# Connect to PostgreSQL as superuser
sudo -u postgres psql

# Create database and user
CREATE DATABASE campus_study_buddy_dev;
CREATE USER campus_buddy_user WITH PASSWORD 'your_secure_password';
GRANT ALL PRIVILEGES ON DATABASE campus_study_buddy_dev TO campus_buddy_user;

# Exit PostgreSQL
\q
```

### 2. Prisma Database Setup

```bash
# Navigate to backend directory
cd backend

# Generate Prisma client
npx prisma generate

# Run database migrations
npx prisma migrate dev

# (Optional) Seed the database with sample data
npm run seed:db

# Verify database connection
npx prisma studio
# This opens a web interface at http://localhost:5555
```

## Firebase Setup

### 1. Firebase Project Configuration

1. **Create Firebase Project**:
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Click "Create a project"
   - Follow the setup wizard

2. **Enable Authentication**:
   - In Firebase Console, go to "Authentication"
   - Click "Get started"
   - Go to "Sign-in method" tab
   - Enable "Email/Password" provider

3. **Enable Firestore Database**:
   - Go to "Firestore Database"
   - Click "Create database"
   - Choose "Start in test mode" for development
   - Select a location

4. **Enable Storage**:
   - Go to "Storage"
   - Click "Get started"
   - Choose "Start in test mode"
   - Select a location

### 2. Service Account Setup

1. **Generate Service Account Key**:
   - Go to Firebase Console → Project Settings → Service Accounts
   - Click "Generate new private key"
   - Download the JSON file

2. **Configure Service Account**:
   ```bash
   # Navigate to backend directory
   cd backend
   
   # Copy the service account file
   cp /path/to/your/service-account.json ./service-account.json
   
   # Set proper permissions
   chmod 600 service-account.json
   ```

### 3. Firebase Web App Configuration

1. **Add Web App**:
   - In Firebase Console, click "Add app" → Web
   - Register your app with a nickname
   - Copy the configuration object

2. **Update Frontend Configuration**:
   - Use the copied configuration in your frontend `.env` file
   - The configuration should look like:
   ```javascript
   const firebaseConfig = {
     apiKey: "your-api-key",
     authDomain: "your-project.firebaseapp.com",
     projectId: "your-project-id",
     storageBucket: "your-project.appspot.com",
     messagingSenderId: "your-sender-id",
     appId: "your-app-id"
   };
   ```

## External API Setup

### 1. OpenWeather API

1. **Sign up for OpenWeather API**:
   - Visit [OpenWeatherMap](https://openweathermap.org/api)
   - Create a free account
   - Generate an API key

2. **Configure API Key**:
   ```bash
   # Add to backend .env file
   OPENWEATHER_API_KEY=your_openweather_api_key_here
   ```

### 2. FCM (Firebase Cloud Messaging)

1. **Enable FCM**:
   - In Firebase Console, go to "Cloud Messaging"
   - Click "Get started"

2. **Get Server Key**:
   - Go to Project Settings → Cloud Messaging
   - Copy the "Server key"

3. **Configure Server Key**:
   ```bash
   # Add to backend .env file
   FCM_SERVER_KEY=your_fcm_server_key_here
   ```

## Running the Application

### 1. Development Mode (Recommended)

#### Option A: Run Both Services Separately

**Terminal 1 - Backend**:
```bash
# Navigate to backend directory
cd backend

# Start backend development server
npm run dev

# Backend will be available at http://localhost:8080
```

**Terminal 2 - Frontend**:
```bash
# Navigate to frontend directory
cd frontend

# Start frontend development server
npm run dev

# Frontend will be available at http://localhost:5173
```

#### Option B: Run Both Services Together

```bash
# From root directory
npm run dev

# This uses concurrently to run both frontend and backend
# Frontend: http://localhost:5173
# Backend: http://localhost:8080
```

### 2. Production Mode

#### Backend Production
```bash
# Navigate to backend directory
cd backend

# Build and start production server
npm run build
npm start
```

#### Frontend Production
```bash
# Navigate to frontend directory
cd frontend

# Build for production
npm run build

# Preview production build
npm run preview
```

## Verification

### 1. Backend Health Check

```bash
# Test backend health endpoint
curl http://localhost:8080/health

# Expected response:
{
  "status": "healthy",
  "timestamp": "2025-01-20T10:00:00.000Z",
  "uptime": 123.456
}
```

### 2. Frontend Access

1. **Open Browser**: Navigate to `http://localhost:5173`
2. **Verify Loading**: The Campus Study Buddy landing page should load
3. **Check Console**: Open browser dev tools and verify no errors

### 3. Database Connection

```bash
# Navigate to backend directory
cd backend

# Test database connection
npx prisma db pull

# Should complete without errors
```

### 4. Firebase Connection

```bash
# Test Firebase authentication
# Try to register a new user in the frontend
# Check Firebase Console for new user
```

## Development Tools

### 1. Code Quality Tools

#### ESLint (Code Linting)
```bash
# Backend linting
cd backend
npm run lint
npm run lint:fix

# Frontend linting
cd frontend
npm run lint
```

#### Prettier (Code Formatting)
```bash
# Backend formatting
cd backend
npm run format
npm run format:check

# Frontend formatting
cd frontend
npm run format
npm run format:check
```

### 2. Testing

#### Backend Testing
```bash
# Navigate to backend directory
cd backend

# Run all tests
npm test

# Run tests with coverage
npm run test:coverage

# Run tests in watch mode
npm run test:watch
```

#### Frontend Testing
```bash
# Navigate to frontend directory
cd frontend

# Run tests (when implemented)
npm test
```

### 3. Database Management

#### Prisma Studio
```bash
# Navigate to backend directory
cd backend

# Open Prisma Studio
npx prisma studio

# Access at http://localhost:5555
```

#### Database Migrations
```bash
# Create new migration
npx prisma migrate dev --name your_migration_name

# Reset database
npx prisma migrate reset

# Deploy migrations
npx prisma migrate deploy
```

## Docker Development (Optional)

### 1. Backend Docker Setup

```bash
# Navigate to backend directory
cd backend

# Build development Docker image
docker build -f Dockerfile.dev -t campus-buddy-backend-dev .

# Run backend in Docker
docker run -p 8080:8080 --env-file .env campus-buddy-backend-dev
```

### 2. Full Stack Docker Setup

```bash
# From root directory
# Create docker-compose.yml (if not exists)
docker-compose up -d

# View logs
docker-compose logs -f
```

## Troubleshooting

### Common Issues

#### 1. Node.js Version Issues
```bash
# Error: Node.js version mismatch
# Solution: Use Node.js 20+
nvm use 20
# or install Node.js 20 from https://nodejs.org/
```

#### 2. Database Connection Issues
```bash
# Error: Database connection failed
# Solutions:
# 1. Check PostgreSQL is running
sudo systemctl status postgresql  # Linux
brew services list | grep postgresql  # macOS

# 2. Verify database exists
psql -U postgres -c "\l" | grep campus_study_buddy_dev

# 3. Check connection string in .env
echo $DATABASE_URL
```

#### 3. Firebase Authentication Issues
```bash
# Error: Firebase auth not working
# Solutions:
# 1. Verify service account file exists
ls -la backend/service-account.json

# 2. Check Firebase project ID
grep FIREBASE_PROJECT_ID backend/.env

# 3. Verify Firebase console configuration
```

#### 4. Port Already in Use
```bash
# Error: Port 8080 already in use
# Solutions:
# 1. Find process using port
lsof -i :8080  # macOS/Linux
netstat -ano | findstr :8080  # Windows

# 2. Kill process
kill -9 <PID>  # macOS/Linux
taskkill /PID <PID> /F  # Windows

# 3. Or change port in .env
PORT=8081
```

#### 5. Environment Variables Not Loading
```bash
# Error: Environment variables not found
# Solutions:
# 1. Check .env file exists
ls -la .env

# 2. Verify .env file format (no spaces around =)
# Correct: PORT=8080
# Incorrect: PORT = 8080

# 3. Restart development server
npm run dev
```

### Debug Mode

#### Backend Debug
```bash
# Navigate to backend directory
cd backend

# Run with debug logging
DEBUG=* npm run dev

# Or with specific debug namespace
DEBUG=app:* npm run dev
```

#### Frontend Debug
```bash
# Navigate to frontend directory
cd frontend

# Run with verbose logging
npm run dev -- --debug
```

### Getting Help

#### 1. Check Logs
```bash
# Backend logs
cd backend
npm run dev  # Check console output

# Frontend logs
cd frontend
npm run dev  # Check console output
```

#### 2. Verify Dependencies
```bash
# Check for outdated packages
npm outdated

# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

#### 3. Database Issues
```bash
# Reset database
cd backend
npx prisma migrate reset

# Regenerate Prisma client
npx prisma generate
```

## Development Workflow

### 1. Daily Development

```bash
# Start development environment
npm run dev

# Make changes to code
# Frontend: http://localhost:5173
# Backend: http://localhost:8080

# Run tests
cd backend && npm test
cd frontend && npm test

# Commit changes
git add .
git commit -m "feat: add new feature"
git push
```

### 2. Feature Development

```bash
# Create feature branch
git checkout -b feature/new-feature

# Make changes and test
npm run dev
npm test

# Commit and push
git add .
git commit -m "feat: implement new feature"
git push origin feature/new-feature

# Create pull request
```

### 3. Database Changes

```bash
# Navigate to backend directory
cd backend

# Modify schema in prisma/schema.prisma
# Create migration
npx prisma migrate dev --name add_new_table

# Update Prisma client
npx prisma generate

# Test changes
npm test
```

## Additional Resources

### Documentation
- [Node.js Documentation](https://nodejs.org/docs/)
- [React Documentation](https://react.dev/)
- [Prisma Documentation](https://www.prisma.io/docs/)
- [Firebase Documentation](https://firebase.google.com/docs)
- [Vite Documentation](https://vitejs.dev/)

### Community
- [GitHub Issues](https://github.com/your-username/campus-study-buddy/issues)
- [Discord Server](https://discord.gg/your-server)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/campus-study-buddy)

### Tools
- [Postman](https://www.postman.com/) - API testing
- [Insomnia](https://insomnia.rest/) - API testing
- [DBeaver](https://dbeaver.io/) - Database management
- [VS Code](https://code.visualstudio.com/) - Recommended IDE