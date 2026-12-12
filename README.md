
# FieldSync

### Bridging Local Talent with Real-World Opportunities

![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)
![Java](https://img.shields.io/badge/Java-Backend-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-Backend-6DB33F?logo=springboot)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)
![Vercel](https://img.shields.io/badge/Vercel-Deployment-black?logo=vercel)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens)
![OAuth2](https://img.shields.io/badge/Google-OAuth2-4285F4?logo=google)
![Swagger](https://img.shields.io/badge/API-Swagger-85EA2D?logo=swagger)
![Leaflet](https://img.shields.io/badge/Maps-Leaflet-199900?logo=leaflet)

**Live Application:** [Explore FieldSync](https://field-sync-web-application.vercel.app)
## Application Preview

![FieldSync Homepage](images/homepage.png)

**Source Code:** **Source Code:** [GitHub Repository](https://github.com/tejaswinachiyar/FieldSync-WebApplication)

---

## Project Overview

FieldSync is a full-stack, location-based service marketplace designed to bridge the gap between customers and skilled daily-wage professionals.

The platform enables users to discover nearby workers, compare wages, evaluate ratings and reviews, verify worker credibility, and book services through a unified digital ecosystem.

## Problem Statement

Skilled local workers often rely on informal networks and word-of-mouth referrals to find employment. Customers face challenges in identifying reliable professionals, comparing service costs, and verifying worker credibility.

FieldSync addresses these challenges through a centralized, transparent, and accessible digital marketplace that connects local talent with real-world opportunities.

## Project Objectives

- Improve digital visibility for skilled local workers.
- Enable location-based service discovery.
- Promote transparent wage comparison.
- Establish trust through verification and reviews.
- Streamline service booking and management.
- Support an inclusive digital employment ecosystem.

---


## ✨ Features

| Feature | Description |
|---|---|
| 🔐 **Google OAuth2 Login** | Sign in with Gmail — no passwords needed |
| 🔍 **Skill + Location Search** | Find nearby helpers filtered by trade and radius |
| 📊 **Comparison View** | See wage, distance, rating, and verified badge side by side |
| 📅 **Booking Flow** | Request a helper; helper accepts or rejects; status tracking |
| ⭐ **Ratings & Reviews** | Leave a 1–5 star rating + comment after a completed booking |
| 🛡️ **Admin Panel** | Verify helpers, moderate reviews, view platform stats |
| 🗺️ **Map View** | Browse nearby helpers on an interactive Leaflet map |
| 🔒 **Role-Based Access** | Separate flows for Users, Helpers, and Admins |

### Supported Skill Categories
`Painter` · `Carpenter` · `Plumber` · `Electrician` · `Mason` · `Welder` · `AC/Appliance Repair` · `Pest Control` · `Gardener` · `House Cleaner` · `Movers/Loaders` · `Tile/Flooring Worker` · `Roofer` · `Glass/Window Fitter` · `CCTV Installer` · `Driver` · `Cook/Catering` · `Security Guard`

---

## 🏗️ Tech Stack

### Backend (`fieldsync-backend/`)
| Technology | Version | Purpose |
|---|---|---|
| Java | 17 | Language |
| Spring Boot | 3.3.4 | Application framework |
| Spring Security | — | Auth & role guards |
| Spring OAuth2 Client | — | Google login |
| JJWT | 0.12.6 | JWT session after OAuth |
| Spring Data JPA / Hibernate | — | ORM |
| PostgreSQL | — | Primary database |
| Flyway | — | Database migrations |
| Lombok | 1.18.38 | Boilerplate reduction |
| springdoc-openapi | 2.6.0 | Swagger API docs |
| H2 | — | In-memory DB for tests |

### Frontend (`fieldsync-frontend/`)
| Technology | Version | Purpose |
|---|---|---|
| React | 19 | UI framework |
| Vite | 8 | Build tool & dev server |
| Tailwind CSS | 4 | Utility-first styling |
| React Leaflet | 5 | Interactive maps |
| Lucide React | — | Icon library |
| canvas-confetti | — | Celebration animations |

---

## System Architecture

```mermaid
flowchart TD
    A[Customers] --> D[React Frontend]
    B[Service Professionals] --> D
    C[Administrator] --> D
    D <-->|REST API| E[Spring Boot Backend]
    E <--> F[(PostgreSQL Database)]
    E <--> G[Google OAuth2]
    E --> H[JWT Authentication]
    E --> I[Swagger API Documentation]
```

The application follows a client-server architecture, separating the presentation layer, business logic, authentication, and data persistence to support maintainability and future scalability.

---

## 🚀 Getting Started

### Prerequisites

- **Java 17+** — [Download](https://adoptium.net/)
- **Maven** (or use the included `mvnw` wrapper)
- **Node.js 18+** — [Download](https://nodejs.org/)
- **PostgreSQL** running locally on port `5432`
- A **Google Cloud** project with OAuth2 credentials

---

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/FieldSync-WebApplication.git
cd FieldSync-WebApplication
```

---

### 2. Backend Setup

#### Create the PostgreSQL database

```sql
CREATE DATABASE fieldsync;
```

#### Configure environment variables

Create `fieldsync-backend/src/main/resources/application-local.yml`:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/fieldsync
    username: postgres
    password: your_password
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: YOUR_GOOGLE_CLIENT_ID
            client-secret: YOUR_GOOGLE_CLIENT_SECRET

app:
  jwt:
    secret: your-very-long-secret-key-at-least-256-bits
```

#### Run the backend

```bash
cd fieldsync-backend
./mvnw spring-boot:run
```

The backend starts at **http://localhost:8080**  
Swagger UI available at **http://localhost:8080/swagger-ui.html**

---

### 3. Frontend Setup

```bash
cd fieldsync-frontend
npm install
npm run dev
```

The frontend starts at **http://localhost:5173**

---

## 🌍 Deployment

| Component | Platform | Notes |
|---|---|---|
| Frontend (React/Vite) | **Vercel** | Auto-deploys on push; set `VITE_API_BASE_URL` env var |
| Backend (Spring Boot) | **Render / Railway / Fly.io** | Set env vars for DB, JWT, Google OAuth |
| Database | **Supabase / Neon** | Managed PostgreSQL with connection pooling |

### Environment Variables (Production)

#### Backend
```
DATABASE_URL=jdbc:postgresql://...
DATABASE_USERNAME=...
DATABASE_PASSWORD=...
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
JWT_SECRET=...
```

#### Frontend (Vercel)
```
VITE_API_BASE_URL=https://your-backend.onrender.com
```

---

## 📁 Project Structure

```
FieldSync-WebApplication/
├── fieldsync-backend/               # Spring Boot REST API
│   └── src/main/java/com/fieldsync/
│       ├── config/                  # Security, CORS, data seeding
│       ├── controller/              # REST controllers
│       ├── dto/                     # Request/Response DTOs
│       ├── entity/                  # JPA entities
│       ├── exception/               # Global exception handling
│       ├── repository/              # Spring Data repositories
│       ├── security/                # JWT filter, OAuth2 handler
│       └── service/                 # Business logic
│
└── fieldsync-frontend/              # React + Vite frontend
    └── src/
        ├── components/              # Reusable UI components
        ├── pages/                   # Route-level pages
        ├── hooks/                   # Custom React hooks
        └── utils/                   # Helper utilities
```

---

## 🗄️ Database Schema

```
AppUser         — id, fullName, email, phone, role, googleId, verified
HelperProfile   — user, skillCategory, dailyWage, latitude, longitude,
                  experienceYears, available, verified, avgRating
SkillCategory   — id, name, description
Booking         — customer, helperProfile, requestedDate, status, notes
Review          — booking, rating (1-5), comment
```

---

## 📜 API Docs

Once the backend is running, visit:

> **http://localhost:8080/swagger-ui.html**

---

## Future Enhancements

- AI-powered worker recommendation and intelligent service matching.
- Multilingual accessibility for regional users.
- Real-time communication between customers and service professionals.
- Integrated digital payment system.
- Intelligent fraud detection and trust scoring.
- Demand forecasting and workforce analytics.
- Mobile application for improved accessibility.

---

## Social Impact

FieldSync aims to reduce the digital divide in the informal workforce by improving employment accessibility, service transparency, and trust between customers and skilled professionals.

---

## Developer

**Tejaswi S**

B.E. Computer Science and Engineering  
Sathyabama Institute of Science and Technology

- [GitHub Profile](https://github.com/tejaswinachiyar)
- [Live Project](https://field-sync-web-application.vercel.app)
