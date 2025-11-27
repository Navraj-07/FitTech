# FitTech - AI-Powered Fitness Platform

A comprehensive fitness platform with AI chatbot, live trainer support, class booking, and real-time gym crowd tracking.

## Features

### 1. 🤖 AI Fitness Chatbot
- 24/7 AI-powered fitness guidance
- Exercise explanations with step-by-step instructions
- Warmup recommendations
- Nutrition and posture tips
- Answers fitness questions using OpenAI GPT

### 2. 👨‍🏫 Live Trainer Support
- Real-time chat with certified trainers
- File upload for form checks (videos/images)
- Trainer availability status
- One-on-one guidance and feedback

### 3. 📅 Easy Class Booking
- Calendar view for class scheduling
- Book yoga, Zumba, PT sessions, and more
- Class capacity tracking
- Cancel bookings easily
- View your upcoming classes

### 4. 👥 Gym Crowd Levels
- Real-time gym occupancy tracking
- Check-in/Check-out system
- Traffic meter (Green/Yellow/Red)
- Best time to visit suggestions
- Real-time updates via WebSocket

## Tech Stack

### Backend
- Node.js & Express
- Socket.io for real-time communication
- OpenAI API integration
- Multer for file uploads

### Frontend
- React
- React Router
- Axios for API calls
- Socket.io-client for real-time updates
- React Calendar for booking

## Setup Instructions

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Start the server:
```bash
npm start
```

For development with auto-reload:
```bash
npm run dev
```

The backend will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

The frontend will run on `http://localhost:3000`

## API Endpoints

### AI Chatbot
- `POST /api/ai/chat` - Send message to AI chatbot

### Trainer Support
- `GET /api/trainer/list` - Get all trainers
- `GET /api/trainer/:trainerId/availability` - Check trainer availability
- `POST /api/trainer/upload` - Upload workout video/image
- `GET /api/trainer/chat/:trainerId/:userId` - Get chat history
- `POST /api/trainer/chat/:trainerId/:userId` - Send message

### Class Booking
- `GET /api/classes` - Get all classes (optional ?date=YYYY-MM-DD)
- `GET /api/classes/:id` - Get class details
- `POST /api/classes/:id/book` - Book a class
- `POST /api/classes/:id/cancel` - Cancel booking
- `GET /api/classes/user/:userId/bookings` - Get user bookings
- `GET /api/classes/calendar/range` - Get classes by date range

### Gym Crowd Levels
- `GET /api/crowd/current` - Get current crowd level
- `POST /api/crowd/checkin` - Check in to gym
- `POST /api/crowd/checkout` - Check out of gym

## WebSocket Events

### Trainer Chat
- `join-trainer-chat` - Join trainer chat room
- `trainer-message` - Send message as trainer
- `user-message` - Send message as user
- `new-message` - Receive new message

### Crowd Updates
- `check-in` - User checks in
- `check-out` - User checks out
- `crowd-update` - Receive crowd level update

## Project Structure

```
FitTech/
├── backend/
│   ├── routes/
│   │   ├── ai.js
│   │   ├── trainer.js
│   │   ├── classes.js
│   │   └── crowd.js
│   ├── uploads/
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Home.js
│   │   │   ├── AIChatbot.js
│   │   │   ├── TrainerSupport.js
│   │   │   ├── ClassBooking.js
│   │   │   └── GymCrowd.js
│   │   ├── App.js
│   │   ├── App.css
│   │   ├── index.js
│   │   └── index.css
│   └── package.json
└── README.md
```

## Notes

- The OpenAI API key is currently hardcoded in the backend. In production, use environment variables.
- Data is stored in-memory. For production, use a proper database (MongoDB, PostgreSQL, etc.).
- File uploads are stored in `backend/uploads/` directory.
- User authentication is not implemented - user IDs are generated on the fly. Add proper auth for production.

## Future Enhancements

- User authentication and profiles
- Database integration
- Payment processing for classes
- Push notifications
- Advanced analytics
- Mobile app version
- IoT integration for automatic crowd tracking

## License

MIT

