# App Specification: [Your App Name]

## Overview
A brief description of what the application does and who it's for.

## Tech Stack
- **Frontend**: React + TypeScript + Tailwind CSS
- **Backend**: Node.js + Express
- **Database**: SQLite (or PostgreSQL)
- **Testing**: Playwright for E2E tests

## Core Features

### 1. User Authentication
- Users can sign up with email/password
- Users can log in and log out
- Session persistence across page refreshes
- Password reset flow

### 2. Main Dashboard
- Displays summary of user's data
- Responsive layout (mobile, tablet, desktop)
- Loading states and error handling

### 3. [Feature Area 3]
- [Feature detail]
- [Feature detail]

## UI/UX Requirements
- Modern, clean design
- Dark mode support
- Accessible (WCAG 2.1 AA)
- Responsive across all screen sizes
- Smooth transitions and loading states

## API Endpoints
- `POST /api/auth/signup` — Create account
- `POST /api/auth/login` — Login
- `GET /api/dashboard` — Get dashboard data
- [... more endpoints ...]

## Data Model
- **User**: id, email, password_hash, created_at
- **[Entity]**: id, user_id, [fields...], created_at, updated_at

## Non-Functional Requirements
- Page load time < 2 seconds
- All forms have validation with clear error messages
- Graceful handling of network errors
- Data persists across server restarts
