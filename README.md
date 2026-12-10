# 🚀 CodeTrack — Track Your Coding Journey

**CodeTrack** is a competitive programming tracker that helps you organize your coding practice, track your progress, and stay consistent.

If you practise on platforms like Codeforces and LeetCode, CodeTrack gives you one place to explore problems, connect your public coding profiles, and monitor your daily coding activity.

## ✨ Features

- 📊 **Personal Dashboard** — View your coding activity and progress in one place.
- 🔍 **Codeforces Problem Explorer** — Explore problems, search by topic, and filter by solving status.
- 🔗 **Connect Coding Profiles** — Link your public Codeforces and LeetCode profiles.
- 🔥 **Daily Streak Tracking** — Track your coding activity across supported platforms.
- 🔐 **Google Sign-In** — Sign in securely to access your personal dashboard.
- 👤 **Individual Accounts** — Keep your dashboard and saved information associated with your account.
- 📝 **Problem Management** — Organize your practice problems and track your solving progress.

## 💡 Why CodeTrack?

When practising competitive programming, it can be difficult to remember which problems you have attempted, which ones you have solved, and what you need to revise.

CodeTrack aims to make this easier by bringing your coding activity and problem-tracking tools into one workspace.

**The goal is simple: practise consistently, understand your progress, and keep improving.**

## 🛠️ Built With

| Technology | What it does |
|---|---|
| React | Builds the user interface |
| JavaScript | Handles application logic and interactions |
| HTML & CSS | Structure and style the application |
| Vite | Runs the frontend during development and builds it for deployment |
| Node.js | Runs JavaScript on the backend |
| Express.js | Handles API requests |
| MongoDB | Stores user and application data |
| Mongoose | Helps the backend work with MongoDB |
| Google OAuth 2.0 | Enables Google sign-in |

## ⚙️ How It Works

CodeTrack has two main parts:

**1. Frontend**

This is the part you see and interact with. It displays your dashboard, problem explorer, profile information, and activity statistics.

**2. Backend**

This handles requests from the frontend, manages authentication, communicates with the database, and retrieves coding activity from supported platform endpoints.

The frontend and backend communicate through APIs, allowing the application to retrieve data and update the dashboard.

## 🏁 Getting Started

Want to run CodeTrack on your computer? Follow these steps.

### Prerequisites

Before you begin, make sure you have:

- [Node.js](https://nodejs.org/) version 20 or later
- npm version 10 or later
- A MongoDB database, either locally or through [MongoDB Atlas](https://www.mongodb.com/atlas)
- Google OAuth credentials from the [Google Cloud Console](https://console.cloud.google.com/)

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/codetrack-monorepo.git
cd codetrack-monorepo
```

Replace `YOUR_USERNAME` with the GitHub account or organization that owns the repository.

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the root directory by copying `.env.example`.

Add your MongoDB connection string, Google OAuth credentials, and a secure JWT secret. Follow the setup instructions in the repository if you need help configuring them.

**Important:** Never upload your `.env` file or private credentials to GitHub.

### 4. Start the application

From the repository root, run:

```bash
npm run dev
```

Open the frontend URL shown in the terminal, usually:

`http://localhost:5173`

For Google sign-in to work, MongoDB and the required OAuth settings must be configured correctly.

## 📁 Project Structure

```text
codetrack/
├── apps/
│   ├── web/          # React frontend
│   └── api/          # Express backend
├── packages/
│   └── shared/       # Shared application code
├── docs/             # Project documentation
├── .env.example      # Environment variable template
└── package.json      # Project scripts and dependencies
```

## 🔒 Privacy and Security

- Google is used to authenticate CodeTrack users.
- Codeforces and LeetCode are connected through public profile information, not their login passwords.
- Private credentials belong in environment variables, not source code.
- Account-specific data should only be accessible to the authenticated user through protected backend endpoints.

## 🚧 Future Improvements

Some areas that could make CodeTrack even better include:

- More detailed topic-wise progress analytics
- Better revision reminders and practice planning
- Exporting practice history
- Automated tests for important features
- Improved handling of external API failures and incomplete submission history
- Additional performance and accessibility improvements

## 🎯 Who Is CodeTrack For?

CodeTrack is designed for students, competitive programmers, and developers who want a more organized way to manage coding practice and build consistent problem-solving habits.

## 👨‍💻 Author

**Avinash Madde**

- GitHub: [avinashnaidu1807-spec](https://github.com/avinashnaidu1807-spec)
- LinkedIn: [Madde Avinash](https://linkedin.com/in/madde-avinash-470431268)

---

⭐ If you find CodeTrack useful, consider giving the repository a star!

**CodeTrack — Practice with purpose. Improve every day.**
