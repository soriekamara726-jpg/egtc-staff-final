# Firebase Firestore Database Schema

This document outlines the complete database schema for the EGTC Staff Final application.

## Collections Overview

### 1. `users` Collection
Stores user account information and profiles.

**Document Structure:**
```typescript
{
  id: string;                    // Unique user ID (same as Firebase Auth UID)
  name: string;                  // Full name
  email: string;                 // Email address (unique)
  role: "admin" | "staff" | "supervisor" | "medical_officer";
  departmentId?: string;         // Reference to departments collection
  designation?: string;          // Job title/position
  staffId?: string;              // Employee ID
  phone?: string;                // Contact number
  photoUrl?: string;             // Profile photo URL
  supervisorId?: string;         // Reference to supervisor's user ID
  location?: string;             // Work location
  pin?: string;                  // PIN for quick access
  dependents?: FamilyDependent[]; // Pre-registered family members
  createdAt: timestamp;          // Account creation timestamp
  updatedAt: timestamp;          // Last update timestamp
}
```

**FamilyDependent Sub-object:**
```typescript
{
  id: string;                    // Unique dependent ID
  name: string;                  // Dependent's name
  type: "self" | "child" | "spouse";
  dateOfBirth?: string;          // YYYY-MM-DD format
  relationship?: string;         // e.g., "Spouse", "Son", "Daughter"
  photoUrl?: string;             // Photo of dependent
  registeredAt: number;          // Timestamp
}
```

**Indexes:**
- `email` (Ascending) - For login lookups
- `role` (Ascending) - For role-based queries
- `departmentId` (Ascending) - For department-based queries

---

### 2. `departments` Collection
Stores department information.

**Document Structure:**
```typescript
{
  id: string;                    // Unique department ID
  name: string;                  // Department name
  supervisorId: string;          // Reference to users collection (supervisor)
  createdAt: timestamp;
  updatedAt: timestamp;
}
```

**Indexes:**
- `supervisorId` (Ascending) - For finding departments by supervisor

---

### 3. `forms` Collection
Stores treatment/medical forms submitted by staff.

**Document Structure:**
```typescript
{
  id: string;                    // Unique form ID
  staffId: string;               // Reference to users collection (staff member)
  staffName?: string;            // Cached staff name for list views
  departmentId?: string;         // Reference to departments collection
  priority?: "low" | "medium" | "high" | "urgent";
  dependentType: "self" | "child" | "spouse";
  dependentName?: string;        // Name of dependent if not self
  dependentPhotoUrl?: string;    // Photo of dependent
  supervisorId?: string;         // Reference to supervisor's user ID
  medicalOfficerId?: string;     // Reference to medical officer's user ID

  // Treatment details
  location: string;              // Treatment location name
  clinicId?: string;             // Reference to clinics collection
  clinicName?: string;           // Cached clinic name
  name: string;                  // Form/treatment name
  department: string;            // Department name (cached)
  designation: string;           // Staff designation (cached)

  // Status workflow
  status: "requested" | "admin_approval_requested" | "admin_approved" | 
          "approved_to_fill" | "submitted" | "supervisor_approved" | 
          "supervisor_rejected" | "medical_approved" | "completed" | "rejected";

  // Remarks from different roles
  supervisorRemarks?: string;
  medicalOfficerRemarks?: string;
  adminRemarks?: string;

  // Timestamps
  createdAt: timestamp;
  updatedAt: timestamp;
}
```

**Existing Indexes:**
- `staffId` (Asc) + `createdAt` (Desc) - For staff's form history
- `status` (Asc) + `createdAt` (Desc) - For status-based filtering
- `departmentId` (Asc) + `createdAt` (Desc) - For department form tracking

---

### 4. `locations` Collection
Stores treatment locations where staff can seek medical care.

**Document Structure:**
```typescript
{
  id: string;                    // Unique location ID
  name: string;                  // Location name
  code?: string;                 // Short code/abbreviation
  address?: string;              // Full address
  createdAt: timestamp;
  createdBy: string;             // Reference to users collection
  updatedAt: timestamp;
}
```

**Indexes:**
- `code` (Ascending) - For quick lookups by code

---

### 5. `clinics` Collection
Stores clinic/hospital information with detailed services.

**Document Structure:**
```typescript
{
  id: string;                    // Unique clinic ID
  name: string;                  // Clinic/hospital name
  type: string;                  // e.g., "Hospital", "Clinic", "Diagnostic Center"
  address: string;               // Full address
  phone?: string;                // Contact phone
  email?: string;                // Contact email
  contactPerson?: string;        // Primary contact name
  services?: string[];           // Array of services offered
  createdAt: timestamp;
  createdBy: string;             // Reference to users collection
  updatedAt: timestamp;
}
```

**Indexes:**
- `type` (Ascending) - For filtering by facility type
- `services` (Array) - For finding clinics with specific services

---

### 6. `audit_logs` Collection
Stores audit trail of important actions in the system.

**Document Structure:**
```typescript
{
  id: string;                    // Unique log ID
  userId: string;                // Reference to users collection
  userName: string;              // Cached user name
  action: string;                // Action performed (e.g., "FORM_SUBMITTED", "USER_CREATED")
  details?: string;              // Additional details in JSON string format
  timestamp: timestamp;
}
```

**Existing Indexes:**
- `action` (Asc) + `timestamp` (Desc) - For action-based history
- `userId` (Asc) + `timestamp` (Desc) - For user activity history

---

## Firestore Security Rules

The security rules are defined in `firestore.rules` and provide:

1. **Users Collection:**
   - Users can read their own profile
   - Admins can read/write/delete all users
   - Only admins can create users

2. **Departments Collection:**
   - Supervisors can read their own department
   - Admins have full access
   - Only admins can create/update/delete

3. **Forms Collection:**
   - Staff can create forms and read their own
   - Supervisors can read forms from their department
   - Medical officers can read/write all forms
   - Admins have full access

4. **Locations & Clinics Collections:**
   - All signed-in users can read
   - Only admins can write

5. **Audit Logs Collection:**
   - Any signed-in user can create (for logging)
   - Admins and supervisors can read
   - Only admins can update/delete

---

## Setup Instructions

### Step 1: Connect to Firebase Console

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project: **egtc-medic**
3. Navigate to **Build > Firestore Database**
4. Click **Create database** (if not already created)
5. Choose **Start in production mode** or **Start in test mode** (production recommended)
6. Select your preferred location (e.g., us-central)

### Step 2: Deploy Security Rules

1. In Firebase Console, go to **Build > Firestore Database > Rules**
2. Copy the contents of `firestore.rules` from this project
3. Paste into the rules editor
4. Click **Publish**

### Step 3: Deploy Indexes

The indexes are automatically deployed when you run:

```bash
firebase deploy --only firestore:indexes
```

Or manually create them in Firebase Console under **Build > Firestore Database > Indexes**

### Step 4: Initialize Collections

Collections are created automatically when you add the first document. Use the application or the Firestore console to add initial data.

### Step 5: Verify Firebase Configuration

Ensure your `src/services/firebase.ts` file contains the correct configuration:

```typescript
const firebaseConfig = {
  apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
  authDomain: import.meta.env.VITE_FIREBASE_AUTH_DOMAIN,
  projectId: import.meta.env.VITE_FIREBASE_PROJECT_ID,
  storageBucket: import.meta.env.VITE_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: import.meta.env.VITE_FIREBASE_MESSAGING_SENDER_ID,
  appId: import.meta.env.VITE_FIREBASE_APP_ID,
  measurementId: import.meta.env.VITE_FIREBASE_MEASUREMENT_ID,
};
```

---

## Sample Data Structure

### Sample User Document
```json
{
  "id": "user123",
  "name": "John Doe",
  "email": "john.doe@egtc.com",
  "role": "staff",
  "departmentId": "dept001",
  "designation": "Software Engineer",
  "staffId": "EMP-001",
  "phone": "+1234567890",
  "supervisorId": "user456",
  "location": "Building A",
  "dependents": [
    {
      "id": "dep001",
      "name": "Jane Doe",
      "type": "spouse",
      "dateOfBirth": "1990-05-15",
      "relationship": "Spouse"
    }
  ],
  "createdAt": "2024-01-15T10:30:00Z",
  "updatedAt": "2024-01-15T10:30:00Z"
}
```

### Sample Form Document
```json
{
  "id": "form001",
  "staffId": "user123",
  "staffName": "John Doe",
  "departmentId": "dept001",
  "priority": "medium",
  "dependentType": "self",
  "location": "City Hospital",
  "clinicId": "clinic001",
  "clinicName": "City Hospital",
  "name": "Medical Checkup",
  "department": "Engineering",
  "designation": "Software Engineer",
  "status": "submitted",
  "createdAt": "2024-01-20T14:30:00Z",
  "updatedAt": "2024-01-20T14:30:00Z"
}
```

---

## Database Connection Verification

After setup, verify the connection by:

1. **Check Firebase Console**: Go to Firestore Database and verify collections appear
2. **Test in Application**: Try logging in and creating a form
3. **Check Rules**: Use the Firestore Rules Playground in Firebase Console to test permissions

---

## Maintenance Notes

- **Backups**: Set up automated backups in Firebase Console
- **Monitoring**: Use Firebase Performance Monitoring to track database performance
- **Indexes**: Monitor index usage in Firebase Console and add indexes as needed for new queries
- **Security**: Regularly review and update security rules as the application evolves