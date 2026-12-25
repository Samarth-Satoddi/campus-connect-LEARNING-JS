# Campus Connect

A full-stack **MERN** (MongoDB, Express, React, Node.js) web application for discovering, creating, updating, and managing college campus events—including workshops, clubs, sports, and cultural activities.

---

## Features

- **View Campus Events** — Browse all upcoming campus events with category, date, time, location, and description.
- **Create Events** — Add new events through a validated form (title, category, date, time, location, description).
- **Edit Events** — Select an existing event to load it into the form and update its details.
- **Delete Events** — Remove events directly from the event list.
- **Event Details Page** — Dedicated route for viewing full information about an individual event.
- **Multi-Page Navigation** — Client-side routing across Home, Events, Event Details, and About pages.
- **REST API & Database** — Express 5 backend connected to MongoDB via Mongoose.

---

## Tech Stack

### Frontend
- **React 19**
- **Vite 8**
- **React Router 8**
- **ESLint** for linting

### Backend
- **Node.js** (CommonJS)
- **Express 5**
- **MongoDB** & **Mongoose 9**
- **CORS**
- **dotenv**

---

## Project Structure

```text
JAVASCRIPT-LEARNING-WITH-CAMPUS-CONNECT/
├── backend/
│   ├── models/
│   │   └── Events.js          # Mongoose Event schema & model
│   ├── package.json           # Backend dependencies
│   ├── server.js              # Express API server & MongoDB connection
│   └── .env                   # Environment variables (ignored by Git)
├── public/
│   ├── favicon.svg
│   └── icons.svg
├── src/
│   ├── components/
│   │   ├── EventCard.jsx      # Individual event card with Edit/Delete actions
│   │   ├── EventForm.jsx      # Form for creating and updating events
│   │   ├── EventSection.jsx   # Grid/list section of events
│   │   ├── Footer.jsx         # Site footer
│   │   ├── Hero.jsx           # Homepage hero banner
│   │   └── Navbar.jsx         # Navigation bar
│   ├── data/
│   │   └── events.js          # Sample event data
│   ├── pages/
│   │   ├── AboutPage.jsx      # About Campus Connect
│   │   ├── EventDetailsPage.jsx # Single event detail view
│   │   ├── EventsPage.jsx     # All events listing page
│   │   └── HomePage.jsx       # Landing page with form and event list
│   ├── App.css
│   ├── App.jsx                # Root component, routes & API handlers
│   ├── index.css
│   └── main.jsx               # Entry point with BrowserRouter
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json               # Frontend dependencies & scripts
└── vite.config.js
```

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended)
- **npm**
- A **MongoDB** database (local instance or MongoDB Atlas connection string)

### 1. Clone the Repository

```bash
git clone https://github.com/Samarth-Satoddi/campus-connect-LEARNING-JS.git
cd campus-connect-LEARNING-JS
```

### 2. Setup the Backend

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/` with your MongoDB connection string:

```env
MONGODB_URI=your_mongodb_connection_string
```

Start the backend server:

```bash
node server.js
```

The API server runs on **`http://localhost:5000`**.

> **Note:** `dotenv` is listed in the root `package.json`. If you run `node server.js` from `backend/` without root `node_modules` installed, install root dependencies first (`npm install` in the project root) or add `dotenv` inside `backend/`.

### 3. Setup the Frontend

Open a new terminal in the project root directory:

```bash
npm install
npm run dev
```

Vite will start the development server (typically at **`http://localhost:5173`**).

---

## Available Scripts (Frontend)

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the app for production into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across the project |

---

## API Endpoints

Base URL: `http://localhost:5000`

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Health check (`Backend is working`) |
| `GET` | `/api/events` | Fetch all events from MongoDB |
| `POST` | `/api/events` | Create a new event |
| `PUT` | `/api/events/:id` | Update an existing event by MongoDB `_id` |
| `DELETE` | `/api/events/:id` | Delete an event by MongoDB `_id` |

### Event Schema

```json
{
  "title": "MERN Stack Workshop",
  "category": "Technology",
  "date": "2026-09-25",
  "time": "10:00",
  "location": "Computer Lab 1",
  "description": "Learn the basics of MongoDB, Express, React, and Node.js through a practical workshop."
}
```

Supported form categories: `Technology`, `Sports`, `Cultural`, `Club`, `Workshop`.

---

## License

This project is open source and available for learning and educational purposes.
