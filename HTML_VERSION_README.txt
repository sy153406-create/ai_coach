AI HABIT COACH - HTML/CSS/JAVASCRIPT VERSION

SINGLE FILE APPLICATION
File: ai-habit-coach.html

HOW TO USE:
1. Open ai-habit-coach.html in any web browser
2. No server required - runs completely in the browser
3. Data stored in browser's localStorage

FEATURES:
✅ User Authentication (Sign Up / Login)
✅ Dashboard with Habits List
✅ Add New Habits
✅ Complete Tasks with Difficulty Levels (Low/Moderate/High)
✅ Task Suggestions for Each Difficulty
✅ Streak Tracking (consecutive days)
✅ Points/Rewards System (10/25/50 points)
✅ Progress Chart (last 7 days)
✅ AI Coach Chat (Google Gemini API)
✅ Automatic AI Feedback after task completion
✅ Achievement Badges Display
✅ Responsive Design (Desktop & Mobile)

DESIGN:
- Primary Color: Bright Cyan Blue (#00D4FF)
- Accent Colors: Coral Pink, Neon Yellow, Lime Green
- Background: Clean White
- Sidebar: Navy Blue (#1A1F3A)
- Rounded corners (12px)
- Modern, clean interface

TECHNOLOGY:
- Pure HTML5
- CSS3 (with animations and gradients)
- Vanilla JavaScript (no frameworks)
- Chart.js (for progress chart - loaded from CDN)
- Google AI API (Gemini 2.0 Flash)
- LocalStorage for data persistence

DATA STORAGE:
All data stored in browser's localStorage:
- users: Array of user accounts
- habits: Array of all habits
- currentUser: Currently logged in user

POINTS SYSTEM:
- Low difficulty: 10 points (5-min session)
- Moderate difficulty: 25 points (15-30 min)
- High difficulty: 50 points (45+ min)

STREAK CALCULATION:
- Tracks consecutive days of task completion
- Resets to 0 if you miss a day
- Displayed on dashboard and habit details

AI COACH:
- Powered by Google Gemini 2.0 Flash API
- Chat interface for questions
- Automatic motivational feedback after completing tasks
- Context-aware responses based on your progress

USAGE INSTRUCTIONS:

1. FIRST TIME:
   - Open ai-habit-coach.html
   - Click "Sign Up"
   - Enter email and password
   - You'll be logged in automatically

2. ADD HABITS:
   - Click "➕ Add New Habit" button
   - Enter habit name (e.g., "Morning Exercise")
   - Click "Create Habit"

3. COMPLETE TASKS:
   - Click on any habit in the list
   - Select difficulty level (Low/Moderate/High)
   - View suggested tasks for that level
   - Write feedback about what you did
   - Click "✅ Complete Task"
   - Earn points and update streak!

4. AI COACH:
   - Type questions in the AI Coach chat box
   - Get motivational messages after completing tasks
   - Ask for advice on building habits

5. TRACK PROGRESS:
   - View progress chart showing tasks completed per day
   - See current streak and total points in sidebar
   - Monitor habit progress percentages

BROWSER COMPATIBILITY:
- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- Mobile browsers: ✅ Responsive design

NO INSTALLATION REQUIRED!
Just open the HTML file in your browser and start building habits!

TOTAL CODE:
- 1 HTML file
- ~1000 lines (HTML + CSS + JavaScript)
- Self-contained and portable
- No dependencies except Chart.js CDN

Perfect for:
- Quick demos
- Learning projects
- Offline use
- Simple deployment (just upload one file!)
