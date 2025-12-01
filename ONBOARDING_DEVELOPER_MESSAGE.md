# Developer Onboarding - Research Requirements

If you are up to it, I can push to secure the gig for you, but first research about **React Native App calling Next.js pages via WebView**, and understand the following project goals and technical requirements:

## 🎯 Project Goals

1. **Loading Speed** - Optimize initial load times and navigation performance
2. **Scalability** - Multi-tenant SaaS architecture supporting thousands of schools/entities
3. **Security** - JWT authentication, role-based access control, encrypted database connections
4. **Navigation Back and Forth** - Lightning-fast navigation between modules and roles
5. **WebSockets for Instant Server Alerts** - Real-time bidirectional communication
6. **Push Notifications (Firebase FCM)** - Background and foreground notifications
7. **Local DB (IndexedDB or SQLite)** - Offline-first approach with local caching
8. **API Calls Speed and Proper Consuming of APIs** - Optimized API consumption with queuing and retry logic

## 🏗️ Architecture Overview

### Hybrid Mobile Architecture
- **React Native (Expo)** - Native shell for device APIs (NFC, GPS, notifications, secure storage)
- **Next.js WebView** - All UI and business logic loaded in WebView for rapid development and updates
- **Native Bridge** - Communication layer between React Native and WebView via `postMessage`

### Multi-Repository Structure
1. **leet-api** - SaaS authentication API (PostgreSQL, JWT, multi-tenant)
2. **mobile** - React Native + Expo app (native authentication, WebView loader)
3. **webview** (roles-modules) - Next.js application (all role dashboards and modules)
4. **dashboard** - Admin web dashboard

## 🛠️ Tech Stack Deep Dive

### Frontend (Mobile)
- **React Native** with **Expo** framework
- **Expo Router** for navigation
- **Zustand** for state management with persistence
- **SecureStore** for token storage and sensitive data
- **AsyncStorage** for local settings and caching
- **expo-local-authentication** for biometric (fingerprint/Touch ID/Face ID) login
- **react-native-nfc-manager** for NFC scanning
- **expo-location** for GPS tracking
- **expo-notifications** + **Firebase Cloud Messaging (FCM)** for push notifications

### Frontend (WebView)
- **Next.js 14+** (App Router)
- **TypeScript** for type safety
- **React** with hooks and context
- **Tailwind CSS** for styling with dynamic theming
- **Radix UI** for component library
- **Zustand** for state management with localStorage persistence
- **IndexedDB** for local data caching
- **localStorage** for user settings, theme, and branding

### Backend (Full-Stack)
- **Next.js API Routes** (serverless functions) - Full-stack framework
- **PostgreSQL** - Primary database (multi-tenant SaaS + entity-specific databases)
- **PostGIS** - Spatial queries for location tracking
- **Prisma ORM** - Database access and migrations
- **Redis** (Upstash) - Real-time data caching (bus locations, ETAs, active trips)
- **BullMQ** - Background job queues for async processing
- **WebSockets** (Socket.io) - Real-time bidirectional communication
- **RESTful API Design** - Clean API architecture with proper error handling
- **Middleware** - Authentication, authorization, rate limiting, CORS

### Authentication & Security
- **JWT** tokens (15min access, 7day refresh)
- **bcrypt** password hashing (12 rounds)
- **Biometric Authentication** - Fingerprint/Touch ID/Face ID login (expo-local-authentication)
- **SecureStore** - Encrypted storage for sensitive credentials
- **Role-Based Access Control (RBAC)** - Multi-role per user per entity
- **Multi-tenant architecture** - Separate databases per entity
- **Encrypted connection strings** for entity databases

### Real-Time Features
- **WebSocket Server** - Broadcast notifications and location updates
- **Firebase Cloud Messaging (FCM)** - Push notifications
- **Redis Pub/Sub** - Real-time event broadcasting
- **Location Tracking** - GPS updates every 5 seconds

### Data Management & Local Storage

**Important Note**: localStorage, IndexedDB, and SQLite are **different storage mechanisms** with different capabilities:

#### Storage Mechanisms Used:

1. **localStorage** (WebView/Browser)
   - **Type**: Simple key-value storage
   - **Capacity**: ~5-10MB
   - **Use Cases**: 
     - User settings (theme preferences, simple configs)
     - Authentication state (tokens, user data)
     - Small key-value pairs
   - **Limitations**: String-only, synchronous, limited size

2. **IndexedDB** (WebView/Browser)
   - **Type**: NoSQL database-like storage
   - **Capacity**: Large (hundreds of MBs)
   - **Use Cases**:
     - **Student data caching** for lightning-fast NFC scanning
     - Complex structured data
     - Large datasets (route students, trip data)
     - File/blob storage
   - **Advantages**: Asynchronous, supports transactions, structured queries

3. **AsyncStorage** (React Native)
   - **Type**: Simple key-value storage (React Native equivalent of localStorage)
   - **Capacity**: Unlimited (device storage dependent)
   - **Use Cases**:
     - User settings and preferences
     - Authentication state
     - Simple key-value pairs
   - **Platform**: React Native only

4. **SQLite** (React Native - via expo-sqlite)
   - **Type**: Full SQL database
   - **Capacity**: Large (device storage dependent)
   - **Use Cases**: 
     - Complex relational data (if needed)
     - Advanced querying requirements
   - **Note**: Currently using IndexedDB/AsyncStorage instead, but SQLite is available as an option

### Local Storage & Caching Strategy

- **User Settings** - Stored in **localStorage** (WebView) or **AsyncStorage** (React Native)
  - Profile pictures (cached locally to avoid repeated server fetches)
  - Theme preferences (light/dark/system)
  - Entity-specific branding (logos, colors) cached locally for instant theming
  - User preferences and configurations

- **Complex Data Caching** - Stored in **IndexedDB** (WebView)
  - Student data for NFC scanning (lightning-fast lookups)
  - Route information
  - Trip data
  - Large structured datasets

- **Authentication State** - Cached in **localStorage** (WebView) or **AsyncStorage** (React Native) for fast app startup

- **Offline-First Approach** - All critical UI data cached locally to minimize server dependencies

## 🔑 Key Technical Concepts to Research

### 1. WebView Communication Pattern
- How React Native communicates with Next.js WebView
- `postMessage` API for bidirectional communication
- Native bridge implementation
- Event handling and data serialization

### 2. Multi-Tenant Database Architecture
- SaaS database (central) vs Entity-specific databases
- Dynamic database connection management
- Encrypted connection string storage
- Tenant isolation strategies

### 3. Real-Time Communication
- WebSocket implementation in Next.js
- Redis Pub/Sub for broadcasting
- Socket.io server setup
- Client-side WebSocket connection management

### 4. Performance Optimization
- IndexedDB for local caching
- API request queuing and batching
- Background job processing with BullMQ
- Code splitting and lazy loading in Next.js

### 5. Offline-First Architecture
- **Storage Strategy**: Understanding when to use localStorage vs IndexedDB vs SQLite
  - **localStorage**: Simple settings, small key-value pairs
  - **IndexedDB**: Complex structured data, large datasets, student caching
  - **SQLite**: Full SQL database (React Native option, not currently used)
- Request queuing for offline scenarios
- Data synchronization patterns
- Conflict resolution

### 6. NFC Integration
- React Native NFC scanning
- WebView bridge for NFC events
- Continuous scanning optimization
- Tag data processing

### 7. Location Tracking
- Background location updates
- Battery optimization strategies
- Location accuracy vs battery trade-offs
- PostGIS for spatial queries

### 8. Push Notifications
- Firebase Cloud Messaging setup
- Background vs foreground notifications
- Notification payload handling
- Deep linking from notifications

### 9. Biometric Authentication
- expo-local-authentication implementation
- Fingerprint/Touch ID/Face ID login flow
- Secure credential storage with SecureStore
- Biometric fallback to password authentication
- User preference management for biometric settings

### 10. Local Storage & Caching
- User settings persistence (AsyncStorage/localStorage)
- Profile picture local caching
- Entity branding (logos, colors) local storage
- Theme preferences (light/dark/system) persistence
- Instant theming without server calls
- Cache invalidation and sync strategies

## 📚 Specific Areas to Research

### React Native + WebView
- Expo WebView component (`react-native-webview`)
- Native module communication patterns
- Performance optimization for WebView
- Memory management in WebView

### Next.js App Router
- Server Components vs Client Components
- API Routes (serverless functions)
- Middleware for authentication
- Route handlers and edge functions

### Database Patterns
- Prisma ORM for PostgreSQL
- Dynamic database connections
- Connection pooling strategies
- Query optimization

### Caching Strategies
- Redis caching patterns
- IndexedDB for client-side caching
- Cache invalidation strategies
- Cache warming techniques

### Background Processing
- BullMQ job queues
- Worker processes
- Job retry logic
- Priority queues

### Security Best Practices
- JWT token management
- Secure storage in React Native (SecureStore)
- Biometric authentication security
- API rate limiting
- CORS configuration
- SQL injection prevention
- Encrypted local storage for sensitive data

### Local Storage & Caching Patterns
- **Storage Selection**: Choosing the right storage mechanism
  - **localStorage/AsyncStorage**: Simple settings, theme, branding
  - **IndexedDB**: Complex data, student caching, large datasets
  - **SQLite**: Advanced SQL queries (React Native option)
- Zustand persistence (AsyncStorage for React Native, localStorage for WebView)
- Profile picture caching strategy (localStorage/AsyncStorage)
- Entity branding local storage (localStorage/AsyncStorage)
- Theme and color scheme persistence (localStorage/AsyncStorage)
- IndexedDB for student data caching (WebView)
- Settings synchronization patterns
- Cache invalidation strategies

## 🎯 Project-Specific Features

### School Management System
- Multi-role dashboards (Parent, Teacher, Admin, Driver, Bus)
- School Safe module (bus tracking, NFC scanning, real-time alerts)
- Attendance tracking
- School fees management
- News and announcements
- Homework assignments

### Critical Performance Requirements
- **NFC Scanning**: Handle 10+ scans per second with instant local lookup
- **Location Updates**: Every 5 seconds with minimal battery drain
- **Real-Time Alerts**: Sub-second notification delivery
- **Navigation**: Instant page transitions (<100ms)
- **API Response**: <200ms for critical endpoints

## 📖 Recommended Research Resources

1. **Expo Documentation** - WebView, Location, Notifications, NFC
2. **Next.js Documentation** - App Router, API Routes, Server Components
3. **React Native WebView** - Communication patterns, performance
4. **IndexedDB API** - Local database operations
5. **WebSocket Protocol** - Real-time communication
6. **BullMQ Documentation** - Job queue management
7. **PostGIS Documentation** - Spatial queries
8. **Firebase Cloud Messaging** - Push notification setup

## ✅ What We Expect

After your research, you should be able to:
- Explain the WebView communication pattern
- Understand multi-tenant database architecture
- Design efficient caching strategies (IndexedDB, AsyncStorage, localStorage)
- Implement real-time features with WebSockets
- Optimize for performance and scalability
- Handle offline scenarios gracefully
- Implement secure authentication flows (JWT + Biometric)
- Design local storage strategies for user settings, profile pictures, and branding
- Implement instant theming with locally cached colors and logos
- Build full-stack features (frontend + backend API routes)

## 🚀 Next Steps

Once you've completed your research and feel confident about the architecture, we'll:
1. Review your understanding of the tech stack
2. Discuss specific implementation challenges
3. Assign initial tasks to get you hands-on
4. Provide access to codebase and documentation

Looking forward to working with you!
