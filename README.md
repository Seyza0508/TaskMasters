# TaskMasters 🎯

A gamified task management web application that helps you stay productive by earning points, leveling up, and unlocking achievements as you complete your tasks.

![TaskMasters](taskmasters/src/assets/TaskMasterHero.png)

## 👥 Team Members

- **Oluwaseyi Ogunleye**
- **Abdalla Elfaki**
- **Jean Koki**
- **Leon Danquah**

## 🚀 Features

### Task Management

- **Create, Edit, and Delete Tasks** - Full CRUD operations for task management
- **Task Prioritization** - Set tasks as High, Medium, or Low priority
- **Task Categories** - Organize tasks by categories (School, Work, Personal, etc.)
- **Recurring Tasks** - Set up tasks that repeat on specific days
- **Task Completion Tracking** - Mark tasks as complete and track your progress

### Calendar Views

- **Day View** - Focus on today's tasks
- **Week View** - Plan your entire week
- **Month View** - Get a bird's-eye view of your monthly schedule
- **ICS Import** - Import events from calendar files (.ics format)

### Gamification System

- **Points System**

  - High Priority Tasks: **30 points**
  - Medium Priority Tasks: **20 points**
  - Low Priority Tasks: **10 points**
  - Achievement Unlocks: **50+ bonus points**

- **Leveling System**

  - Gain one level for every 100 points earned
  - Unlock new avatars as you level up

- **Achievements** (10 unique achievements to unlock)
  - 🏆 First Task - Complete your first task
  - 🔥 Task Streak - Complete tasks for 7 days in a row
  - 🌅 Early Bird - Complete 5 tasks before 9 AM
  - 🌙 Night Owl - Complete 5 tasks after 10 PM
  - ⭐ Task Master - Complete 50 tasks in total
  - 📅 Perfect Week - Complete all tasks in a week
  - 🛒 Big Spender - Buy 5 avatars
  - ⏰ Time Manager - Complete 10 tasks on time
  - 🧭 Task Explorer - Create tasks in 5 different categories
  - 🏅 Achievement Hunter - Unlock 5 achievements

### Avatar Customization

- **10 Unique Avatars** - Unlock avatars by leveling up
- **Profile Customization** - Choose and display your favorite avatar

### User Authentication

- Secure user registration and login
- Password reset via email
- Protected routes for authenticated users

## 🛠️ Tech Stack

### Frontend

- **React 18** - UI library
- **React Router v7** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Icon library

### Backend

- **PHP** - Server-side scripting
- **MySQL** - Database
- **PDO** - Database abstraction layer
- **PHPMailer** - Email functionality

## 📁 Project Structure

```
TaskMasters/
├── taskmasters/                 # Frontend React application
│   ├── public/                  # Static assets
│   ├── src/
│   │   ├── assets/             # Images and icons
│   │   ├── components/         # React components
│   │   │   ├── Achievements.jsx
│   │   │   ├── AvatarCustomization.jsx
│   │   │   ├── CreateTaskModal.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── DayView.jsx
│   │   │   ├── ICSUploader.jsx
│   │   │   ├── LandingPage.jsx
│   │   │   ├── LoginPage.jsx
│   │   │   ├── MonthView.jsx
│   │   │   ├── Profile.jsx
│   │   │   ├── ProtectedRoute.jsx
│   │   │   ├── RegisterPage.jsx
│   │   │   ├── ResetPasswordPage.jsx
│   │   │   ├── TaskDetailsModal.jsx
│   │   │   └── WeekView.jsx
│   │   ├── utils/
│   │   │   ├── api.js          # API utility functions
│   │   │   └── icsParser.js    # ICS file parser
│   │   ├── config.js           # API configuration
│   │   ├── App.js              # Main app component
│   │   └── index.js            # Entry point
│   ├── package.json
│   ├── tailwind.config.js
│   └── postcss.config.js
│
└── tm-backend/                  # Backend PHP API
    ├── api/
    │   ├── achievements.php    # Achievements endpoints
    │   ├── avatar.php          # Avatar management
    │   ├── dashboard.php       # Dashboard data & task completion
    │   ├── login.php           # User authentication
    │   ├── profile.php         # User profile
    │   ├── register.php        # User registration
    │   ├── request_password_reset.php
    │   ├── reset_password.php
    │   ├── tasks.php           # Task CRUD operations
    │   └── update_profile.php
    ├── config/
    │   └── database.php        # Database configuration
    ├── scripts/
    │   ├── create_password_reset_table.php
    │   ├── import_avatars.php
    │   └── update_achievements.php
    ├── utils/
    │   └── EmailSender.php     # Email utility
    ├── composer.json
    └── credentials.php         # Database credentials (configure this)
```

## ⚙️ Installation

### Prerequisites

- **Node.js** (v16 or higher)
- **PHP** (v7.4 or higher)
- **MySQL** (v5.7 or higher)
- **Composer** (for PHP dependencies)

### Frontend Setup

1. Navigate to the frontend directory:

   ```bash
   cd taskmasters
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Configure the API URL in `src/config.js`:

   ```javascript
   const config = {
     // For local development:
     apiUrl: "http://localhost/tm-backend/api",

     // For production:
     // apiUrl: 'https://your-server.com/tm-backend/api'
   };
   ```

4. Start the development server:

   ```bash
   npm start
   ```

   The app will open at `http://localhost:3000`

### Backend Setup

1. Navigate to the backend directory:

   ```bash
   cd tm-backend
   ```

2. Install PHP dependencies:

   ```bash
   composer install
   ```

3. Create the `credentials.php` file in `tm-backend/config/`:

   ```php
   <?php
   define('DB_HOST', 'localhost');
   define('DB_NAME', 'taskmasters');
   define('DB_USER', 'your_username');
   define('DB_PASS', 'your_password');
   ?>
   ```

4. Set up the MySQL database:

   - Create a database named `taskmasters`
   - Import the required tables (users, tasks, achievements, avatars, etc.)

5. Configure your web server (Apache/Nginx) to serve the `tm-backend` directory

### Database Schema

The application requires the following main tables:

- `users` - User accounts and authentication
- `tasks` - Task data with priority, category, dates, and recurring options
- `achievements` - User achievement progress
- `avatars` - Available avatars and user ownership
- `password_resets` - Password reset tokens

## 🏃 Running the Application

### Development Mode

**Frontend:**

```bash
cd taskmasters
npm start
```

**Backend:**

- Ensure your PHP server is running and pointing to the `tm-backend` directory
- For local development, you can use XAMPP, WAMP, MAMP, or PHP's built-in server:
  ```bash
  cd tm-backend
  php -S localhost:8000
  ```

### Production Build

**Frontend:**

```bash
cd taskmasters
npm run build
```

This creates an optimized production build in the `build` folder.

## 📱 Usage

1. **Register** - Create a new account on the registration page
2. **Login** - Access your dashboard with your credentials
3. **Create Tasks** - Click "Add Task" to create new tasks with priority and category
4. **Complete Tasks** - Mark tasks as complete to earn points
5. **Level Up** - Earn 100 points to level up and unlock new avatars
6. **Unlock Achievements** - Complete specific challenges to unlock achievements
7. **Customize Avatar** - Choose your favorite unlocked avatar in the Avatar Customization page

## 🎨 Screenshots

### Dashboard

The main dashboard displays your current level, achievements, today's schedule, and task checklist.

### Calendar Views

Switch between Day, Week, and Month views to manage your schedule effectively.

### Achievements

Track your progress and unlock achievements by completing various challenges.

## 📄 License

This project was created as part of CSE 442 - Spring 2025 at the University at Buffalo.

## 🔗 Links

- **Repository:** [https://github.com/Seyza0508/TaskMasters](https://github.com/Seyza0508/TaskMasters)

---
