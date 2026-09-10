# Collaborative Whiteboard

A full-stack, real-time collaborative digital whiteboard application built using React, Node.js, Express, Socket.IO, and MongoDB. The platform allows users to sketch, diagram, write notes, and collaborate with peers in real time with low-latency synchronization and access control.

---

## Key Features

- **Real-Time Collaboration**: Instant synchronization of drawings, sketches, shapes, and annotations across multiple active sessions using WebSockets (`Socket.IO`).
- **Comprehensive Drawing Toolkit**:
  - Freehand drawing with smooth stroke smoothing via `perfect-freehand`
  - Shape rendering (Rectangles, Circles, Straight Lines, Directional Arrows) powered by `Rough.js`
  - Text insertion and editable text elements
  - Element-specific Eraser tool
  - Color palette selection (Stroke & Fill colors)
  - Stroke thickness and size adjustments
- **History & State Management**:
  - Undo and Redo capabilities for canvas elements
  - Dynamic element persistence across sessions
- **User Authentication & Security**:
  - Secure user signup and signin using `bcrypt` password hashing and JSON Web Tokens (`JWT`)
  - Route and socket handshake authorization ensuring only canvas owners and invited collaborators can view or edit
- **Canvas Management & Sharing**:
  - Create, switch, and delete multiple boards
  - Share boards with collaborators via email invitation
  - Dynamic board routing (`/:id`)

---

## Tech Stack

### Frontend
- **Framework**: React 18
- **Routing**: React Router v7
- **Graphics & Rendering**: HTML5 Canvas, Rough.js, Perfect-Freehand
- **Real-time Client**: Socket.IO Client
- **HTTP Client**: Axios
- **Icons & Styling**: React Icons, Modular CSS, Tailwind CSS

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **WebSockets**: Socket.IO
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JSON Web Tokens (JWT), Bcrypt

---

## Project Structure

```
Whiteboard Project/
├── backend/
│   ├── config/
│   │   └── db.js                 # Database connection setup
│   ├── controllers/
│   │   ├── canvasController.js   # Canvas CRUD and sharing logic
│   │   └── userController.js     # User registration and authentication
│   ├── middlewares/
│   │   └── authMiddleware.js     # JWT token verification middleware
│   ├── models/
│   │   ├── canvasModel.js        # Mongoose canvas schema
│   │   └── userModel.js          # Mongoose user schema
│   ├── routes/
│   │   ├── canvasRoutes.js       # Canvas API endpoints
│   │   └── userRoutes.js         # Auth API endpoints
│   ├── server.js                 # Server entry point & Socket.IO handlers
│   ├── package.json
│   ├── .env.example
│   └── vercel.json
│
└── frontend/
    ├── public/
    │   ├── index.html
    │   └── manifest.json
    ├── src/
    │   ├── components/
    │   │   ├── Board/            # Main drawing canvas & event handlers
    │   │   ├── Toolbar/          # Drawing tools selector
    │   │   ├── Toolbox/          # Stroke, color, and fill configuration
    │   │   ├── Sidebar/          # Canvas list, sharing, and profile controls
    │   │   ├── Login/            # Authentication login view
    │   │   └── Register/         # Account registration view
    │   ├── store/                # Context providers (Board & Toolbox contexts)
    │   ├── utils/                # Geometry, element math, API & socket client
    │   ├── config.js             # Centralized environment configuration
    │   ├── constants.js          # Tools, actions, and palette definitions
    │   ├── App.js                # Main router and application layout
    │   └── index.js
    ├── package.json
    ├── .env.example
    └── README.md
```

---

## Getting Started

### Prerequisites
- Node.js (v16+ recommended)
- MongoDB instance running locally or via MongoDB Atlas

### 1. Backend Setup

```bash
cd backend
npm install
```

Configure your environment variables:
Create a `.env` file in the `backend` directory (refer to `.env.example`):
```env
PORT=5000
MONGO_URL=mongodb://127.0.0.1:27017/whiteboard
JWT_SECRET=your_super_secret_jwt_key
CLIENT_URL=http://localhost:3000
```

Start the backend server:
```bash
npm start
```
The server will start on `http://localhost:5000`.

---

### 2. Frontend Setup

```bash
cd frontend
npm install
```

Configure your environment variables:
Create a `.env` file in the `frontend` directory (refer to `.env.example`):
```env
REACT_APP_API_URL=http://localhost:5000
```

Start the React development server:
```bash
npm start
```
The client app will open automatically at `http://localhost:3000`.

---

## API Endpoints

### Authentication (`/api/users`)
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/users/register` | Register a new user |
| `POST` | `/api/users/login` | Authenticate and obtain JWT token |
| `GET` | `/api/users/me` | Fetch authenticated user profile |

### Canvas Management (`/api/canvas`)
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/canvas/list` | Get all canvases owned by or shared with user |
| `POST` | `/api/canvas/create` | Create a new canvas |
| `GET` | `/api/canvas/load/:id` | Load elements for a specific canvas |
| `PUT` | `/api/canvas/update` | Save updated canvas elements |
| `PUT` | `/api/canvas/share/:id` | Share canvas with user by email |
| `PUT` | `/api/canvas/unshare/:id` | Revoke user access from canvas |
| `DELETE` | `/api/canvas/delete/:id` | Delete canvas (Owner only) |

---

## License

MIT License
