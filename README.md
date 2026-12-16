# STUDEO

<p align="center">
  <img src="docs/screenshots/studeo_logo_v4.png" width="220" alt="STUDEO logo">
</p>

<p align="center">
  A collaborative learning app with real-time chat, video calls, schedules, and AI-generated meeting minutes.
</p>

## About

STUDEO is a web application that helps people learn and collaborate in study rooms. Users can discuss topics in chat, create todos and schedules, invite members, and make voice or video calls. An AI bot can transcribe conversations and generate structured meeting minutes.

## Features

- **User accounts** — register and log in with JWT authentication.
- **Study rooms** — create public or private rooms, choose a subject, and set a participant limit.
- **Member collaboration** — find users and invite them to rooms.
- **Real-time chat** — exchange messages and view typing indicators.
- **Todos** — create, edit, and delete todos; descriptions support Markdown.
- **Schedules** — create and manage room schedules and receive reminders.
- **Voice and video calls** — communicate in real time using LiveKit.
- **AI meeting minutes** — transcribe audio with Groq and summarize conversations using an OpenAI-compatible AI service.

## Screenshots

Application screenshots are stored in [`docs/screenshots`](docs/screenshots/).

<table>
  <tr>
    <td align="center">
      <strong>Login</strong><br>
      <img src="docs/screenshots/studeo_login.webp" width="480" alt="STUDEO login page">
    </td>
    <td align="center">
      <strong>Room dashboard</strong><br>
      <img src="docs/screenshots/studeo_dashboard.webp" width="480" alt="Dashboard showing study rooms">
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>Create a room</strong><br>
      <img src="docs/screenshots/studeo_create_room.webp" width="480" alt="Form for creating a study room">
    </td>
    <td align="center">
      <strong>Create a subject</strong><br>
      <img src="docs/screenshots/studeo_create_subject.webp" width="480" alt="Form for creating a subject">
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>Room chat and AI meeting minutes</strong><br>
      <img src="docs/screenshots/studeo_roomchat.webp" width="480" alt="Room chat with todos and AI-generated meeting minutes">
    </td>
    <td align="center">
      <strong>Todo</strong><br>
      <img src="docs/screenshots/studeo_todo.webp" width="480" alt="Form for creating a todo">
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>Room schedule</strong><br>
      <img src="docs/screenshots/studeo_skejul.webp" width="480" alt="Page for creating and viewing room schedules">
    </td>
    <td align="center">
      <strong>Video call</strong><br>
      <img src="docs/screenshots/studeo_video.webp" width="480" alt="Video call in a STUDEO room">
    </td>
  </tr>
</table>

## Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React 19 and TypeScript | User interface and frontend logic |
| Vite | Development server and build tooling |
| React Router | Page navigation |
| Tailwind CSS and daisyUI | Styling and UI components |
| Axios | REST API communication |
| Socket.IO Client | Real-time features |
| LiveKit Components | Voice and video call interface |
| React Markdown | Rendering todo descriptions |
| SweetAlert2 | Dialogs and confirmations |

### Backend

| Technology | Purpose |
|---|---|
| Node.js, Express, and TypeScript | Server and REST API |
| MongoDB and Mongoloquent | Data storage and access |
| Socket.IO | Real-time communication |
| JSON Web Token (JWT) | Authentication |
| bcryptjs | Password hashing |
| Zod | Data validation |
| LiveKit Server SDK | Call token generation and connections |
| Groq API | Audio transcription |
| OpenAI-compatible API | AI summaries and meeting minutes |

## Project Structure

```text
STUDEO-APP/
├── client/                 # React application
│   └── src/
│       ├── components/
│       ├── helpers/
│       ├── layouts/
│       ├── lib/
│       └── pages/
├── docs/
│   └── screenshots/        # Logo and application screenshots
└── server/                 # REST API and Socket.IO server
    ├── config/
    ├── controllers/
    ├── helpers/
    ├── middleware/
    ├── models/
    ├── routes/
    └── services/
```

## Requirements

- Node.js LTS and npm
- MongoDB
- A LiveKit account/server
- A Groq API key for audio transcription
- An API key, base URL, and model name for an OpenAI-compatible AI service

## Installation

Clone the repository and install dependencies for both applications:

```bash
git clone https://github.com/Bantas93/studeo-app.git
cd studeo-app/client
npm install

cd ../server
npm install
```

## Environment Configuration

Create `client/.env` based on `client/.env-example`:

```env
VITE_API_URL=http://localhost:3000
VITE_LIVEKIT_URL=wss://your-livekit-server
```

Create `server/.env` based on `server/.env-example`:

```env
PORT=3000

MONGOLOQUENT_DATABASE_URI=mongodb://localhost:27017
MONGOLOQUENT_DATABASE_NAME=studeo
MONGOLOQUENT_TIMEZONE=Asia/Jakarta

LIVEKIT_API_KEY=your_livekit_api_key
LIVEKIT_API_SECRET=your_livekit_api_secret
LIVEKIT_URL=wss://your-livekit-server

GROQ_API_KEY=your_groq_api_key
AI_API_KEY=your_ai_api_key
AI_BASE_URL=https://your-openai-compatible-api-url
AI_MODEL_NAME=your_ai_model_name

CLIENT_URL=http://localhost:5173
SOCKET_SERVER_URL=http://localhost:3000
BOT_NAME=STUDEO-BOT
```

`PORT` is optional; the server defaults to port `3000` when it is not set. Provide values for the services you use. Do not commit `.env` files or share API keys and secrets.

## Run the Application

Start the backend and frontend in separate terminals.

Backend:

```bash
cd server
npm run dev
```

Frontend:

```bash
cd client
npm run dev
```

The frontend is usually available at `http://localhost:5173`, and the backend at `http://localhost:3000`.

## Available Scripts

### Frontend (`client`)

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check and build the application |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

### Backend (`server`)

| Command | Description |
|---|---|
| `npm run dev` | Start the server in watch mode |
| `npm run build` | Compile TypeScript to `dist/` |
| `npm start` | Run the compiled server |

## API Endpoints

The API base URL is the backend URL, for example `http://localhost:3000`.

| Resource | Prefix |
|---|---|
| Users | `/users` |
| Rooms | `/rooms` |
| Members | `/members` |
| Subjects | `/subjects` |
| Messages | `/messages` |
| Todos | `/todos` |
| Schedules | `/schedules` |
| LiveKit token | `/livekit/token` |

Endpoints that require authentication accept a token in the following header:

```http
Authorization: Bearer <access_token>
```

## Socket.IO Events

Main real-time events used by the application:

- Rooms: `join_room`, `leave_room`, `rooms_changed`, `rooms_updated`
- Chat: `send_message`, `receive_message`, `user_typing`, `stop_typing`
- Todos: `todos_changed`, `todos_updated`
- Members: `members_changed`, `members_updated`
- Schedules: `schedule-notification`, `schedule_reminder`

## Production Build

Build the frontend and backend separately:

```bash
cd client
npm run build

cd ../server
npm run build
```

Build output is written to `client/dist/` and `server/dist/`.
