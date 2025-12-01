# Full-Stack Developer Job Description

## Position: Full-Stack Developer (React Native + Next.js)

**Location:** Remote / Hybrid  
**Type:** Full-Time / Contract  
**Experience Level:** Mid to Senior Level

---

## 🎯 About the Role

We are seeking a talented **Full-Stack Developer** to join our team building a world-class school management system. You will work on a cutting-edge hybrid mobile application that combines React Native (Expo) with Next.js WebView architecture, delivering exceptional performance, scalability, and user experience.

This is a **full-stack position** requiring expertise in both frontend (React Native, Next.js, TypeScript) and backend (Next.js API Routes, PostgreSQL, Redis, WebSockets) development. You'll be responsible for building features end-to-end, from mobile UI to database design and API implementation.

---

## 🏗️ Tech Stack

### Frontend (Mobile)
- **React Native** with **Expo** framework
- **Expo Router** for navigation
- **TypeScript** for type safety
- **Zustand** for state management
- **Expo Local Authentication** for biometric (fingerprint) login
- **react-native-nfc-manager** for NFC scanning
- **expo-location** for GPS tracking
- **Firebase Cloud Messaging (FCM)** for push notifications

### Frontend (WebView)
- **Next.js 14+** (App Router)
- **React** with hooks and context
- **Tailwind CSS** with dynamic theming
- **Radix UI** component library
- **IndexedDB** for complex data caching (student data, large datasets)
- **localStorage** for simple key-value storage (settings, theme, branding)

### Backend (Full-Stack)
- **Next.js API Routes** (serverless functions)
- **PostgreSQL** with **PostGIS** for spatial queries
- **Prisma ORM** for database access
- **Redis** (Upstash) for real-time caching
- **BullMQ** for background job processing
- **WebSockets** (Socket.io) for real-time communication
- **JWT** authentication with role-based access control

### Infrastructure & Tools
- **Vercel** for deployment
- **Git** for version control
- **TypeScript** throughout
- **Multi-tenant SaaS architecture**

---

## 📋 Key Responsibilities

### Full-Stack Development
1. **End-to-End Feature Development**
   - Design and implement features from mobile UI to backend API
   - Create database schemas and migrations using Prisma
   - Build RESTful API endpoints with proper error handling
   - Implement authentication and authorization middleware
   - Write efficient database queries and optimize performance

2. **Frontend Development (Mobile)**
   - Build React Native components with Expo
   - Implement biometric authentication (fingerprint/Touch ID/Face ID)
   - Develop NFC scanning functionality with continuous scanning optimization
   - Create location tracking features with battery optimization
   - Implement push notification handling
   - Build offline-first features with local storage

3. **Frontend Development (WebView)**
   - Develop Next.js pages and components
   - Implement WebView communication patterns
   - Build responsive, performant UIs with Tailwind CSS
   - Create dynamic theming with locally cached branding
   - Optimize for lightning-fast navigation (<100ms)

4. **Backend Development**
   - Design and implement Next.js API routes
   - Create database schemas and write efficient queries
   - Implement WebSocket servers for real-time features
   - Build background job processors with BullMQ
   - Design caching strategies with Redis
   - Implement multi-tenant database architecture

5. **Local Storage & Caching**
   - **Understand storage mechanisms**: localStorage vs IndexedDB vs SQLite
   - **IndexedDB**: Implement for complex data caching (student data, large datasets)
   - **localStorage/AsyncStorage**: Design user settings storage (simple key-value pairs)
   - Cache profile pictures locally (localStorage/AsyncStorage) to avoid server fetches
   - Store entity branding (logos, colors) locally (localStorage/AsyncStorage) for instant theming
   - Choose appropriate storage mechanism based on data complexity and size
   - Implement cache invalidation and sync strategies

6. **Performance Optimization**
   - Optimize API response times (<200ms for critical endpoints)
   - Implement request queuing and batching
   - Optimize NFC scanning (10+ scans/second)
   - Reduce battery consumption for location tracking
   - Implement code splitting and lazy loading

7. **Real-Time Features**
   - Implement WebSocket connections
   - Build real-time notification systems
   - Create location broadcasting features
   - Design event-driven architectures

---

## 🎯 Required Skills & Experience

### Must-Have
- **3+ years** of full-stack development experience
- **Strong proficiency** in **TypeScript** and **JavaScript**
- **Expert-level** knowledge of **React** and **React Native** (Expo)
- **Strong experience** with **Next.js** (App Router, API Routes)
- **Database expertise**: PostgreSQL, Prisma ORM, query optimization
- **State management**: Zustand, Redux, or similar
- **RESTful API design** and implementation
- **Authentication**: JWT, OAuth, biometric authentication
- **Local storage**: Understanding when to use IndexedDB vs localStorage vs SQLite
  - **IndexedDB**: Complex structured data, large datasets
  - **localStorage/AsyncStorage**: Simple key-value storage, settings
  - **SQLite**: Full SQL database (React Native option)
- **Version control**: Git, GitHub/GitLab workflows
- **Problem-solving** and debugging skills

### Nice-to-Have
- **WebSocket** implementation experience (Socket.io)
- **Redis** caching strategies
- **Background job processing** (BullMQ, Celery, etc.)
- **NFC** integration experience
- **Location tracking** and GPS optimization
- **Push notifications** (Firebase FCM)
- **Multi-tenant architecture** experience
- **PostGIS** for spatial queries
- **Performance optimization** techniques
- **Offline-first** architecture patterns

---

## 🚀 Key Features You'll Build

### Authentication & Security
- Biometric authentication (fingerprint/Touch ID/Face ID)
- JWT token management with refresh tokens
- Role-based access control (RBAC)
- Secure local storage for credentials

### Real-Time Features
- WebSocket-based real-time notifications
- Live location tracking and broadcasting
- Instant server alerts and updates
- Push notifications (Firebase FCM)

### Performance-Critical Features
- NFC scanning (10+ scans/second with local caching)
- Lightning-fast navigation (<100ms page transitions)
- Optimized API consumption with queuing
- Background job processing

### Local Storage & Caching
- User settings persistence (profile, preferences)
- Profile picture local caching
- Entity branding storage (logos, colors) for instant theming
- Theme preferences (light/dark/system)
- Offline-first data synchronization

### Full-Stack Features
- Multi-tenant database architecture
- Dynamic database connections
- RESTful API endpoints
- Background job queues
- Real-time event broadcasting

---

## 📊 Performance Requirements

You'll be expected to optimize for:
- **NFC Scanning**: 10+ scans per second with instant local lookup
- **Location Updates**: Every 5 seconds with minimal battery drain
- **Real-Time Alerts**: Sub-second notification delivery
- **Navigation**: Instant page transitions (<100ms)
- **API Response**: <200ms for critical endpoints
- **Loading Speed**: Optimized initial load times
- **Scalability**: Support thousands of concurrent users

---

## 🎓 What We're Looking For

### Technical Excellence
- Strong problem-solving abilities
- Attention to performance and optimization
- Clean, maintainable code practices
- Understanding of security best practices
- Experience with complex state management

### Communication
- Clear technical communication
- Ability to explain complex concepts
- Collaborative team player
- Proactive in identifying and solving issues

### Growth Mindset
- Eager to learn new technologies
- Adaptable to changing requirements
- Continuous improvement mindset
- Willingness to research and experiment

---

## 💼 What You'll Work On

### Immediate Projects
1. **Biometric Authentication Enhancement**
   - Improve fingerprint login flow
   - Add Face ID support
   - Optimize credential storage

2. **Local Storage Optimization**
   - Implement profile picture caching
   - Enhance entity branding local storage
   - Optimize theme switching performance

3. **NFC Scanning Performance**
   - Optimize continuous scanning
   - Improve local database lookup speed
   - Enhance queue processing

4. **Real-Time Features**
   - WebSocket connection optimization
   - Notification delivery improvements
   - Location broadcasting enhancements

5. **Full-Stack API Development**
   - New feature endpoints
   - Database query optimization
   - Background job implementation

---

## 🏆 Success Metrics

- **Code Quality**: Clean, maintainable, well-documented code
- **Performance**: Meets all performance requirements
- **Reliability**: Features work consistently across devices
- **Security**: No security vulnerabilities
- **User Experience**: Fast, responsive, intuitive interfaces

---

## 📝 Application Process

1. **Research Phase**: Review the onboarding document and research the tech stack
2. **Technical Discussion**: Discuss your understanding of the architecture
3. **Code Review**: Review sample code from the codebase
4. **Technical Challenge**: Small coding challenge (optional)
5. **Team Interview**: Meet the team and discuss fit
6. **Offer**: Join the team!

---

## 🌟 Why Join Us

- **Cutting-Edge Technology**: Work with the latest React Native, Next.js, and modern web technologies
- **Full-Stack Impact**: Build features end-to-end from mobile to database
- **Performance-Focused**: Optimize for real-world performance requirements
- **Real-World Problems**: Solve complex challenges in education technology
- **Growth Opportunity**: Learn and implement advanced patterns and architectures
- **Remote-Friendly**: Flexible work arrangements

---

## 📧 How to Apply

Please send your application including:
1. **Resume/CV** highlighting relevant experience
2. **Portfolio/GitHub** showcasing your work
3. **Cover Letter** explaining your interest and relevant experience
4. **Research Summary** (after reviewing onboarding document) showing your understanding of the architecture

**Note**: We strongly encourage you to review the `ONBOARDING_DEVELOPER_MESSAGE.md` document first to understand the project architecture and prepare for discussions.

---

## 🎯 Equal Opportunity

We are an equal opportunity employer and value diversity. We welcome applications from all qualified candidates regardless of background.

---

**Ready to build something amazing? We'd love to hear from you!**
