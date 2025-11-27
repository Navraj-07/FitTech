# Quick Start Guide

## Prerequisites
- Node.js (v14 or higher)
- npm or yarn

## Step-by-Step Setup

### 1. Install Backend Dependencies
```bash
cd backend
npm install
```

### 2. Install Frontend Dependencies
```bash
cd ../frontend
npm install
```

### 3. Start the Backend Server
In the `backend` directory:
```bash
npm start
```
The backend will run on `http://localhost:5000`

### 4. Start the Frontend (in a new terminal)
In the `frontend` directory:
```bash
npm start
```
The frontend will automatically open at `http://localhost:3000`

## Using the Application

1. **Home Page**: Overview of all features
2. **AI Chatbot**: Click "AI Chatbot" to start chatting with the AI fitness assistant
3. **Trainer Support**: Select a trainer and start chatting or upload workout videos
4. **Classes**: Browse and book fitness classes using the calendar
5. **Gym Crowd**: Check in/out and see real-time gym occupancy

## Troubleshooting

### Port Already in Use
If port 5000 or 3000 is already in use:
- Backend: Set `PORT` environment variable (e.g., `PORT=5001 npm start`)
- Frontend: React will prompt to use a different port

### CORS Errors
Make sure the backend is running before starting the frontend.

### OpenAI API Errors
If you see API errors, check that the API key in `backend/routes/ai.js` is valid.

### File Upload Issues
Make sure the `backend/uploads/` directory exists and has write permissions.

