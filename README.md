# Welcome to Your Miaoda Project
Miaoda Application Link URL
    URL:https://medo.dev/projects/app-8jenxz7q8e81

# AI Habit Coach

A habit tracking application with AI-powered coaching using Google Gemini API.

## 📦 Two Versions Available

### 1. **Single-File Version** (Quick Demo)
- **File:** `simple-app/frontend/ai-habit-coach.html`
- **Use Case:** Quick demo, no backend needed
- **Setup:** Just open the HTML file in a browser
- **Note:** API key is in the file (for demo purposes only)

### 2. **Full-Stack Version** (Production Ready)
- **Location:** `simple-app/` folder
- **Use Case:** Production deployment with secure backend
- **Features:** 
  - Secure API key on server
  - MongoDB database
  - User authentication
  - RESTful API

---

## 🚀 Quick Start

### Option 1: Single-File Demo
```bash
# Just open the file
open simple-app/frontend/ai-habit-coach.html
# or double-click the file
```

### Option 2: Full-Stack App

1. **Install Dependencies**
   ```bash
   cd simple-app
   npm install
   ```

2. **Start MongoDB**
   ```bash
   mongod
   ```

3. **Start Backend**
   ```bash
   npm start
   ```

4. **Open Frontend**
   - Open `simple-app/frontend/index.html` in browser
   - Or use Live Server in VS Code

---

## ⚙️ Configuration

Edit `simple-app/config.json`:

```json
{
  "server": {
    "port": 3000,
    "host": "localhost",
    "corsOrigins": ["http://localhost:5500", "*"]
  },
  "database": {
    "uri": "mongodb://localhost:27017",
    "name": "ai_habit_coach"
  },
  "auth": {
    "jwtSecret": "your-secret-key-change-this-in-production",
    "jwtExpiresIn": "7d",
    "bcryptRounds": 10
  },
  "api": {
    "googleAI": {
      "key": "YOUR-GOOGLE-AI-API-KEY",
      "model": "gemini-2.0-flash",
      "url": "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent"
    }
  },
  "features": {
    "points": {
      "low": 10,
      "moderate": 25,
      "high": 50
    },
    "progressGoal": 30
  }
}
```

---

## ✨ Features

- ✅ **User Authentication** - Signup/Login with JWT
- ✅ **Habit Management** - Create and track habits
- ✅ **Task Completion** - 3 difficulty levels (Low, Moderate, High)
- ✅ **Streak Tracking** - Consecutive days counter
- ✅ **Points System** - Earn rewards (10/25/50 points)
- ✅ **Progress Charts** - Visual progress tracking
- ✅ **AI Coach** - Personalized motivation and feedback
- ✅ **Context-Aware AI** - AI knows your stats and progress

---

## 🛠️ Tech Stack

**Frontend:**
- HTML5, CSS3, JavaScript
- Chart.js for visualizations
- Responsive design

**Backend:**
- Node.js + Express
- MongoDB for data storage
- JWT authentication
- bcrypt password hashing

**AI:**
- Google Gemini 2.0 Flash API
- Context-aware responses
- Personalized coaching

---

## 📡 API Endpoints

### Authentication
- `POST /api/auth/signup` - Create new account
- `POST /api/auth/login` - User login

### Habits
- `GET /api/habits` - Get all user habits
- `POST /api/habits` - Create new habit
- `POST /api/habits/:id/tasks` - Complete a task

### AI Coach
- `GET /api/ai/welcome` - Get welcome message with stats
- `POST /api/ai/chat` - Chat with AI Coach
- `POST /api/ai/feedback` - Get AI feedback after task completion

---

## 📁 Project Structure

```
ai-habit-coach/
├── ai-habit-coach.html          # ⚠️ MOVED to simple-app/frontend/
├── simple-app/                  # ⭐ Main application folder
│   ├── README.md                # Setup instructions
│   ├── package.json             # Dependencies
│   ├── config.json              # Configuration
│   ├── frontend/
│   │   ├── ai-habit-coach.html  # 🎯 Single-file demo (moved here)
│   │   ├── index.html           # Main HTML
│   │   ├── style.css            # Styles
│   │   └── app.js               # Frontend logic
│   └── backend/
│       ├── server.js            # Express server + API
│       └── db.js                # MongoDB connection
└── PROJECT_STRUCTURE.md         # 📚 Complete structure documentation
```

**See [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) for complete documentation.**

---

## 🎨 Design

**Color Scheme:**
- Primary: Bright Cyan Blue (#00D4FF)
- Accent: Coral Pink (#FFB3B3)
- Highlight: Neon Yellow (#D4FF00)
- Success: Lime Green (#B4FF00)
- Dark: Navy Blue (#1A1F3A)
- Background: White (#FFFFFF)

**UI Elements:**
- Rounded corners (12px)
- Pill-shaped badges
- Gradient backgrounds
- Card-based layout
- Responsive grid

---

## 🔒 Security

**Full-Stack Version:**
- ✅ API key secured on server
- ✅ JWT token authentication
- ✅ Password hashing with bcrypt
- ✅ CORS configuration
- ✅ Input validation

**Single-File Version:**
- ⚠️ API key exposed (demo only)
- ⚠️ No authentication
- ⚠️ Client-side only

---

## 🧪 Testing

1. **Start the app**
2. **Sign up** with email and password
3. **Create a habit** (e.g., "Morning Exercise")
4. **Complete a task** - Select difficulty and add feedback
5. **Check your streak** - See consecutive days
6. **View progress** - Check the chart
7. **Chat with AI** - Ask for motivation

---

## 📝 Usage Example

```javascript
// Example: Complete a task
POST /api/habits/123/tasks
{
  "level": "moderate",
  "feedback": "Completed 30 minutes of exercise"
}

// Response
{
  "message": "Task completed successfully",
  "habit": {
    "name": "Morning Exercise",
    "points": 125,
    "tasks": [...]
  }
}
```

---

## 🚀 Deployment

### Backend Deployment
1. Set environment variables
2. Use production MongoDB (MongoDB Atlas)
3. Change JWT secret
4. Restrict CORS origins
5. Deploy to Heroku/Railway/Render

### Frontend Deployment
- Deploy to Netlify/Vercel
- Update API_URL to backend URL
- Enable HTTPS

---

## 🤝 Contributing

This is a demo project. Feel free to:
- Fork and modify
- Add new features
- Improve the UI
- Enhance AI prompts

---

## 📄 License

MIT License - Free to use and modify

---

## 🎯 Roadmap

- [ ] Add habit categories
- [ ] Add habit reminders
- [ ] Add social features (share progress)
- [ ] Add habit templates
- [ ] Add dark mode
- [ ] Add mobile app
- [ ] Add voice input for AI chat
- [ ] Add habit analytics

---

## 💡 Tips

1. **For Demo:** Use `ai-habit-coach.html`
2. **For Development:** Use `simple-app/` with backend
3. **For Production:** Deploy backend separately, secure API keys
4. **Get Google AI API Key:** https://makersuite.google.com/app/apikey

---

## 📞 Support

For issues or questions:
1. Check the code comments
2. Review the API endpoints
3. Check browser console for errors
4. Verify MongoDB is running
5. Ensure backend is started

---

## 🎉 Credits

Built with:
- Google Gemini AI
- Chart.js
- MongoDB
- Express.js
- Vanilla JavaScript

---

**Build habits. Track progress. Stay consistent.** 🔥
