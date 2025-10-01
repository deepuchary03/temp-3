# Online Corporate Insurance Application

## Overview

A fully functional web-based corporate insurance management system built with React (frontend) and Spring Boot (backend). The application connects customers with insurance agents through appointment scheduling, agent availability management, and insurance plan browsing. The system supports three user roles with dedicated dashboards:
- **Customers**: Browse agents, book appointments, view insurance plans
- **Agents**: Manage profile, set availability, view appointments
- **Administrators**: Full system management (users, agents, appointments, plans)

**Status**: MVP Complete - Both frontend and backend running successfully

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:** React 19.1.1 with React Router for navigation

**Component Structure:**
- Role-based routing system that redirects users to appropriate dashboards based on their role (CUSTOMER, AGENT, ADMIN)
- Three main dashboard components with distinct functionality:
  - **CustomerDashboard**: Appointment booking, agent browsing, plan viewing
  - **AgentDashboard**: Profile management, availability settings, appointment viewing
  - **AdminDashboard**: Complete system administration including user, agent, plan, and appointment management

**State Management:** Local component state using React hooks (useState, useEffect)

**Authentication Flow:** 
- Centralized user state managed in App.js
- Login/Registration through dedicated Login component
- Protected routes that redirect unauthenticated users to login
- Role-based access control preventing cross-role access

### Backend Architecture

**API Structure:** RESTful API running on port 8080

**Endpoint Organization:**
- `/api/users` - User authentication and management
- `/api/agents` - Agent profile and availability management
- `/api/appointments` - Appointment scheduling and tracking
- `/api/plans` - Insurance plan information management

**Design Pattern:** Service-oriented architecture with dedicated API modules for each resource type

**Data Flow:** Frontend makes HTTP requests via Axios to backend endpoints, responses update local component state

### Authentication & Authorization

**Authentication Mechanism:**
- Username/password based authentication
- Login and registration endpoints
- Role-based user types (CUSTOMER, AGENT, ADMIN)

**Authorization Strategy:**
- Frontend role-based routing prevents unauthorized access to dashboards
- Backend API endpoints assumed to handle role-based permissions (implementation not visible in frontend code)

**Session Management:** User object stored in React component state; no visible token-based authentication or persistent sessions (logout clears user state)

### Key Architectural Decisions

**Simple Database Schema (Beginner-Friendly):**
- **Decision:** Each entity limited to 3-4 attributes
- **Entities**: User (id, username, password, role), Agent (id, name, specialization, availability), Appointment (id, customerId, agentId, appointmentDate, status), Plan (id, planName, description, price)
- **Rationale:** Easy to understand and modify for beginners learning full-stack development

**Beautiful Gradient UI:**
- **Decision:** Modern gradient design with purple/blue color scheme
- **Features**: Responsive cards, smooth animations, clean table layouts
- **Rationale:** Provides professional appearance while maintaining simple, readable CSS

**Role-Based Dashboard Separation:**
- **Decision:** Separate dashboard components with client-side routing guards
- **Roles**: CUSTOMER, AGENT, ADMIN each have dedicated interfaces
- **Rationale:** Clear separation of concerns, easy to maintain and extend

**RESTful API Architecture:**
- **Decision:** Standard REST endpoints for all CRUD operations
- **Structure**: /api/users, /api/agents, /api/appointments, /api/plans
- **Rationale**: Industry-standard approach, easy for beginners to understand

**In-Memory H2 Database:**
- **Decision:** H2 database for development with auto-create schema
- **Access**: H2 console available at /h2-console
- **Rationale**: Zero configuration, perfect for learning and development

## External Dependencies

### Frontend Libraries
- **React** (v19.1.1): UI framework for component-based interface
- **React Router DOM** (v7.9.3): Client-side routing and navigation
- **Axios** (v1.12.2): HTTP client for API communication
- **React Scripts** (v5.0.1): Build tooling and development server

### Backend API
- **Base URL:** `http://localhost:8080/api`
- **Expected Response Format:** JSON
- RESTful endpoints for users, agents, appointments, and plans
- Backend implementation technology not specified in frontend code

### Current Implementation
**Completed Features:**
- User registration and login (all three roles)
- Customer dashboard with agent browsing and appointment booking
- Agent dashboard with profile management and appointment viewing  
- Admin dashboard with full CRUD for users, agents, appointments, and plans
- Beautiful, responsive UI with gradient design
- RESTful API backend with JPA/Hibernate
- Both workflows running successfully

### Future Enhancements
**Planned for Next Phase:**
- Enhanced security (password encryption, JWT authentication)
- Email/SMS notification system for appointment reminders
- Voice Recognition AI for customer query resolution
- Advanced validation and error handling
- Persistent authentication (tokens/sessions)
- Production database configuration (PostgreSQL)

### Development Environment
- **Frontend Port:** 5000 (configured to prevent auto-browser opening)
- **Backend Port:** 8080
- **Browser Support:** Modern browsers (Chrome, Firefox, Safari latest versions for development)