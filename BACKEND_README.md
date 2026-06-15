# EGTC Staff Medical Treatment System - Backend

A Node.js/Express backend server with JWT authentication and file-based JSON database.

## Features

- **Express.js Server** - RESTful API with CORS support
- **JWT Authentication** - Secure token-based authentication with bcrypt password hashing
- **File-Based Database** - JSON file storage (no external database required)
- **Role-Based Access Control** - Admin, Staff, Supervisor, Medical Officer roles
- **Audit Logging** - Track all important actions in the system
- **Email Notifications** - SMTP-based email sending via Nodemailer

## Quick Start

### Prerequisites

- Node.js 18+ installed
- npm or yarn package manager

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

The server will start on `http://localhost:3000`

### Default Users

The system comes with pre-configured users:

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@medstaff.com | admin123 |
| Staff | staff@medstaff.com | staff123 |
| Supervisor | supervisor@medstaff.com | supervisor123 |
| Medical Officer | medical@medstaff.com | medical123 |

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/login` | Login with email and password |
| POST | `/api/auth/verify` | Verify JWT token |
| POST | `/api/auth/logout` | Logout (client removes token) |

### Users

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/users` | Get all users | Admin only |
| GET | `/api/users/:id` | Get user by ID | Yes |
| POST | `/api/users` | Create user | Admin only |
| PUT | `/api/users/:id` | Update user | Admin or own profile |
| DELETE | `/api/users/:id` | Delete user | Admin only |

### Departments

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/departments` | Get all departments | Yes |
| POST | `/api/departments` | Create department | Admin only |
| PUT | `/api/departments/:id` | Update department | Admin only |
| DELETE | `/api/departments/:id` | Delete department | Admin only |

### Forms

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/forms` | Get all forms | Yes |
| POST | `/api/forms` | Create form | Yes |
| PUT | `/api/forms/:id` | Update form | Yes |
| DELETE | `/api/forms/:id` | Delete form | Admin only |

### Locations

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/locations` | Get all locations | Yes |
| POST | `/api/locations` | Create location | Admin only |
| PUT | `/api/locations/:id` | Update location | Admin only |
| DELETE | `/api/locations/:id` | Delete location | Admin only |

### Clinics

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/clinics` | Get all clinics | Yes |
| POST | `/api/clinics` | Create clinic | Admin only |
| PUT | `/api/clinics/:id` | Update clinic | Admin only |
| DELETE | `/api/clinics/:id` | Delete clinic | Admin only |

### Audit

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/audit` | Get audit logs | Admin/Supervisor |

### System

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | Health check endpoint |
| POST | `/api/notify` | Send email notification |

## Authentication

All protected endpoints require a Bearer token in the Authorization header:

```
Authorization: Bearer <your-jwt-token>
```

### Example Login Request

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@medstaff.com", "password": "admin123"}'
```

### Example Authenticated Request

```bash
curl http://localhost:3000/api/users \
  -H "Authorization: Bearer <your-token>"
```

## Configuration

Edit the `.env` file to configure the server:

```env
# Server Configuration
NODE_ENV=development
PORT=3000

# JWT Secret (Change this in production!)
JWT_SECRET=your-secret-key-change-in-production

# Email Configuration (SMTP)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
EMAIL_FROM=EGTC Staff Pro <noreply@example.com>

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:5173
```

## Database

The database is stored as a JSON file at `data/egtc-medstaff.json`. This file is automatically created on first run with default data.

### Backup

To backup your data, simply copy the `data/egtc-medstaff.json` file.

### Reset

To reset the database to default data, delete the `data/egtc-medstaff.json` file and restart the server.

## Production Deployment

### Environment Variables

Make sure to set these in production:

- `NODE_ENV=production`
- `JWT_SECRET` - Use a strong, unique secret
- `PORT` - Set to your desired port
- `SMTP_*` - Configure your email provider

### Build for Production

```bash
npm run build
npm start
```

### Recommended Hosting

- **Render** - Free tier available, easy deployment
- **Railway** - Simple deployment with GitHub integration
- **Heroku** - Popular PaaS option
- **DigitalOcean App Platform** - Scalable hosting

## Technology Stack

- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **JWT** - Token-based authentication
- **bcryptjs** - Password hashing
- **Nodemailer** - Email sending
- **CORS** - Cross-origin resource sharing

## Development

```bash
# Install dependencies
npm install

# Start development server with hot reload
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Type check
npm run lint
```

## License

ISC