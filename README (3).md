# PeerConnect 💬

**Real-time messaging and presence tracking, powered by the MERN stack and Socket.IO.**

PeerConnect is a full-stack chat application that enables users to communicate instantly, view online/offline status, and access persistent conversation history. It combines a REST API with event-driven socket communication to deliver an interactive messaging experience.

[Live Demo](https://frontend-five-pied-10.vercel.app) · [GitHub Repository](https://github.com/Anmoljaiswalcer22/PeerConnect)

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?logo=socketdotio)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

## Features

- **Real-time messaging:** Instant message updates through Socket.IO.
- **User presence:** Online/offline status, last-seen timestamps, and support for multiple connections per user.
- **Typing indicators and delivery receipts:** Event-driven conversation updates.
- **Authentication:** JWT-based authentication and authenticated socket connections.
- **Persistent storage:** MongoDB stores user and message data.
- **Media uploads:** Optional Cloudinary integration for profile pictures and attachments.
- **API documentation:** Interactive Swagger UI for exploring the REST API.
- **Backend safeguards:** Request validation, rate limiting, security headers, and configurable CORS.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, daisyUI |
| State management | Zustand |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas, Mongoose |
| Real-time communication | Socket.IO, Socket.IO Client |
| Authentication | JWT, bcryptjs |
| API communication | REST, Axios |
| Media storage | Cloudinary |
| Validation and security | Zod, Helmet, express-rate-limit |
| Testing and documentation | Vitest, Supertest, Swagger UI |
| Deployment | Vercel (frontend), Render (backend configuration) |

## System Architecture

```mermaid
flowchart LR
    A[React Client A] <-->|REST API| B[Express API]
    C[React Client B] <-->|REST API| B
    A <-->|Socket.IO| D[Real-time Server]
    C <-->|Socket.IO| D
    B <-->|Mongoose| E[(MongoDB)]
    D <-->|Presence and receipts| E
    B <-->|Optional uploads| F[Cloudinary]
    B --- D
```

The REST API handles application requests and persistent data operations, while Socket.IO delivers live updates to connected clients. Socket authentication associates each connection with a verified user. The presence store tracks active connections and broadcasts changes when users come online or go offline.

## Project Structure

```text
PeerConnect/
├── backend/           # Express API and Socket.IO server
│   ├── src/
│   │   ├── config/    # Environment and database configuration
│   │   ├── docs/      # OpenAPI documentation
│   │   ├── middleware/ # Request middleware
│   │   ├── models/    # Database models
│   │   ├── routes/    # REST API routes
│   │   ├── services/  # Application logic
│   │   ├── socket/    # Socket events and presence management
│   │   ├── utils/     # Shared utilities
│   │   ├── app.js
│   │   └── server.js
│   ├── .env.example
│   └── package.json
├── frontend/          # React client
│   ├── .env.example
│   └── package.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js 22.x and npm
- MongoDB Atlas connection string
- Cloudinary account (optional, for media uploads)

### 1. Clone the repository

```bash
git clone https://github.com/Anmoljaiswalcer22/PeerConnect.git
cd PeerConnect
```

### 2. Configure and start the backend

```bash
cd backend
npm install
cp .env.example .env
```

Update the values in `backend/.env`:

```dotenv
NODE_ENV=development
PORT=5001
MONGODB_URI=your_mongodb_connection_string
MONGODB_DB_NAME=peerconnect
JWT_SECRET=your_long_random_secret_at_least_32_characters
CLIENT_URLS=http://localhost:5173
TRUST_PROXY=1
LOG_LEVEL=info
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

Generate a strong JWT secret, for example:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Start the development server:

```bash
npm run dev
```

Backend: `http://localhost:5001`

### 3. Configure and start the frontend

Open a separate terminal from the repository root:

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

The default local frontend environment is:

```dotenv
VITE_DEV_API_TARGET=http://localhost:5001
VITE_SOCKET_URL=
```

Visit **http://localhost:5173** to open the application. Never commit `.env` files or place credentials in public `VITE_` variables.

## API Documentation

| Endpoint | Purpose |
| --- | --- |
| `/api/docs` | Interactive Swagger API documentation |
| `/api/health` | Backend health check |
| `/api/auth/socket-token` | Retrieve an authenticated socket token |

For the complete API reference, open [Swagger UI](http://localhost:5001/api/docs) after starting the backend.

## Testing and Build

Run backend tests from the `backend` directory:

```bash
npm test
```

Build the production frontend from the `frontend` directory:

```bash
npm run build
```

## Key Engineering Concepts

- Full-stack MERN architecture and RESTful API design
- Event-driven client-server communication
- Authenticated, bidirectional socket connections
- Real-time state synchronization and multi-connection presence management
- Persistent data modeling and message storage
- Modular backend design and centralized client state management

## Future Enhancements

- Redis-backed presence and Socket.IO scaling across multiple server instances
- Voice and video calling
- Push notifications and advanced message search

## Author

**Anmol Jaiswal**

[GitHub](https://github.com/Anmoljaiswalcer22)

---

If you find this project useful, consider giving it a ⭐ on GitHub.
