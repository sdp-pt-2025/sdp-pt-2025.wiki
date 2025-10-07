<!-- Page: Deployment-Guide -->

# Deployment Guide

## Overview

This guide provides comprehensive instructions for deploying Campus Study Buddy to various platforms. The application supports multiple deployment strategies including cloud platforms, containerized deployments, and traditional server deployments.

## Deployment Architecture

### Current Deployment Strategy
- **Frontend**: Vercel (Static Site Hosting)
- **Backend**: Render (Web Service Hosting)
- **Database**: PostgreSQL (Managed Database)
- **Authentication**: Firebase (Google Cloud)
- **File Storage**: Firebase Storage
- **CDN**: Vercel Edge Network

### Deployment Flow
GitHub Repository
↓
GitHub Actions (CI/CD)
↓

 Frontend │ Backend 
 (Vercel) │ (Render) 

↓ ↓

 Firebase │ PostgreSQL
 (Auth/Storage)│ (Database) 


## Prerequisites

### Required Accounts
- **GitHub**: Source code repository
- **Vercel**: Frontend deployment
- **Render**: Backend deployment
- **Firebase**: Authentication and storage
- **PostgreSQL Provider**: Database hosting

### Required Tools
- **Git**: Version control
- **Node.js**: 20+ for local development
- **Docker**: For containerized deployments (optional)
- **CLI Tools**: Vercel CLI, Firebase CLI

## Environment Configuration

### Production Environment Variables

#### Backend Environment Variables
```env
# Server Configuration
NODE_ENV=production
PORT=8080

# Database Configuration
DATABASE_URL=postgresql://username:password@host:port/database

# Firebase Configuration
FIREBASE_PROJECT_ID=your-production-project-id
GOOGLE_APPLICATION_CREDENTIALS=./service-account.json

# CORS Configuration
CORS_ORIGIN=https://your-frontend-domain.vercel.app

# External API Configuration
OPENWEATHER_API_KEY=your_production_openweather_api_key
WEATHER_CACHE_DURATION=300000

# File Upload Configuration
MAX_FILE_SIZE=10485760
ALLOWED_FILE_TYPES=application/pdf,image/jpeg,image/png

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Notification Configuration
FCM_SERVER_KEY=your_production_fcm_server_key
```

#### Frontend Environment Variables
```env
# Firebase Configuration
VITE_FIREBASE_API_KEY=your-production-firebase-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-production-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your-messaging-sender-id
VITE_FIREBASE_APP_ID=your-firebase-app-id
VITE_FIREBASE_MEASUREMENT_ID=your-measurement-id

# API Configuration
VITE_API_BASE_URL=https://your-backend-domain.onrender.com
VITE_APP_NAME=Campus Study Buddy
VITE_APP_VERSION=1.0.0
```

## Platform-Specific Deployments

### 1. Frontend Deployment (Vercel)

#### Automatic Deployment
1. **Connect Repository**:
   ```bash
   # Install Vercel CLI
   npm i -g vercel
   
   # Login to Vercel
   vercel login
   
   # Link project
   vercel link
   ```

2. **Configure Project**:
   - Go to [Vercel Dashboard](https://vercel.com/dashboard)
   - Import your GitHub repository
   - Set build settings:
     - **Framework Preset**: Vite
     - **Root Directory**: `frontend`
     - **Build Command**: `npm run build`
     - **Output Directory**: `dist`

3. **Environment Variables**:
   - Add all frontend environment variables in Vercel dashboard
   - Set production values for Firebase and API URLs

#### Manual Deployment
```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Build for production
npm run build

# Deploy to Vercel
vercel --prod
```

#### Vercel Configuration
Create `vercel.json` in frontend directory:
```json
{
  "version": 2,
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/static-build",
      "config": {
        "distDir": "dist"
      }
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "/index.html"
    }
  ],
  "env": {
    "VITE_API_BASE_URL": "@api-base-url"
  }
}
```

### 2. Backend Deployment (Render)

#### Automatic Deployment
1. **Connect Repository**:
   - Go to [Render Dashboard](https://dashboard.render.com)
   - Click "New" → "Web Service"
   - Connect your GitHub repository

2. **Configure Service**:
   - **Name**: `campus-study-buddy-api`
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Root Directory**: `backend`

3. **Environment Variables**:
   - Add all backend environment variables
   - Upload service account JSON file

#### Manual Deployment
```bash
# Navigate to backend directory
cd backend

# Install dependencies
npm install --production

# Start production server
npm start
```

#### Render Configuration
The `render.yaml` file is already configured:
```yaml
services:
  - type: web
    name: campus-study-buddy-api
    env: node
    plan: free
    buildCommand: npm install
    startCommand: npm start
    envVars:
      - key: NODE_ENV
        value: production
      - key: PORT
        value: 8080
      - key: FIREBASE_PROJECT_ID
        value: sd2025law
      - key: CORS_ORIGIN
        value: https://campus-study.vercel.app
```

### 3. Database Deployment

#### PostgreSQL Setup
1. **Choose Provider**:
   - **Render PostgreSQL**: Free tier available
   - **Supabase**: PostgreSQL with additional features
   - **Railway**: Simple PostgreSQL hosting
   - **AWS RDS**: Enterprise-grade solution

2. **Database Configuration**:
   ```sql
   -- Create database
   CREATE DATABASE campus_study_buddy_prod;
   
   -- Create user
   CREATE USER campus_buddy_user WITH PASSWORD 'secure_password';
   
   -- Grant permissions
   GRANT ALL PRIVILEGES ON DATABASE campus_study_buddy_prod TO campus_buddy_user;
   ```

3. **Run Migrations**:
   ```bash
   # Navigate to backend directory
   cd backend
   
   # Set production database URL
   export DATABASE_URL="postgresql://user:pass@host:port/database"
   
   # Run migrations
   npx prisma migrate deploy
   
   # Generate Prisma client
   npx prisma generate
   ```

### 4. Firebase Configuration

#### Production Firebase Setup
1. **Create Production Project**:
   - Go to [Firebase Console](https://console.firebase.google.com)
   - Create new project: `campus-study-buddy-prod`
   - Enable required services

2. **Configure Authentication**:
   - Enable Email/Password authentication
   - Configure authorized domains
   - Set up OAuth providers if needed

3. **Configure Firestore**:
   - Create Firestore database
   - Set up security rules
   - Configure indexes

4. **Configure Storage**:
   - Enable Cloud Storage
   - Set up security rules
   - Configure CORS

5. **Generate Service Account**:
   - Go to Project Settings → Service Accounts
   - Generate new private key
   - Download JSON file
   - Upload to deployment platform

## Docker Deployment

### 1. Backend Docker Deployment

#### Production Dockerfile
```dockerfile
# Multi-stage build for production
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci --only=production

# Copy source code
COPY . .

# Generate Prisma client
RUN npx prisma generate

# Production stage
FROM node:20-alpine AS production

WORKDIR /app

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

# Copy built application
COPY --from=builder --chown=nodejs:nodejs /app .

USER nodejs

# Expose port
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1

# Start application
CMD ["node", "server.js"]
```

#### Build and Deploy
```bash
# Build Docker image
docker build -t campus-study-buddy-backend .

# Run container
docker run -d \
  --name campus-buddy-api \
  -p 8080:8080 \
  -e NODE_ENV=production \
  -e DATABASE_URL="postgresql://user:pass@host:port/database" \
  -e FIREBASE_PROJECT_ID="your-project-id" \
  campus-study-buddy-backend
```

### 2. Frontend Docker Deployment

#### Frontend Dockerfile
```dockerfile
# Build stage
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci

# Copy source code
COPY . .

# Build application
RUN npm run build

# Production stage
FROM nginx:alpine AS production

# Copy built files
COPY --from=builder /app/dist /usr/share/nginx/html

# Copy nginx configuration
COPY nginx.conf /etc/nginx/nginx.conf

# Expose port
EXPOSE 80

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
```

#### Nginx Configuration
```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    # Handle client-side routing
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

### 3. Docker Compose Deployment

#### docker-compose.yml
```yaml
version: '3.8'

services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "80:80"
    environment:
      - VITE_API_BASE_URL=http://backend:8080
    depends_on:
      - backend

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://user:pass@db:5432/campus_study_buddy
      - FIREBASE_PROJECT_ID=your-project-id
    depends_on:
      - db

  db:
    image: postgres:14-alpine
    environment:
      - POSTGRES_DB=campus_study_buddy
      - POSTGRES_USER=campus_buddy_user
      - POSTGRES_PASSWORD=secure_password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  postgres_data:
```

#### Deploy with Docker Compose
```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## CI/CD Pipeline

### GitHub Actions Workflow

#### Backend CI/CD
```yaml
name: Backend CI/CD

on:
  push:
    branches: [main]
    paths: ['backend/**']
  pull_request:
    branches: [main]
    paths: ['backend/**']

jobs:
  test:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend

    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: backend/package-lock.json

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Run linting
        run: npm run lint

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Deploy to Render
        uses: johnbeynon/render-deploy-action@v0.0.8
        with:
          service-id: ${{ secrets.RENDER_SERVICE_ID }}
          api-key: ${{ secrets.RENDER_API_KEY }}
```

#### Frontend CI/CD
```yaml
name: Frontend CI/CD

on:
  push:
    branches: [main]
    paths: ['frontend/**']
  pull_request:
    branches: [main]
    paths: ['frontend/**']

jobs:
  test:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend

    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Run linting
        run: npm run lint

      - name: Build
        run: npm run build

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          working-directory: ./frontend
```

### Required Secrets
Configure these secrets in GitHub repository settings:

#### Backend Secrets
- `RENDER_SERVICE_ID`: Render service ID
- `RENDER_API_KEY`: Render API key
- `DATABASE_URL`: Production database URL
- `FIREBASE_PROJECT_ID`: Firebase project ID
- `FIREBASE_PRIVATE_KEY`: Firebase private key
- `FCM_SERVER_KEY`: Firebase Cloud Messaging server key

#### Frontend Secrets
- `VERCEL_TOKEN`: Vercel authentication token
- `VERCEL_ORG_ID`: Vercel organization ID
- `VERCEL_PROJECT_ID`: Vercel project ID
- `VITE_FIREBASE_API_KEY`: Firebase API key
- `VITE_API_BASE_URL`: Backend API URL

## Deployment Process

### 1. Pre-Deployment Checklist

#### Code Quality
- [ ] All tests pass locally
- [ ] Code is linted and formatted
- [ ] No security vulnerabilities
- [ ] Environment variables configured
- [ ] Database migrations ready

#### Configuration
- [ ] Production environment variables set
- [ ] Firebase project configured
- [ ] Database connection tested
- [ ] CORS origins configured
- [ ] SSL certificates ready

#### Monitoring
- [ ] Health check endpoints working
- [ ] Logging configured
- [ ] Error tracking set up
- [ ] Performance monitoring ready

### 2. Deployment Steps

#### Automated Deployment
1. **Push to Main Branch**:
   ```bash
   git add .
   git commit -m "feat: deploy new feature"
   git push origin main
   ```

2. **Monitor CI/CD Pipeline**:
   - Check GitHub Actions status
   - Verify tests pass
   - Monitor deployment logs

3. **Verify Deployment**:
   - Test health endpoints
   - Verify frontend loads
   - Check database connectivity
   - Test authentication flow

#### Manual Deployment
1. **Backend Deployment**:
   ```bash
   # Navigate to backend
   cd backend
   
   # Install dependencies
   npm install --production
   
   # Run migrations
   npx prisma migrate deploy
   
   # Start server
   npm start
   ```

2. **Frontend Deployment**:
   ```bash
   # Navigate to frontend
   cd frontend
   
   # Install dependencies
   npm install
   
   # Build for production
   npm run build
   
   # Deploy to Vercel
   vercel --prod
   ```

### 3. Post-Deployment Verification

#### Health Checks
```bash
# Backend health check
curl https://your-backend-domain.onrender.com/health

# Frontend accessibility
curl -I https://your-frontend-domain.vercel.app

# Database connectivity
# Check through application logs
```

#### Functional Testing
- [ ] User registration works
- [ ] Authentication flow complete
- [ ] Study group creation
- [ ] File upload functionality
- [ ] Real-time chat
- [ ] Progress tracking

#### Performance Testing
- [ ] Page load times < 3 seconds
- [ ] API response times < 500ms
- [ ] Database query performance
- [ ] Memory usage within limits

## Monitoring & Maintenance

### 1. Application Monitoring

#### Health Monitoring
- **Uptime Monitoring**: UptimeRobot or similar
- **Performance Monitoring**: Vercel Analytics, Render metrics
- **Error Tracking**: Sentry or similar
- **Log Aggregation**: Centralized logging system

#### Key Metrics
- **Response Time**: API endpoint performance
- **Error Rate**: 4xx/5xx error percentage
- **Uptime**: Service availability
- **User Metrics**: Active users, session duration

### 2. Database Monitoring

#### Performance Metrics
- **Query Performance**: Slow query identification
- **Connection Pool**: Active connections
- **Storage Usage**: Database size growth
- **Backup Status**: Backup completion and restoration

#### Maintenance Tasks
```bash
# Regular database maintenance
npx prisma migrate deploy
npx prisma generate
npx prisma db seed

# Performance optimization
npx prisma studio  # Monitor queries
```

### 3. Security Monitoring

#### Security Checks
- **Dependency Vulnerabilities**: Regular npm audit
- **SSL Certificate**: Expiration monitoring
- **Firewall Rules**: Network security
- **Access Logs**: Unusual activity detection

#### Security Updates
```bash
# Update dependencies
npm update

# Security audit
npm audit
npm audit fix

# Update Docker images
docker pull node:20-alpine
```

## Troubleshooting

### Common Deployment Issues

#### 1. Build Failures
```bash
# Check Node.js version
node --version

# Clear npm cache
npm cache clean --force

# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

#### 2. Environment Variable Issues
```bash
# Verify environment variables
echo $DATABASE_URL
echo $FIREBASE_PROJECT_ID

# Check .env file format
cat .env | grep -v '^#'
```

#### 3. Database Connection Issues
```bash
# Test database connection
npx prisma db pull

# Check database URL format
# Should be: postgresql://user:password@host:port/database
```

#### 4. CORS Issues
```bash
# Verify CORS configuration
curl -H "Origin: https://your-frontend-domain.vercel.app" \
     -H "Access-Control-Request-Method: POST" \
     -H "Access-Control-Request-Headers: X-Requested-With" \
     -X OPTIONS \
     https://your-backend-domain.onrender.com/api/health
```

### Rollback Procedures

#### Frontend Rollback
```bash
# Vercel rollback
vercel rollback [deployment-url]

# Or redeploy previous version
git checkout [previous-commit]
vercel --prod
```

#### Backend Rollback
```bash
# Render rollback
# Use Render dashboard to rollback to previous deployment

# Or redeploy previous version
git checkout [previous-commit]
git push origin main
```

#### Database Rollback
```bash
# Rollback migration
npx prisma migrate resolve --rolled-back [migration-name]

# Or restore from backup
# Contact database provider for backup restoration
```

## Scaling Considerations

### Horizontal Scaling
- **Load Balancers**: Multiple backend instances
- **Database Replicas**: Read replicas for performance
- **CDN**: Global content delivery
- **Caching**: Redis for session storage

### Vertical Scaling
- **Resource Upgrades**: More CPU/memory
- **Database Optimization**: Query optimization
- **Connection Pooling**: Efficient database connections
- **Compression**: Response compression

### Cost Optimization
- **Resource Monitoring**: Track usage patterns
- **Auto-scaling**: Scale based on demand
- **Caching**: Reduce database load
- **CDN**: Reduce bandwidth costs

This deployment guide provides comprehensive instructions for deploying Campus Study Buddy across multiple platforms with proper monitoring, security, and maintenance procedures.