# AI HABIT COACH - FOUNDATION DOCUMENT

## 🎯 Project Overview

**Name:** AI Habit Coach  
**Tagline:** Build habits. Track progress. Stay consistent.  
**Version:** v18 (Restructured)  
**Status:** Production Ready ✅

---

## 📂 File Organization

### Current Structure (After Reorganization)

```
ai-habit-coach/
│
├── 📄 README.md                          # Main documentation
├── 📄 PROJECT_STRUCTURE.md               # Complete structure guide
├── 📄 FOUNDATION.md                      # This file
│
├── 📁 simple-app/                        # ⭐ MAIN APPLICATION
│   │
│   ├── 📄 README.md                      # Quick start
│   ├── 📄 package.json                   # Dependencies
│   ├── 📄 config.json                    # Configuration
│   │
│   ├── 📁 frontend/                      # 🎨 All frontend files
│   │   ├── 📄 ai-habit-coach.html        # Single-file demo (33KB)
│   │   ├── 📄 index.html                 # Main app HTML (5.7KB)
│   │   ├── 📄 style.css                  # Styles (8.5KB)
│   │   └── 📄 app.js                     # Logic (16KB)
│   │
│   └── 📁 backend/                       # 🔧 All backend files
│       ├── 📄 server.js                  # Express + API (11KB)
│       └── 📄 db.js                      # MongoDB (641B)
│
└── 📁 docs/                              # 📚 Documentation (optional)
```

---

## 🏗️ Foundation Principles

### 1. Separation of Concerns

**Frontend** (`simple-app/frontend/`)
- All user interface files
- HTML, CSS, JavaScript
- Runs in browser
- Communicates with backend via API

**Backend** (`simple-app/backend/`)
- All server-side logic
- Express.js server
- MongoDB database
- API endpoints
- Secure operations

**Configuration** (`simple-app/`)
- config.json - Application settings
- package.json - Dependencies
- .env.example - Environment template

### 2. Two Application Versions

**Version A: Standalone Demo**
- File: `frontend/ai-habit-coach.html`
- Type: Single-file application
- Purpose: Quick demo, testing, offline use
- Features: Complete app in one file
- Limitation: API key exposed (demo only)

**Version B: Full-Stack Production**
- Files: `frontend/` + `backend/`
- Type: Modular application
- Purpose: Production deployment
- Features: Secure, scalable, maintainable
- Advantage: API key on server, authentication

### 3. Clear File Naming

**HTML Files:**
- `index.html` - Main modular application
- `ai-habit-coach.html` - Standalone demo

**JavaScript Files:**
- `app.js` - Frontend application logic
- `server.js` - Backend server logic
- `db.js` - Database connection

**CSS Files:**
- `style.css` - Application styles

**Config Files:**
- `config.json` - Development configuration
- `config.production.json` - Production template
- `.env.example` - Environment variables

---

## 🎨 Design Foundation

### Color Palette

```css
/* Primary Brand Colors */
--cyan-blue: #00D4FF;         /* Main actions, navigation */
--navy-blue: #1A1F3A;         /* Dark elements, text */

/* Accent Colors */
--coral-pink: #FFB3B3;        /* Achievement badges */
--neon-yellow: #D4FF00;       /* Streak indicators */
--lime-green: #B4FF00;        /* Notifications */

/* Neutral Colors */
--white: #FFFFFF;             /* Background, cards */
--light-gray: #F5F5F5;        /* Section backgrounds */
--gray: #666666;              /* Secondary text */
```

### Visual Style

**Shapes:**
- Border radius: 12px (cards, containers)
- Pill-shaped badges (border-radius: 9999px)
- Rounded buttons (8-12px radius)

**Layout:**
- Left sidebar navigation (cyan blue)
- Top badge display (horizontal pills)
- Main content area (white background)
- Right panel (notifications, AI coach)
- Bottom search bar (lime green)

**Components:**
- Cards with subtle shadows
- Dual-line progress charts
- Speech bubble buttons
- Bell icon notifications
- Grid-based layout

---

## 🔧 Technical Foundation

### Frontend Stack

**Core Technologies:**
- HTML5 - Structure
- CSS3 - Styling
- JavaScript (ES6+) - Logic
- Chart.js - Visualizations

**No Build Process:**
- Vanilla JavaScript
- No transpilation needed
- Direct browser execution
- Fast development

**Browser Support:**
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Backend Stack

**Core Technologies:**
- Node.js 18+ - Runtime
- Express.js 4.18+ - Web framework
- MongoDB 6.0+ - Database
- JWT - Authentication

**Key Libraries:**
- bcryptjs - Password hashing
- jsonwebtoken - JWT tokens
- cors - Cross-origin requests
- mongodb - Database driver

**API Design:**
- RESTful architecture
- JSON request/response
- Token-based auth
- Error handling

### Database Design

**Collections:**

```javascript
// users collection
{
  _id: ObjectId,
  email: String,
  password: String (hashed),
  createdAt: Date
}

// habits collection
{
  _id: ObjectId,
  userId: ObjectId,
  name: String,
  tasks: [
    {
      level: String,      // 'low', 'moderate', 'high'
      feedback: String,
      points: Number,
      completedAt: Date
    }
  ],
  points: Number,
  createdAt: Date
}
```

---

## 🔐 Security Foundation

### Authentication Flow

```
1. User signs up
   ↓
2. Password hashed with bcrypt
   ↓
3. User stored in database
   ↓
4. User logs in
   ↓
5. JWT token generated
   ↓
6. Token sent to client
   ↓
7. Client stores token (localStorage)
   ↓
8. Client sends token with requests
   ↓
9. Server verifies token
   ↓
10. Request processed
```

### Security Measures

**Password Security:**
- bcrypt hashing (10 rounds)
- Never store plain text
- Minimum length validation

**Token Security:**
- JWT with secret key
- 7-day expiration
- Verified on every request

**API Security:**
- CORS configuration
- Authentication required
- Input validation
- Error handling

**API Key Security:**
- Stored on server only
- Never exposed to client
- Environment variables (production)

---

## 📊 Data Flow Foundation

### Complete User Journey

```
1. Landing Page
   ↓
2. Sign Up / Login
   ↓
3. Dashboard (with AI welcome)
   ↓
4. View Habits List
   ↓
5. Add New Habit
   ↓
6. Select Habit
   ↓
7. Complete Task
   ↓
8. Receive Points & AI Feedback
   ↓
9. Update Streak
   ↓
10. View Progress Chart
   ↓
11. Chat with AI Coach
   ↓
12. Repeat Daily
```

### API Request Flow

```
Frontend                Backend                 Database
   |                       |                        |
   |-- POST /api/auth/login -->|                   |
   |                       |-- Query users ------->|
   |                       |<-- User data ---------|
   |<-- JWT token ---------|                       |
   |                       |                        |
   |-- GET /api/habits --->|                       |
   |   (with token)        |-- Verify token        |
   |                       |-- Query habits ------>|
   |                       |<-- Habits data -------|
   |<-- Habits array ------|                       |
   |                       |                        |
   |-- POST /api/habits/:id/tasks -->|             |
   |   (with token)        |-- Verify token        |
   |                       |-- Update habit ------>|
   |                       |<-- Updated habit -----|
   |                       |-- Call Google AI      |
   |<-- Updated + AI ------|                       |
```

---

## 🚀 Development Foundation

### Local Development Setup

**Prerequisites:**
```bash
# Check Node.js version
node --version  # Should be 18+

# Check MongoDB installation
mongod --version

# Check npm
npm --version
```

**Installation:**
```bash
# 1. Navigate to project
cd ai-habit-coach/simple-app

# 2. Install dependencies
npm install

# 3. Start MongoDB (separate terminal)
mongod

# 4. Start backend server
npm start

# 5. Open frontend
# Open frontend/index.html in browser
# or use Live Server in VS Code
```

**Development Workflow:**
```bash
# Edit frontend files
# - frontend/index.html
# - frontend/style.css
# - frontend/app.js
# Refresh browser to see changes

# Edit backend files
# - backend/server.js
# - backend/db.js
# Restart server (Ctrl+C, npm start)
# or use nodemon for auto-restart
```

### Testing Workflow

**Manual Testing:**
```
1. Sign up with test email
2. Create test habit
3. Complete task (low level)
4. Check points (should be +10)
5. Complete task (moderate level)
6. Check points (should be +25)
7. Complete task (high level)
8. Check points (should be +50)
9. Check streak (should increment)
10. View progress chart
11. Chat with AI
12. Logout and login again
13. Verify data persists
```

**API Testing (with curl):**
```bash
# Sign up
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'

# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'

# Get habits (replace TOKEN)
curl http://localhost:3000/api/habits \
  -H "Authorization: Bearer TOKEN"
```

---

## 📦 Deployment Foundation

### Backend Deployment

**Platform Options:**
- Heroku (easy, free tier)
- Railway (modern, simple)
- Render (free tier available)
- DigitalOcean (VPS)
- AWS/GCP/Azure (enterprise)

**Deployment Steps:**
```bash
# 1. Prepare for production
# - Update config.json
# - Set environment variables
# - Use production database

# 2. Create Git repository
git init
git add .
git commit -m "Initial commit"

# 3. Deploy to platform
# (Follow platform-specific instructions)

# 4. Set environment variables
# - MONGODB_URI
# - JWT_SECRET
# - GOOGLE_AI_KEY
# - PORT

# 5. Deploy
# Platform will build and start server
```

### Frontend Deployment

**Platform Options:**
- Netlify (easy, free)
- Vercel (fast, free)
- GitHub Pages (simple)
- Cloudflare Pages (fast)

**Deployment Steps:**
```bash
# 1. Update API_URL in app.js
const API_URL = 'https://your-backend.herokuapp.com';

# 2. Upload frontend folder
# - index.html
# - style.css
# - app.js

# 3. Configure build settings
# (Usually no build needed for vanilla JS)

# 4. Deploy
# Platform will serve files
```

### Database Deployment

**MongoDB Atlas (Recommended):**
```bash
# 1. Create account at mongodb.com/cloud/atlas
# 2. Create cluster (free tier available)
# 3. Create database user
# 4. Whitelist IP addresses (0.0.0.0/0 for all)
# 5. Get connection string
# 6. Update backend config
```

---

## 🎯 Feature Foundation

### Core Features

**1. User Authentication**
- Sign up with email/password
- Login with credentials
- JWT token management
- Session persistence
- Logout functionality

**2. Habit Management**
- Create new habits
- View habit list
- Select habit for details
- Delete habits (optional)

**3. Task Completion**
- Three difficulty levels:
  - Low: 10 points
  - Moderate: 25 points
  - High: 50 points
- Feedback input
- Timestamp recording
- Points calculation

**4. Streak Tracking**
- Consecutive days counter
- Daily completion check
- Streak reset on miss
- Visual indicator (🔥)

**5. Points System**
- Points per task
- Total points display
- Points history
- Reward milestones

**6. Progress Visualization**
- Chart.js line chart
- Last 7 days view
- Last 30 days view
- Dual-line comparison

**7. AI Coach**
- Welcome message
- Task completion feedback
- Chat functionality
- Context-aware responses
- Personalized motivation

### Feature Implementation

**Streak Calculation:**
```javascript
function calculateStreak(tasks) {
  if (!tasks || tasks.length === 0) return 0;
  
  let streak = 0;
  let currentDate = new Date();
  currentDate.setHours(0, 0, 0, 0);
  
  for (let i = tasks.length - 1; i >= 0; i--) {
    const taskDate = new Date(tasks[i].completedAt);
    taskDate.setHours(0, 0, 0, 0);
    
    const diffDays = Math.floor((currentDate - taskDate) / (1000 * 60 * 60 * 24));
    
    if (diffDays === streak) {
      streak++;
    } else {
      break;
    }
  }
  
  return streak;
}
```

**Points Calculation:**
```javascript
function calculatePoints(tasks) {
  return tasks.reduce((total, task) => total + task.points, 0);
}
```

**Progress Data:**
```javascript
function getProgressData(tasks, days = 7) {
  const data = [];
  const today = new Date();
  
  for (let i = days - 1; i >= 0; i--) {
    const date = new Date(today);
    date.setDate(date.getDate() - i);
    date.setHours(0, 0, 0, 0);
    
    const count = tasks.filter(task => {
      const taskDate = new Date(task.completedAt);
      taskDate.setHours(0, 0, 0, 0);
      return taskDate.getTime() === date.getTime();
    }).length;
    
    data.push(count);
  }
  
  return data;
}
```

---

## 📝 Code Standards

### JavaScript Style

```javascript
// Use const/let, not var
const API_URL = 'http://localhost:3000';
let currentUser = null;

// Use arrow functions
const calculateStreak = (tasks) => {
  // ...
};

// Use template literals
const message = `Welcome back, ${user.email}!`;

// Use async/await
async function login(email, password) {
  try {
    const response = await fetch(`${API_URL}/api/auth/login`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email, password })
    });
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('Login error:', error);
    throw error;
  }
}

// Use destructuring
const { email, password } = formData;

// Use spread operator
const newHabit = { ...habit, points: habit.points + 10 };
```

### CSS Style

```css
/* Use semantic class names */
.dashboard-container { }
.habit-card { }
.task-button { }

/* Use CSS variables */
:root {
  --primary-color: #00D4FF;
  --dark-color: #1A1F3A;
}

/* Use flexbox/grid */
.dashboard {
  display: grid;
  grid-template-columns: 250px 1fr 300px;
  gap: 20px;
}

/* Use responsive design */
@media (max-width: 768px) {
  .dashboard {
    grid-template-columns: 1fr;
  }
}
```

### HTML Style

```html
<!-- Use semantic HTML -->
<header>
  <nav>
    <ul>
      <li><a href="#dashboard">Dashboard</a></li>
    </ul>
  </nav>
</header>

<main>
  <section class="dashboard">
    <!-- Content -->
  </section>
</main>

<footer>
  <!-- Footer content -->
</footer>

<!-- Use data attributes -->
<button data-habit-id="123" onclick="selectHabit(this.dataset.habitId)">
  View Habit
</button>

<!-- Use aria labels -->
<button aria-label="Add new habit" onclick="showAddHabitForm()">
  ➕
</button>
```

---

## 🎉 Success Metrics

### User Engagement
- Daily active users
- Habits created per user
- Tasks completed per day
- Average streak length
- AI chat interactions

### Technical Metrics
- API response time
- Database query performance
- Error rate
- Uptime percentage
- User authentication success rate

### Business Metrics
- User retention rate
- Feature usage statistics
- User satisfaction score
- Growth rate

---

## 🔄 Maintenance

### Regular Tasks
- Monitor server logs
- Check database performance
- Update dependencies
- Review security patches
- Backup database
- Monitor API usage (Google AI)

### Updates
- Add new features
- Fix bugs
- Improve performance
- Enhance UI/UX
- Update documentation

---

## 📚 Resources

### Documentation
- README.md - Main guide
- PROJECT_STRUCTURE.md - Structure details
- FOUNDATION.md - This document
- simple-app/README.md - Quick start
- simple-app/CONFIG_GUIDE.txt - Configuration

### External Resources
- [Express.js Docs](https://expressjs.com/)
- [MongoDB Docs](https://docs.mongodb.com/)
- [Chart.js Docs](https://www.chartjs.org/)
- [Google AI Studio](https://makersuite.google.com/)
- [JWT.io](https://jwt.io/)

---

## ✅ Checklist

### Development Setup
- [ ] Node.js installed
- [ ] MongoDB installed
- [ ] Dependencies installed
- [ ] Config.json updated
- [ ] Google AI API key added
- [ ] MongoDB running
- [ ] Backend server running
- [ ] Frontend accessible

### Production Deployment
- [ ] Backend deployed
- [ ] Frontend deployed
- [ ] Database deployed (MongoDB Atlas)
- [ ] Environment variables set
- [ ] CORS configured
- [ ] HTTPS enabled
- [ ] Domain configured
- [ ] Monitoring setup

### Testing
- [ ] Sign up works
- [ ] Login works
- [ ] Create habit works
- [ ] Complete task works
- [ ] Points calculated correctly
- [ ] Streak tracked correctly
- [ ] Chart displays correctly
- [ ] AI chat works
- [ ] Logout works
- [ ] Data persists

---

## 🎯 Next Steps

1. **Review Documentation**
   - Read README.md
   - Read PROJECT_STRUCTURE.md
   - Read this FOUNDATION.md

2. **Setup Development**
   - Install prerequisites
   - Clone/download project
   - Install dependencies
   - Configure settings

3. **Test Locally**
   - Start MongoDB
   - Start backend
   - Open frontend
   - Test all features

4. **Deploy**
   - Deploy backend
   - Deploy frontend
   - Deploy database
   - Test production

5. **Customize**
   - Update branding
   - Modify features
   - Enhance UI
   - Add new features

---

## 🎉 Ready to Build Habits!

The foundation is complete. Everything is organized, documented, and ready to use.

**Start building habits today!** 🔥

---

**Last Updated:** 2026-01-18  
**Version:** v18 (Restructured)  
**Status:** Production Ready ✅
