# Backend Implementation Guide for EGTC Staff Medical Treatment System

## Overview

This document provides a complete roadmap for implementing a production-ready backend for your EGTC Staff Medical Treatment System. Your project already has the Express server structure and API routes — this guide focuses on replacing the broken `localStorage`-based database with a proper Firebase Firestore integration.

## Current Issues

1. **`src/services/db.ts` uses `localStorage`** — This is a browser API that doesn't exist in Node.js
2. **No real authentication** — The auth middleware uses user IDs as tokens without JWT verification
3. **No data persistence** — All data is lost on server restart

## Solution Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Express.js     │────▶│  Firebase Admin  │────▶│  Firestore      │
│  Server         │     │  SDK             │     │  Database       │
│  (server.ts)    │     │  (firebase-admin)│     │                 │
└─────────────────┘     └──────────────────┘     └─────────────────┘
        │
        ▼
┌─────────────────┐     ┌──────────────────┐
│  API Routes     │────▶│  Auth Middleware │
│  (src/routes/)  │     │  (JWT + Firebase)│
└─────────────────┘     └──────────────────┘
```

## Step-by-Step Implementation

### Step 1: Install Firebase Admin SDK

Run this command in your terminal:

```bash
npm install firebase-admin
```

### Step 2: Set Up Firebase Service Account

1. Go to Firebase Console → Project Settings → Service Accounts
2. Click "Generate new private key"
3. Download the JSON file and save it as `firebase-service-account.json` in your project root
4. Add this to your `.gitignore`:
   ```
   firebase-service-account.json
   ```

### Step 3: Create Firebase Admin Service

Create a new file `src/services/firebase-admin.ts` with:
- Import firebase-admin
- Initialize with service account credentials from environment variables
- Export the admin instance and firestore reference
- Handle both production (environment variable) and development (JSON file) configurations

### Step 4: Rewrite Database Service

Update `src/services/db.ts` to:
- Remove all `localStorage` references
- Import the Firebase Admin service
- Replace each localStorage operation with equivalent Firestore operations:
  - `localStorage.getItem(KEY)` → `db.collection(collectionName).doc(id).get()`
  - `localStorage.setItem(KEY, data)` → `db.collection(collectionName).doc(id).set(data)`
  - Keep the same function signatures so routes don't need changes
- Use these Firestore collection names: `users`, `departments`, `forms`, `locations`, `clinics`, `audit_logs`
- Handle async operations properly with await
- Add proper error handling for database operations

### Step 5: Update Authentication Middleware

Modify `src/middleware/auth.ts` to:
- Use Firebase Admin SDK's `verifyIdToken()` method to verify JWT tokens
- Extract the user UID from the verified token
- Query Firestore to get the full user object
- Attach the user to `req.user`
- Handle token expiration and invalid tokens gracefully

### Step 6: Update Environment Variables

Add to your `.env` file:
```
# Firebase Admin SDK
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_CLIENT_EMAIL=your-service-account-email
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
```

Or alternatively, use the JSON file approach:
```
GOOGLE_APPLICATION_CREDENTIALS=./firebase-service-account.json
```

### Step 7: Add Health Check and Database Connection Verification

Create a startup check that:
- Verifies Firebase connection on server start
- Logs any connection errors clearly
- Provides helpful error messages for common configuration issues

### Step 8: Test the Backend

1. Start the server with `npm run dev`
2. Test the health endpoint: `GET /api/health`
3. Test authentication with a valid Firebase ID token
4. Test CRUD operations for each resource type
5. Verify audit logging is working

## Collection Mappings

| Current Key | Firestore Collection |
|-------------|---------------------|
| `medstaff_users` | `users` |
| `medstaff_forms` | `forms` |
| `medstaff_depts` | `departments` |
| `medstaff_audit` | `audit_logs` |
| `medstaff_locations` | `locations` |
| `medstaff_clinics` | `clinics` |

## Important Considerations

### Data Migration
If you have existing data in localStorage, you'll need to migrate it to Firestore. Consider:
- Creating a one-time migration script
- Exporting localStorage data as JSON
- Importing into Firestore using the Admin SDK

### Security
- Never commit service account keys to git
- Use environment variables for sensitive configuration
- Implement proper error handling that doesn't leak sensitive information
- Add rate limiting to prevent abuse

### Performance
- Use Firestore queries instead of fetching all documents and filtering in memory
- Implement proper indexing as documented in your DATABASE_SCHEMA.md
- Consider caching frequently accessed data

## Alternative: SQLite Approach

If you prefer not to use Firebase, you could use SQLite instead:

1. Install: `npm install better-sqlite3`
2. Create a SQLite database file
3. Define schema with tables matching your current data structure
4. Rewrite db.ts to use SQL queries
5. Implement simple JWT authentication using the JWT_SECRET in your .env

However, Firebase Firestore is recommended because:
- Your schema is already designed for Firestore
- Built-in authentication integration
- Automatic scaling and backups
- Real-time capabilities if needed later

## Final Notes

Your API routes are already well-structured with proper:
- CRUD operations for all entities
- Role-based access control
- Audit logging
- Error handling

The main work is simply replacing the storage layer. Once you've done that, your backend will be fully functional!

Good luck! You've got this! 🚀