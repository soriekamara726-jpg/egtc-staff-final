# Render Deployment Guide

## Backend API Server Deployment

This project includes a full Express.js backend with REST API endpoints ready for Render deployment.

### Quick Deploy to Render

1. Push your code to GitHub
2. Go to Render Dashboard
3. Click New ? Web Service
4. Connect your GitHub repository
5. Use these settings:
   - Build Command: npm install && npm run build
   - Start Command: npm start
   - Health Check Path: /api/health

### Required Environment Variables

Set these in Render Environment tab:

- FIREBASE_PROJECT_ID - Your Firebase project ID
- FIREBASE_CLIENT_EMAIL - Firebase Admin SDK service account email
- FIREBASE_PRIVATE_KEY - Firebase Admin SDK private key (include \n for newlines)
- SMTP_HOST - SMTP server (optional, for email)
- SMTP_PORT - SMTP port (default: 587)
- SMTP_USER - SMTP username
- SMTP_PASS - SMTP password
- EMAIL_FROM - From email address
- PORT - Auto-set by Render

### Firebase Admin SDK Setup

1. Go to Firebase Console
2. Project Settings ? Service Accounts
3. Generate new private key
4. Copy values to Render environment variables

### API Endpoints

POST /api/auth/login - Login with Firebase ID token
POST /api/auth/verify - Verify Firebase ID token
POST /api/auth/logout - Logout
GET /api/users - Get all users (admin)
GET /api/users/:id - Get user by ID
POST /api/users - Create user (admin)
PUT /api/users/:id - Update user
DELETE /api/users/:id - Delete user (admin)
GET /api/departments - Get all departments
POST /api/departments - Create department (admin)
GET /api/forms - Get all forms
POST /api/forms - Create form
PUT /api/forms/:id - Update form
DELETE /api/forms/:id - Delete form
GET /api/locations - Get all locations
POST /api/locations - Create location (admin)
GET /api/clinics - Get all clinics
POST /api/clinics - Create clinic (admin)
GET /api/audit - Get audit logs (admin/supervisor)
POST /api/notify - Send email notification
GET /api/health - Health check
