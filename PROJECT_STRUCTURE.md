# AI HABIT COACH - PROJECT STRUCTURE & FOUNDATION

## 📁 Complete Project Structure

```
ai-habit-coach/
│
├── 📄 README.md                          # Main project documentation
├── 📄 README.txt                         # Original documentation
├── 📄 package.json                       # Root dependencies (React version)
├── 📄 vite.config.ts                     # Vite configuration
├── 📄 tailwind.config.js                 # Tailwind CSS configuration
├── 📄 tsconfig.json                      # TypeScript configuration
│
├── 📁 simple-app/                        # ⭐ MAIN APPLICATION FOLDER
│   │
│   ├── 📄 README.md                      # Quick start guide
│   ├── 📄 README.txt                     # Detailed documentation
│   ├── 📄 package.json                   # Application dependencies
│   ├── 📄 config.json                    # Application configuration
│   ├── 📄 config.production.json         # Production configuration
│   ├── 📄 .env.example                   # Environment variables template
│   │
│   ├── 📁 frontend/                      # 🎨 FRONTEND FILES
│   │   ├── 📄 index.html                 # Main application (modular)
│   │   ├── 📄 style.css                  # Application styles
│   │   ├── 📄 app.js                     # Application logic
│   │   └── 📄 ai-habit-coach.html        # Standalone demo version
│   │
│   ├── 📁 backend/                       # 🔧 BACKEND FILES
│   │   ├── 📄 server.js                  # Express server + API endpoints
│   │   └── 📄 db.js                      # MongoDB connection
│   │
│   └── 📁 docs/                          # 📚 DOCUMENTATION (optional)
│       ├── 📄 AI_BACKEND_COMPLETE.txt
│       ├── 📄 CONFIG_GUIDE.txt
│       ├── 📄 JSON_CONFIG_COMPLETE.txt
│       ├── 📄 PROJECT_SUMMARY.txt
│       ├── 📄 QUICK_START.txt
│       └── 📄 VS_CODE_GUIDE.txt
│
├── 📁 src/                               # React version source (optional)
├── 📁 public/                            # React version public files
└── 📁 examples/                          # Example files
```

---

## 🎯 Project Foundation

### 1. Application Versions

#### **Version A: Standalone Demo** (ai-habit-coach.html)
- **Location:** `simple-app/frontend/ai-habit-coach.html`
- **Type:** Single-file HTML application
- **Size:** 33KB
- **Features:**
  - Complete habit tracking system
  - AI Coach integration
  - No backend required
  - Embedded CSS and JavaScript
  - Google AI API key included (demo only)
- **Use Case:** Quick demo, testing, offline use
- **How to Run:** Open file in browser

#### **Version B: Full-Stack Application** (index.html + backend)
- **Location:** `simple-app/`
- **Type:** Modular web application
- **Components:**
  - Frontend: HTML + CSS + JavaScript (separate files)
  - Backend: Node.js + Express + MongoDB
  - Configuration: JSON files
- **Features:**
  - Secure API key on server
  - User authentication (JWT)
  - Database persistence
  - RESTful API
  - Production-ready
- **Use Case:** Production deployment, development
- **How to Run:** 
  ```bash
  cd simple-app
  npm install
  npm start
  # Open frontend/index.html in browser
  ```

---

## 🏗️ Architecture Foundation

### Frontend Architecture

```
Frontend (Browser)
├── HTML Structure (index.html / ai-habit-coach.html)
│   ├── Auth Page (Login/Signup)
│   ├── Dashboard Page
│   │   ├── User Profile Section
│   │   ├── Stats Display (Streak, Points)
│   │   ├── Habit List
│   │   ├── Progress Chart
│   │   └── AI Coach Chat
│   └── Habit Detail Page
│       ├── Task Completion Form
│       ├── Progress Bar
│       └── Task History
│
├── CSS Styling (style.css)
│   ├── Color Scheme
│   │   ├── Primary: #00D4FF (Cyan Blue)
│   │   ├── Accent: #FFB3B3 (Coral Pink)
│   │   ├── Highlight: #D4FF00 (Neon Yellow)
│   │   └── Dark: #1A1F3A (Navy Blue)
│   ├── Layout System
│   │   ├── Flexbox for alignment
│   │   ├── Grid for dashboard
│   │   └── Responsive breakpoints
│   └── Components
│       ├── Cards (12px border-radius)
│       ├── Buttons (pill-shaped)
│       ├── Forms (clean inputs)
│       └── Charts (Chart.js)
│
└── JavaScript Logic (app.js)
    ├── State Management
    │   ├── currentUser
    │   ├── habits array
    │   └── selectedHabit
    ├── API Communication
    │   ├── Authentication
    │   ├── Habit CRUD
    │   └── AI Chat
    ├── UI Updates
    │   ├── DOM manipulation
    │   ├── Event listeners
    │   └── Dynamic rendering
    └── Data Processing
        ├── Streak calculation
        ├── Points calculation
        └── Chart data preparation
```

### Backend Architecture

```
Backend (Node.js + Express)
├── Server (server.js)
│   ├── Express App Setup
│   │   ├── Middleware (CORS, JSON parser)
│   │   ├── Authentication middleware
│   │   └── Error handling
│   │
│   ├── API Routes
│   │   ├── /api/auth/*
│   │   │   ├── POST /signup
│   │   │   └── POST /login
│   │   ├── /api/habits/*
│   │   │   ├── GET /habits
│   │   │   ├── POST /habits
│   │   │   └── POST /habits/:id/tasks
│   │   └── /api/ai/*
│   │       ├── GET /welcome
│   │       ├── POST /chat
│   │       └── POST /feedback
│   │
│   └── Business Logic
│       ├── User authentication (JWT + bcrypt)
│       ├── Habit management
│       ├── Task completion
│       └── AI integration
│
└── Database (db.js)
    ├── MongoDB Connection
    ├── Collections
    │   ├── users
    │   │   ├── email (string)
    │   │   ├── password (hashed)
    │   │   └── createdAt (date)
    │   └── habits
    │       ├── userId (ObjectId)
    │       ├── name (string)
    │       ├── tasks (array)
    │       ├── points (number)
    │       └── createdAt (date)
    └── Query Methods
```

---

## 🔧 Configuration Foundation

### config.json Structure

```json
{
  "server": {
    "port": 3000,
    "host": "localhost",
    "corsOrigins": ["http://localhost:5500", "*"]
  },
  "database": {
    "uri": "mongodb://localhost:27017",
    "name": "ai_habit_coach",
    "options": {
      "useNewUrlParser": true,
      "useUnifiedTopology": true
    }
  },
  "auth": {
    "jwtSecret": "your-secret-key-change-this-in-production",
    "jwtExpiresIn": "7d",
    "bcryptRounds": 10
  },
  "api": {
    "googleAI": {
      "key": "AIzaSyA5AwlNSQl3SojsVQwlfE5Cp0__4HXLJGg",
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

## 📊 Data Flow Foundation

### User Authentication Flow
```
1. User enters email + password
2. Frontend → POST /api/auth/signup or /login
3. Backend validates credentials
4. Backend generates JWT token
5. Backend ← Returns token + user data
6. Frontend stores token in localStorage
7. Frontend redirects to dashboard
```

### Habit Creation Flow
```
1. User clicks "Add Habit"
2. User enters habit name
3. Frontend → POST /api/habits with token
4. Backend verifies token
5. Backend creates habit in MongoDB
6. Backend ← Returns habit object
7. Frontend updates UI with new habit
```

### Task Completion Flow
```
1. User selects habit
2. User chooses difficulty level
3. User writes feedback
4. Frontend → POST /api/habits/:id/tasks with token
5. Backend verifies token
6. Backend adds task to habit
7. Backend calculates new points
8. Backend updates streak
9. Backend → POST /api/ai/feedback (AI response)
10. Backend ← Returns updated habit + AI message
11. Frontend updates UI (points, streak, chart)
12. Frontend displays AI feedback
```

### AI Chat Flow
```
1. User types message
2. Frontend calculates user stats (streak, points)
3. Frontend → POST /api/ai/chat with message + stats
4. Backend builds context-aware prompt
5. Backend → Google AI API
6. Google AI ← Returns response
7. Backend ← Returns AI response
8. Frontend displays message in chat
```

---

## 🎨 Design Foundation

### Color System
```css
/* Primary Colors */
--primary: #00D4FF;           /* Cyan Blue - Main actions */
--primary-dark: #00A8CC;      /* Darker cyan - Hover states */

/* Accent Colors */
--accent-coral: #FFB3B3;      /* Coral Pink - Achievements */
--accent-yellow: #D4FF00;     /* Neon Yellow - Streaks */
--accent-green: #B4FF00;      /* Lime Green - Notifications */

/* Neutral Colors */
--dark: #1A1F3A;              /* Navy Blue - Text, sidebar */
--gray: #666666;              /* Medium gray - Secondary text */
--light-gray: #F5F5F5;        /* Light gray - Backgrounds */
--white: #FFFFFF;             /* White - Cards, main bg */

/* Semantic Colors */
--success: #4CAF50;           /* Green - Success messages */
--error: #F44336;             /* Red - Error messages */
--warning: #FF9800;           /* Orange - Warnings */
--info: #2196F3;              /* Blue - Info messages */
```

### Typography
```css
/* Font Family */
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;

/* Font Sizes */
--font-xs: 12px;              /* Small labels */
--font-sm: 14px;              /* Body text */
--font-md: 16px;              /* Default */
--font-lg: 20px;              /* Subheadings */
--font-xl: 24px;              /* Headings */
--font-2xl: 32px;             /* Page titles */
--font-3xl: 48px;             /* Hero text */

/* Font Weights */
--weight-normal: 400;
--weight-medium: 500;
--weight-semibold: 600;
--weight-bold: 700;
```

### Spacing System
```css
/* Spacing Scale (8px base) */
--space-1: 8px;               /* xs */
--space-2: 16px;              /* sm */
--space-3: 24px;              /* md */
--space-4: 32px;              /* lg */
--space-5: 40px;              /* xl */
--space-6: 48px;              /* 2xl */

/* Border Radius */
--radius-sm: 4px;             /* Small elements */
--radius-md: 8px;             /* Buttons, inputs */
--radius-lg: 12px;            /* Cards */
--radius-xl: 16px;            /* Large cards */
--radius-full: 9999px;        /* Pills, badges */
```

---

## 🔐 Security Foundation

### Authentication
- **Method:** JWT (JSON Web Tokens)
- **Storage:** localStorage (client-side)
- **Expiration:** 7 days (configurable)
- **Password Hashing:** bcrypt (10 rounds)

### API Security
- **CORS:** Configured origins only
- **Authentication:** Required for all protected routes
- **API Key:** Server-side only (not exposed to client)
- **Input Validation:** All user inputs validated

### Best Practices
```javascript
// ✅ CORRECT: API key on server
// backend/server.js
const apiKey = config.api.googleAI.key;

// ❌ WRONG: API key in frontend
// frontend/app.js
// const apiKey = 'AIzaSy...'; // Never do this!

// ✅ CORRECT: Token in headers
fetch('/api/habits', {
  headers: {
    'Authorization': `Bearer ${token}`
  }
});

// ✅ CORRECT: Password hashing
const hashedPassword = await bcrypt.hash(password, 10);

// ❌ WRONG: Plain text password
// const password = 'password123'; // Never store plain text!
```

---

## 📦 Dependencies Foundation

### Frontend Dependencies
```json
{
  "dependencies": {
    "chart.js": "^4.4.0"        // Progress charts
  }
}
```
**Note:** Frontend uses vanilla JavaScript, no build process needed.

### Backend Dependencies
```json
{
  "dependencies": {
    "express": "^4.18.2",       // Web server
    "cors": "^2.8.5",           // CORS middleware
    "mongodb": "^6.3.0",        // Database driver
    "jsonwebtoken": "^9.0.2",   // JWT authentication
    "bcryptjs": "^2.4.3"        // Password hashing
  },
  "devDependencies": {
    "nodemon": "^3.0.2"         // Auto-restart server
  }
}
```

---

## 🚀 Deployment Foundation

### Development Environment
```bash
# Prerequisites
- Node.js 18+ installed
- MongoDB installed and running
- Modern browser (Chrome, Firefox, Safari, Edge)

# Setup
cd simple-app
npm install
mongod                    # Start MongoDB
npm start                 # Start backend server
# Open frontend/index.html in browser
```

### Production Environment
```bash
# Backend Deployment (Heroku/Railway/Render)
1. Set environment variables
   - MONGODB_URI (MongoDB Atlas)
   - JWT_SECRET (strong random string)
   - GOOGLE_AI_KEY (API key)
   - PORT (server port)

2. Update config.json for production
   - Change CORS origins
   - Use production database
   - Increase bcrypt rounds

3. Deploy backend
   - Push to Git repository
   - Connect to deployment platform
   - Set environment variables
   - Deploy

# Frontend Deployment (Netlify/Vercel)
1. Update API_URL in app.js
   - Point to production backend URL

2. Deploy frontend
   - Upload frontend/ folder
   - Configure build settings
   - Deploy

# Database (MongoDB Atlas)
1. Create cluster
2. Create database user
3. Whitelist IP addresses
4. Get connection string
5. Update backend config
```

---

## 📝 File Descriptions

### Frontend Files

**index.html** (5.7KB)
- Main application HTML structure
- Three pages: Auth, Dashboard, Habit Detail
- Modular design with separate CSS and JS
- Uses backend API for all operations

**style.css** (8.5KB)
- Complete application styling
- Color scheme implementation
- Responsive design
- Component styles (cards, buttons, forms)

**app.js** (16KB)
- Application logic and state management
- API communication functions
- UI update functions
- Event handlers
- Data processing (streak, points, charts)

**ai-habit-coach.html** (33KB)
- Standalone single-file version
- Embedded CSS and JavaScript
- No backend required
- Demo/testing purposes
- Google AI API key included

### Backend Files

**server.js** (11KB)
- Express server setup
- API route definitions
- Authentication middleware
- Business logic
- AI integration
- Error handling

**db.js** (641 bytes)
- MongoDB connection setup
- Database initialization
- Connection error handling
- Database getter function

### Configuration Files

**config.json** (804 bytes)
- Application configuration
- Server settings
- Database connection
- JWT settings
- Google AI API configuration
- Feature settings (points system)

**package.json** (562 bytes)
- Project metadata
- Dependencies list
- Scripts (start, dev)
- Node.js version

**config.production.json** (741 bytes)
- Production configuration template
- Security best practices
- Production database settings
- Restricted CORS origins

**.env.example** (602 bytes)
- Environment variables template
- All configurable values
- Setup instructions

---

## 🎯 Quick Reference

### Start Development
```bash
# Terminal 1: Start MongoDB
mongod

# Terminal 2: Start Backend
cd simple-app
npm start

# Browser: Open Frontend
open frontend/index.html
# or use Live Server in VS Code
```

### Test Standalone Version
```bash
# Just open in browser
open simple-app/frontend/ai-habit-coach.html
```

### Common Tasks
```bash
# Install dependencies
cd simple-app && npm install

# Start with auto-reload
npm run dev

# Check MongoDB status
mongod --version

# View backend logs
npm start
# (logs appear in terminal)

# Test API endpoints
curl http://localhost:3000/api/habits
# (requires authentication token)
```

---

## 📚 Documentation Files

All documentation is organized in `simple-app/`:

- **README.md** - Quick start guide
- **README.txt** - Detailed instructions
- **QUICK_START.txt** - Fast setup (5 minutes)
- **VS_CODE_GUIDE.txt** - VS Code specific setup
- **CONFIG_GUIDE.txt** - Configuration details
- **AI_BACKEND_COMPLETE.txt** - AI implementation guide
- **PROJECT_SUMMARY.txt** - Technical overview
- **JSON_CONFIG_COMPLETE.txt** - JSON configuration docs

---

## ✅ Project Status

**Current Version:** v18 (Restored)
**Status:** Production Ready ✅

**Features:**
- ✅ User authentication (JWT)
- ✅ Habit management (CRUD)
- ✅ Task completion (3 levels)
- ✅ Streak tracking
- ✅ Points system
- ✅ Progress charts
- ✅ AI Coach chat
- ✅ Secure backend API
- ✅ MongoDB database
- ✅ Complete documentation

**Versions:**
- ✅ Standalone demo (ai-habit-coach.html)
- ✅ Full-stack app (index.html + backend)
- ✅ Production config
- ✅ Development setup

---

## 🎉 Ready to Use!

The project is fully structured, documented, and ready for:
- Development
- Testing
- Deployment
- Customization
- Extension

**Start building habits today!** 🔥
