# Jobly — Career & Mentorship Platform

Jobly is a career platform project intended to connect job seekers, companies, and mentors through job discovery, application management, and real-time communication.

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=spring&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?logo=apachekafka&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?logo=webrtc&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?logo=keycloak&logoColor=white)

## Project Overview

The repository is organized into a React frontend and a backend composed of separately organized Spring services.

### Product capabilities described in the project

**For job seekers**
- Search jobs and internships by skills and interests.
- Maintain a professional profile and submit applications.
- Connect with mentors through chat and video-call features.
- Manage documents with Google Drive integration.

**For companies**
- Maintain company profiles and job postings.
- Review candidate profiles and applications.
- Manage application statuses and notifications.

## Backend Service Layout

The `Backend/` directory currently contains these service modules:

- `AuthService` — authentication-related functionality.
- `ChatService` — chat functionality.
- `CompanyService` — company profiles and job postings.
- `DiscoveryService` — service discovery.
- `EmailService` — email notifications.
- `JobApplicationService` — application processing.
- `JobProfileService` — job-seeker profiles.
- `JobService` — job listings and search.
- `MentorService` — mentorship functionality.
- `NotificationService` — notifications.
- `PaymentService` — payment integration.
- `SkillService` — skills management.
- `UserService` — user accounts.

## Backend API and event integrations

The following entry points are declared in the Spring controllers; paths are service-local, not gateway routes.

| Service | Example controller endpoints |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /auth/validate` |
| Job | `GET /jobs/search`, `GET /jobs/skills/{skill}`, `POST /jobs` |
| Job application | `POST /job-application/submit` (multipart), `GET /job-application/is-applied/{jobId}/{userId}` |
| Company | `POST /companies/add`, `GET /companies/all` |
| Mentor | `POST /mentor/register`, `POST /mentor/session/login`, `GET /mentor/all-bookings/{userId}/{mentorId}` |
| Chat | `GET /chats/all/{senderId}/{receiverId}`; WebSocket message mapping `/chat/private` |
| Notification | `GET /sse/notifications/{topic}` (server-sent events) |
| Payment | `POST /payment/create-order`, `POST /payment/validate` |

Source-level integrations include Kafka publishing from chat and mentorship services, reactive Kafka notification processing, Google Drive support in user and job-application services, and Razorpay order creation/validation. The discovery module provides a service registration component. A standalone gateway module is not present in this repository, so gateway routing is not represented as an implemented deployment.

## Technology Stack

| Area | Technologies documented in this project |
|---|---|
| Frontend | React 18, Vite 5, GSAP |
| Backend | Spring Boot, Spring WebFlux, OpenFeign |
| Security | Spring Security, Keycloak, OAuth 2.0 |
| Messaging | Apache Kafka |
| Real-time | WebSocket, Server-Sent Events, WebRTC |
| Data | MySQL, Spring Data, R2DBC |
| Integrations | Google Drive API, Razorpay |
| Infrastructure concepts | Service discovery; gateway and container deployment are not provided as standalone modules here |

## Repository Structure

```text
Jobly/
├── Backend/
│   ├── AuthService/
│   ├── ChatService/
│   ├── CompanyService/
│   ├── DiscoveryService/
│   ├── EmailService/
│   ├── JobApplicationService/
│   ├── JobProfileService/
│   ├── JobService/
│   ├── MentorService/
│   ├── NotificationService/
│   ├── PaymentService/
│   ├── SkillService/
│   └── UserService/
└── Frontend/
    └── sih_frontend/
```

## Getting Started

### Prerequisites

The original project setup notes list:
- Java 17+
- Node.js 18+ (Vite 5 development tooling)
- MySQL 8+
- Apache Kafka
- Keycloak
- Google Cloud credentials for Drive integration, if using that feature
- Razorpay credentials for payment integration, if using that feature

### Start backend services

1. Start and configure the required infrastructure (database, Kafka, and Keycloak).
2. Start the discovery service first:

```bash
cd Backend/DiscoveryService
./mvnw spring-boot:run
```

3. Start an individual backend service from its module directory:

```bash
cd Backend/<ServiceName>
./mvnw spring-boot:run
```

On Windows, use the Maven wrapper script `mvnw.cmd` where available.

### Start the frontend

```bash
cd Frontend/sih_frontend
npm install
npm run dev
```

The frontend also provides `npm run build` and `npm run lint` scripts. Use the development URL printed by Vite.

### Configuration and security

Configure service URLs, database settings, Keycloak, Kafka, and third-party integrations using local environment/configuration files. Never commit API keys, passwords, client secrets, or production credentials. Exact environment-variable names and ports should be taken from each service's configuration.

## Notes

This README describes the repository's documented design and setup. The services and integrations may have different levels of implementation or may require configuration before the full platform runs end-to-end. Check each module's source and tests for its current status.

## Contributing

1. Create a focused branch for your change.
2. Make the change in the relevant service or frontend module.
3. Add or update tests.
4. Run the checks for the affected module.
5. Open a pull request with a concise summary and verification notes.

---

Built by Ankit Chauhan.
