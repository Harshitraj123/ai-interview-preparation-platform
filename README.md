<div align="center">

# PrepPilot

**AI-powered interview preparation for a specific resume and target role**

Transform candidate information and a job description into a structured preparation report, practice questions, skill-gap insights and a study roadmap.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-GenAI-4285F4?logo=google&logoColor=white)

[Architecture](#architecture) · [Quick start](#quick-start) · [API](#api-reference) · [Integration status](#integration-status)

</div>

---

## Overview

PrepPilot is a full-stack application designed to help candidates prepare for interviews more systematically. Its backend extracts resume text, combines it with candidate context and a target job description, and requests a structured response from Google GenAI. Reports can be stored and revisited rather than generated as one-off chat messages.

The repository contains the frontend and backend implementation. End-to-end browser integration requires additional validation and route alignment.

## Features

| Feature | Purpose |
| --- | --- |
| Account management | Registration, login, logout and authenticated profile |
| PDF resume ingestion | Extract text from a resume upload up to 5 MB |
| Personalized questions | Technical and behavioral questions with answer guidance and intent |
| Role-match estimate | Indicative alignment between candidate profile and job requirements |
| Skill-gap analysis | Identify areas to prioritize during preparation |
| Study roadmap | Organize preparation into actionable tasks |
| Saved reports | MongoDB-backed interview history and report retrieval |
| Resume PDF export | Generate a tailored resume from a saved report |

AI-generated assessments are preparation aids, not validated hiring predictions. Review generated resume content for accuracy before using it.

## Architecture

```mermaid
flowchart LR
    C[Candidate] --> F[React and Vite UI]
    F <-->|HTTP and session cookie| A[Express API]
    A --> P[PDF text extraction]
    P --> G[Google GenAI]
    A <--> G
    A <--> D[(MongoDB)]
    A --> E[Puppeteer PDF export]
    A --> R[Structured interview report]
    R --> F
    E --> F
```

The API uses controllers, route handlers, middleware, models and an AI service. The diagram represents the intended interaction between the components.

## Technology stack

| Layer | Tools |
| --- | --- |
| Frontend | React 19, Vite 7, React Router, Sass, Axios |
| API | Node.js, Express 5 |
| Persistence | MongoDB, Mongoose |
| AI | Google GenAI SDK, structured JSON output |
| Documents | pdf-parse, Puppeteer |
| Authentication | JWT, HTTP-only cookies, bcryptjs |
| Security middleware | Helmet, CORS, rate limiting, Multer |

## Repository structure

```text
.
├── Backend/
│   ├── server.js
│   ├── package.json
│   └── src/
│       ├── app.js
│       ├── config/
│       ├── controllers/
│       ├── middlewares/
│       ├── models/
│       ├── routes/
│       └── services/ai.service.js
├── Frontend/
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── app.routes.jsx
│       ├── features/auth/
│       ├── features/interview/
│       └── style/
└── README.md
```

## Quick start

**Requirements:** Node.js and npm compatible with Vite 7 and the backend dependencies, MongoDB, and a Google GenAI API key.

```bash
git clone https://github.com/Harshitraj123/ai-interview-preparation-platform.git
cd ai-interview-preparation-platform
```

### 1. Backend

```bash
cd Backend
npm install
```

Create a private `Backend/.env` file:

```dotenv
PORT=3000
FRONTEND_ORIGIN=http://localhost:5173
MONGO_URI=mongodb://127.0.0.1:27017/preppilot
JWT_SECRET=replace_with_a_long_random_secret
GOOGLE_GENAI_API_KEY=your_api_key
GEMINI_MODEL=your_supported_model_name
```

Choose a model that your API key can actually access; the repository's fallback model name may not be available. Start MongoDB and run:

```bash
npm run dev
```

Verify the API at http://localhost:3000/api/health.

### 2. Frontend

In a second terminal, from the repository root:

```bash
cd Frontend
npm install
npm run dev
```

Open the URL reported by Vite (usually http://localhost:5173). The current client uses a local API base URL of http://localhost:3000.

## API reference

The following routes are defined by the backend. Protected interview routes require the authentication cookie.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Service health |
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Establish session |
| POST | `/api/auth/logout` | Invalidate session |
| GET | `/api/auth/me` | Current authenticated user |
| POST | `/api/interviews` | Generate and save report |
| GET | `/api/interviews` | List user's reports |
| GET | `/api/interviews/:reportId` | Retrieve report |
| GET | `/api/interviews/:reportId/pdf` | Generate tailored resume PDF |

Report generation accepts multipart fields `resume` (PDF), `selfDescription` and `jobDescription`. Preserve cookies when testing protected endpoints.

## Integration status

The backend and frontend currently use different interview endpoint conventions. In particular, the frontend service uses singular `/api/interview/` routes while the backend exposes plural `/api/interviews` routes. The report and PDF paths and PDF HTTP method also differ.

Before demonstrating the full application, align [interview.api.js](Frontend/src/features/interview/services/interview.api.js) with [interview.routes.js](Backend/src/routes/interview.routes.js), then check response shapes and authentication behavior. This README documents the existing backend contract; it does not imply these code issues have been fixed.

### Development checks

```bash
# From Frontend/
npm run lint
npm run build
```

```bash
# From Backend/
npm test
```

The backend test script is present; meaningful automated coverage and successful end-to-end runs still need to be established.

## Security and privacy

Keep secrets in environment variables, use strong JWT secrets, restrict allowed origins and enable secure cookie settings when deploying. The backend includes password hashing, request limiting, security headers and upload checks. These controls are not a substitute for security testing. Resumes may contain personal information; use synthetic examples for public demonstrations and review the AI provider's data-handling terms.

## Roadmap

- [ ] Align client routes and API response contracts
- [ ] Validate registration, login, report generation and PDF export end to end
- [ ] Add automated integration tests and error-state coverage
- [ ] Externalize client API configuration
- [ ] Document a verified deployment and demo

## Author

**Harshit Raj** — Full-Stack Development · Generative AI · AI Engineering

[GitHub](https://github.com/Harshitraj123) · [LinkedIn](https://www.linkedin.com/in/harshitraj010204)

Built as a portfolio and learning project. No formal open-source license is currently included.
