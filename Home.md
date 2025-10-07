# Campus Study Buddy - Project Documentation

Welcome to the comprehensive documentation for **Campus Study Buddy**, a university-focused study collaboration platform designed to help students find study partners, create study groups, track progress, and schedule study sessions.

## 🎓 About Campus Study Buddy

Campus Study Buddy is a full-stack web application that serves as a university community forum and social media platform to improve students' experience with university work. The platform facilitates academic collaboration through intelligent partner matching, group study sessions, progress tracking, and comprehensive scheduling tools.

### Core Mission
To create a supportive academic community where students can easily find compatible study partners, join or create study groups, track their academic progress, and maintain accountability through structured study sessions.

## 🚀 Key Features

- **🤝 Study Partner Matching**: Find compatible study partners based on shared modules, study preferences, and availability
- **👥 Study Groups**: Create and join study groups with chat functionality, file sharing, and goal setting
- **📊 Progress Tracking**: Log study hours, track completed topics, and visualize learning progress
- **📅 Session Planning**: Schedule study sessions with automated reminders and notifications
- **💬 Real-time Chat**: Integrated chat system for group discussions and partner communication
- **📁 File Sharing**: Share study materials, notes, and resources within groups
- **🔔 Smart Notifications**: Personalized reminders and updates for study sessions and group activities

## 🏗️ Architecture Overview

Campus Study Buddy follows a modern, scalable architecture:

- **Frontend**: React.js with Vite, Tailwind CSS, and Radix UI components
- **Backend**: Node.js with Express.js and comprehensive RESTful APIs
- **Database**: PostgreSQL with Prisma ORM for robust data management
- **Authentication**: Firebase Authentication for secure user management
- **Real-time Communication**: Socket.io for live chat and notifications
- **Deployment**: Multi-platform deployment with CI/CD pipelines

## 📚 Documentation Structure

### Getting Started
- [Development Setup Guide](Development-Setup) - Complete environment setup instructions
- [Installation Guide](Installation-Guide) - Step-by-step installation process
- [Configuration](Configuration) - Environment variables and configuration setup

### Core Documentation
- [Features Documentation](Features) - Detailed feature descriptions and usage
- [API Reference](API-Reference) - Complete API endpoint documentation
- [Database Schema](Database-Schema) - Database structure and relationships
- [Architecture Overview](Architecture) - System design and component interactions

### Development & Testing
- [Testing Guide](Testing-Guide) - Testing strategy, coverage, and user feedback
- [Git Workflow](Git-Workflow) - Version control methodology and conventions
- [Project Management](Project-Management) - Agile methodology and collaboration practices

### Deployment & Operations
- [Deployment Guide](Deployment-Guide) - Production deployment and CI/CD
- [Technology Stack](Technology-Stack) - Complete technology choices and justifications
- [Third-Party Dependencies](Third-Party-Dependencies) - External libraries and services

### User Resources
- [User Guide](User-Guide) - End-user documentation and workflows
- [FAQ](FAQ) - Frequently asked questions and troubleshooting
- [Contributing Guidelines](Contributing) - How to contribute to the project

## 🎯 Project Goals

### Academic Impact
- Improve student collaboration and learning outcomes
- Reduce academic isolation through community building
- Provide tools for effective study session planning and execution

### Technical Excellence
- Maintain high code quality with comprehensive testing
- Ensure scalability and performance optimization
- Follow modern development best practices and security standards

### User Experience
- Create an intuitive, accessible interface for all students
- Provide responsive design for multiple device types
- Implement robust notification and communication systems

## 🔧 Quick Start

For developers looking to get started quickly:

1. **Clone the repository**
   ```bash
   git clone https://github.com/sdp-pt-2025/sdp-pt-2025.git
   cd sdp-pt-2025
   ```

2. **Set up the backend**
   ```bash
   cd backend
   npm install
   cp env.example .env
   # Configure your environment variables
   npm run dev
   ```

3. **Set up the frontend**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

4. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:8080

For detailed setup instructions, see our [Development Setup Guide](Development-Setup).

## 📊 Project Status

- **Current Sprint**: Sprint 3
- **Development Status**: Active Development
- **Test Coverage**: >50% (targeting 80%+)
- **Documentation Coverage**: Comprehensive
- **Deployment Status**: Multi-environment deployment ready

## 🤝 Contributing

We welcome contributions from the community! Please see our [Contributing Guidelines](Contributing) for information on:
- Code style and standards
- Pull request process
- Issue reporting
- Development workflow

## 📞 Support & Contact

- **Project Repository**: [GitHub Repository](https://github.com/sdp-pt-2025/sdp-pt-2025)
- **Issues**: [GitHub Issues](https://github.com/sdp-pt-2025/sdp-pt-2025/issues)
- **Documentation**: This wiki serves as the primary documentation source

## 📄 License

This project is developed as part of the COMS3011A/COMS3028A Software Design Project at the University of the Witwatersrand.

---

**Last Updated**: January 2025  
**Documentation Version**: 1.0  
**Project Version**: 1.0.0