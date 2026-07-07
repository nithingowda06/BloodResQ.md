# 🩸 BloodResQ - Complete Tech Stack

A scalable, production-ready technology stack for the **BloodResQ** emergency blood donation platform.

---

# 📱 Frontend

## Platform
- Android

## Language
- Kotlin

## Architecture
- MVVM (Model-View-ViewModel)
- Clean Architecture

## UI Framework
- Jetpack Compose
- Material Design 3

## Libraries

### Networking
- Retrofit
- OkHttp

### Dependency Injection
- Hilt (Dagger Hilt)

### Asynchronous Programming
- Kotlin Coroutines
- Kotlin Flow

### Navigation
- Navigation Compose

### Image Loading
- Coil

### Maps & Location
- Google Maps SDK
- Google Play Services Location API

### Local Storage
- DataStore Preferences

### Notifications
- Firebase Cloud Messaging (FCM)

### Camera & File Upload
- CameraX

---

# ☕ Backend

## Language
- Java 21 (LTS)

## Framework
- Spring Boot 3.x

## Architecture

```
Controller
    ↓
Service
    ↓
Repository
    ↓
MongoDB
```

## Spring Boot Modules

- Spring Web
- Spring Security
- Spring Data MongoDB
- Spring Validation
- Spring Boot Actuator
- Spring Mail
- Spring Scheduler
- Lombok
- MapStruct
- OpenAPI (Swagger)

---

# 🗄 Database

## Database
- MongoDB

## Collections

```
users

blood_requests

hospitals

hospital_staff

notifications

donation_history

reports

otp

admins
```

---

# 🔐 Authentication

## Login Method

- Mobile Number
- OTP Verification

## Token

- JWT Access Token
- Refresh Token

## Future Enhancements

- Aadhaar Verification
- DigiLocker Verification

---

# 📍 Maps & Location

## Google Maps Platform

Features

- Live Location
- Nearby Donor Search
- Distance Calculation
- Route Navigation
- Reverse Geocoding

---

# 🔔 Notifications

## Firebase Cloud Messaging (FCM)

Notifications

- Blood Request Alert
- Emergency Alert
- Request Accepted
- Hospital Verification
- Donation Reminder

---

# ☁ File Storage

Choose one

- AWS S3
- Cloudinary

Store

- Hospital Request Letter
- User Profile Image
- Verification Documents

Database stores only file URLs.

---

# 🌐 REST API

## Authentication

```
POST /auth/login

POST /auth/verify-otp

POST /auth/refresh-token
```

## User

```
GET /users/profile

PUT /users/profile

PUT /users/location

PUT /users/availability
```

## Donor

```
GET /donors/search

GET /donors/{id}

POST /donors/register
```

## Blood Request

```
POST /blood-request

GET /blood-request/{id}

GET /blood-request/history

POST /blood-request/{id}/accept

POST /blood-request/{id}/reject
```

## Hospital

```
GET /hospital/list

POST /hospital/verify

GET /hospital/requests
```

## Notifications

```
GET /notifications

PUT /notifications/read
```

## Reports

```
POST /report

GET /report/history
```

---

# 🔒 Security

- JWT Authentication
- Spring Security
- BCrypt Password Encoder
- HTTPS
- Input Validation
- Rate Limiting
- CORS Configuration
- Role-Based Access Control (RBAC)

---

# 👤 User Roles

```
USER

DONOR

HOSPITAL

ADMIN
```

---

# 📂 Backend Folder Structure

```
src/
└── main/
    ├── java/
    │   └── com/
    │       └── bloodresq/
    │           ├── config/
    │           ├── controller/
    │           ├── service/
    │           ├── repository/
    │           ├── model/
    │           ├── dto/
    │           ├── security/
    │           ├── notification/
    │           ├── hospital/
    │           ├── admin/
    │           ├── exception/
    │           └── util/
    │
    └── resources/
        ├── application.yml
        └── static/
```

---

# 🗂 Frontend Folder Structure

```
app/
├── ui/
│   ├── screens/
│   ├── components/
│   ├── theme/
│
├── navigation/
│
├── data/
│   ├── api/
│   ├── repository/
│
├── domain/
│   ├── model/
│   ├── usecase/
│
├── di/
│
├── utils/
│
├── services/
│
└── MainActivity.kt
```

---

# 🚀 DevOps

## Version Control

- Git
- GitHub

## CI/CD

- GitHub Actions

## Containerization

- Docker

## Reverse Proxy

- Nginx

## Deployment

- AWS EC2
- DigitalOcean
- Azure VM

---

# 📊 Monitoring & Logging

## Monitoring

- Spring Boot Actuator
- Prometheus
- Grafana

## Logging

- Logback

Future

- ELK Stack

---

# 📱 MVP Features (Phase 1)

- OTP Login
- User Registration
- Donor Registration
- Location Detection
- Blood Group Search
- Nearby Donor Search
- Emergency Blood Request
- Push Notifications
- Hospital Request Upload
- User Profile

---

# 🚀 Phase 2

- Hospital Dashboard
- Hospital Verification
- Donation History
- Report & Block Users
- Admin Dashboard
- Analytics Dashboard

---

# 🌍 Phase 3

- AI-Based Donor Ranking
- Blood Demand Prediction
- Blood Bank Integration
- Government Health Portal Integration
- Web Dashboard
- Multi-language Support

---

# 🏗 High-Level Architecture

```
                    +----------------------+
                    |   Android App        |
                    | Kotlin + Compose     |
                    +----------+-----------+
                               |
                         HTTPS + JWT
                               |
                               ▼
                  +-------------------------+
                  | Spring Boot REST API    |
                  | Java 21                 |
                  +-----------+-------------+
                              |
      +-----------+-----------+-----------+-----------+
      |           |                       |           |
      ▼           ▼                       ▼           ▼
+-----------+ +-----------+        +-------------+ +-------------+
| MongoDB   | | Firebase  |        | Google Maps | | Cloudinary  |
| Database  | | FCM        |        | Platform    | | / AWS S3    |
+-----------+ +-----------+        +-------------+ +-------------+

```

---

# 🛠 Development Tools

## Backend

- IntelliJ IDEA
- Maven
- Postman
- MongoDB Compass
- Swagger UI

## Frontend

- Android Studio
- Jetpack Compose Preview
- Firebase Console

## Collaboration

- GitHub
- GitHub Projects
- Figma
- Notion

---

# 🎯 Recommended Deployment

| Component | Technology |
|-----------|------------|
| Frontend | Kotlin + Jetpack Compose |
| Backend | Spring Boot (Java 21) |
| Database | MongoDB |
| Authentication | OTP + JWT |
| Notifications | Firebase Cloud Messaging |
| Maps | Google Maps API |
| Storage | Cloudinary / AWS S3 |
| Hosting | AWS EC2 |
| Reverse Proxy | Nginx |
| CI/CD | GitHub Actions |
| Monitoring | Grafana + Prometheus |

---

# 🎯 Final Tech Stack

| Layer | Technology |
|--------|------------|
| Mobile App | Kotlin + Jetpack Compose |
| Backend | Java 21 + Spring Boot |
| Database | MongoDB |
| Authentication | JWT + OTP |
| Notifications | Firebase FCM |
| Maps | Google Maps Platform |
| File Storage | AWS S3 / Cloudinary |
| API | REST API |
| Version Control | Git + GitHub |
| Deployment | Docker + AWS |
| Monitoring | Grafana + Prometheus |
