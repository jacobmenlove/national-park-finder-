# National Park Finder

## Disclaimer
This project was completed as part of a coding bootcamp mini-project assignment. The code is for educational purposes and learning only. This is not production code and we do not claim ownership of the starter code provided by the bootcamp.

## About This Project
This is a mini-project from Module 09 (Servers and APIs) of a Full-Stack Web Development Bootcamp. The assignment was to complete fetch requests for an existing application that displays information about U.S. National Parks and events based on state searches.

## Assignment Requirements
The original assignment asked us to:

- Create fetch requests to get national park information and events based on an inputted state
- Implement requests to add and remove search history
- Work with the National Park Service API to retrieve park data
- Build a functional client-server application using Express.js

### User Stories
- As a user, I want to see nearby national parks and events when I search by state
- As a user, I want my previous searches to be displayed
- As a user, when I click on a previously searched state, I want to see national parks and events in that state
- As a user, I want to be able to remove previously searched states from my search history

## What We Built
This application includes:

### Frontend (Client)
- Built with TypeScript and Vite
- Interactive user interface for searching national parks by state
- Display of park information including names, descriptions, and events
- Search history functionality with clickable previous searches
- Ability to delete search history items

### Backend (Server)
- Express.js server built with TypeScript
- RESTful API endpoints for:
  - Fetching national parks and events from the National Park Service API
  - Managing search history (GET, POST, DELETE)
- Environment variable configuration for API keys
- JSON file-based data persistence for search history

### Technologies Used
- TypeScript
- Node.js & Express.js
- Vite (frontend build tool)
- National Park Service API
- Day.js (date handling)
- UUID (unique identifier generation)

## How to Run the Code

### Prerequisites
- Node.js installed on your machine
- NPM (comes with Node.js)
- A National Park Service API key

### Setup Instructions

1. **Get an API Key**
   - Visit the [National Park Service API](https://www.nps.gov/subjects/developer/get-started.htm)
   - Sign up and obtain your API key

2. **Environment Configuration**
   - Navigate to the `Develop/server` directory
   - Create a `.env` file (or rename `.env.example` to `.env` if it exists)
   - Add your API key to the `.env` file:
     ```
     API_KEY=your_api_key_here
     ```

3. **Install Dependencies**
   ```bash
   cd Develop
   npm run install
   ```
   This will install dependencies for both the client and server.

4. **Run the Application**

   **Option A: Development Mode (Recommended)**
   ```bash
   npm run start:dev
   ```
   This runs both the server and client in development mode with hot-reloading.
   - Server runs on: `http://localhost:3001`
   - Client runs on: `http://localhost:5173` (or the next available port)

   **Option B: Production Mode**
   ```bash
   npm start
   ```
   This builds the client and runs the production server.
   - Application runs on: `http://localhost:3001`

5. **Access the Application**
   - Open your browser and navigate to the URL shown in the terminal
   - Enter a U.S. state name to search for national parks
   - View results, save searches, and manage your search history

### Available Scripts

From the `Develop` directory:

- `npm run start:dev` - Run both client and server in development mode
- `npm start` - Build client and run production server
- `npm run server` - Run only the server
- `npm run server:dev` - Run server in development mode
- `npm run client:dev` - Run only the client in development mode
- `npm run client:build` - Build the client for production
- `npm run install` - Install all dependencies (client + server)

## Project Structure
```
Develop/
├── client/           # Frontend application
│   ├── src/         # TypeScript source files
│   ├── public/      # Static assets
│   └── dist/        # Built files (generated)
├── server/          # Backend application
│   ├── src/         # TypeScript source files
│   ├── db/          # JSON database files
│   └── dist/        # Compiled files (generated)
└── package.json     # Root package configuration
```

## Learning Outcomes
Through this project, we learned:
- How to make HTTP requests using the Fetch API
- Setting up and working with Express.js servers
- Implementing RESTful API endpoints
- Managing environment variables for sensitive data
- TypeScript configuration and usage in both frontend and backend
- Client-server architecture and communication
- Working with third-party APIs
- Data persistence using JSON files
- Modern development workflows with build tools

## Acknowledgments
- Original assignment and starter code provided by edX Boot Camps
- National Park Service for providing the public API
- Built for educational purposes only

---

**Note**: This project is part of a learning journey in full-stack web development and demonstrates fundamental concepts in server-side programming, API integration, and client-server communication.