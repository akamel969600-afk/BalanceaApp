# 📦 Publishing BALANCE App to GitHub

## 🚀 Quick Publish (5 Minutes)

### **Step 1: Create .gitignore file**

First, make sure you have a `.gitignore` file to exclude unnecessary files:

```bash
# Create .gitignore
cat > .gitignore << 'EOF'
# Dependencies
node_modules/
.pnp
.pnp.js

# Testing
coverage/

# Production
build/
dist/

# Misc
.DS_Store
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

# Logs
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*
lerna-debug.log*

# Editor directories and files
.vscode/*
!.vscode/extensions.json
.idea
*.suo
*.ntvs*
*.njsproj
*.sln
*.sw?

# Vite
.vite/
EOF
```

### **Step 2: Initialize Git Repository**

```bash
# Navigate to your project folder
cd /path/to/your/balance-app

# Initialize git
git init

# Add all files
git add .

# Make first commit
git commit -m "Initial commit: Complete BALANCE habit tracking app with auth & household management"
```

### **Step 3: Create GitHub Repository**

1. Go to https://github.com/new
2. Repository name: `balance-habit-tracker` (or your choice)
3. Description: "Mobile-first habit tracking app for couples - Track prayers, diet, sport & learning with real-time KPI scoring"
4. Choose **Public** or **Private**
5. **DO NOT** initialize with README, .gitignore, or license (we already have these)
6. Click **"Create repository"**

### **Step 4: Push to GitHub**

GitHub will show you commands. Use these (replace `YOUR-USERNAME` and `YOUR-REPO-NAME`):

```bash
# Add remote
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git

# Push code
git branch -M main
git push -u origin main
```

---

## 🔐 **IMPORTANT: Protect Your Secrets**

### **Create .env.example file**

```bash
cat > .env.example << 'EOF'
# Supabase Configuration
VITE_SUPABASE_URL=your-project-url
VITE_SUPABASE_ANON_KEY=your-anon-key

# Note: Get these from https://app.supabase.com/project/_/settings/api
EOF
```

### **Verify .env is ignored**

Make sure your `.gitignore` includes `.env` so your actual secrets are NOT pushed:

```bash
# Check if .env is ignored
grep -q "^\.env$" .gitignore && echo "✓ .env is ignored" || echo "✗ WARNING: .env is NOT ignored!"
```

---

## 📝 **Create a Great README**

I'll create a professional README for your project:

```bash
cat > README.md << 'EOF'
# 🌟 BALANCE - Habit Tracking App

![Version](https://img.shields.io/badge/version-1.0.0-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![React](https://img.shields.io/badge/React-18-61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6)
![Supabase](https://img.shields.io/badge/Supabase-Cloud-00c896)

A beautiful, modern habit tracking app designed for couples to track daily balance across faith, health, activity, and learning.

## ✨ Features

- 🕌 **Prayer Tracking** - Track all 5 daily prayers with timing and congregation mode
- 🥗 **Diet Monitoring** - Log meals and track diet commitment
- 🏃 **Sport Activity** - Record daily physical activity
- 📚 **Learning Progress** - Track daily learning activities
- 📊 **Real-time KPI** - Live daily score calculation (0-100)
- 👥 **Household Sharing** - Share progress with your partner
- 📈 **Analytics Dashboard** - Weekly and monthly insights
- 🎨 **Beautiful UI** - Modern gradient design with smooth animations
- 🔐 **Secure Authentication** - Email/password login with Supabase
- 🌙 **Dark Mode Ready** - Prepared for light/dark theme switching

## 🚀 Tech Stack

- **Frontend**: React 18 + TypeScript
- **Styling**: Tailwind CSS v4
- **Routing**: React Router v7
- **Backend**: Supabase (Auth + Database + Edge Functions)
- **Animations**: Motion (Framer Motion)
- **Charts**: Recharts
- **Icons**: Lucide React
- **UI Components**: Shadcn/ui

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR-USERNAME/balance-habit-tracker.git
   cd balance-habit-tracker
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   pnpm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env` with your Supabase credentials:
   ```env
   VITE_SUPABASE_URL=your-project-url
   VITE_SUPABASE_ANON_KEY=your-anon-key
   ```

4. **Set up Supabase database**
   - Follow instructions in `SETUP_INSTRUCTIONS.md`
   - Run the SQL migration from Step 1
   - Disable email confirmation for testing

5. **Start development server**
   ```bash
   npm run dev
   ```

6. **Open in browser**
   ```
   http://localhost:5173
   ```

## 📖 Documentation

- [Setup Instructions](./SETUP_INSTRUCTIONS.md) - Complete setup guide
- [Quick Start](./QUICK_START.md) - Get started in 3 steps
- [Architecture](./ARCHITECTURE.md) - Technical architecture
- [Database Schema](./DATABASE_SCHEMA.md) - Full database documentation

## 🎯 Scoring System

The app calculates a daily KPI score (0-100) based on:

- **Prayer**: 50% (5 daily prayers with timing/congregation bonuses)
- **Diet**: 20% (diet commitment)
- **Sport**: 20% (daily physical activity)
- **Learning**: 10% (daily learning activity)

## 🔐 Security

- Row Level Security (RLS) on all database tables
- Secure authentication with Supabase Auth
- API endpoints require authentication tokens
- Users can only access their own data and household members' data

## 🏗️ Project Structure

```
/src
├── /app
│   ├── /pages          # All page components
│   ├── /components     # Reusable components
│   ├── /context        # React contexts (Auth, Data)
│   └── routes.ts       # Route configuration
├── /lib                # Utilities (Supabase client)
└── /styles             # Global styles and themes

/supabase
└── /functions/server   # Edge functions (API)
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- Design inspired by modern mobile-first applications
- Built with Figma Make
- Powered by Supabase

## 📧 Contact

For questions or support, please open an issue on GitHub.

---

**Made with ❤️ for balanced living**
EOF
```

---

## 🎨 **Optional: Add GitHub Actions (CI/CD)**

Create automated testing/deployment:

```bash
mkdir -p .github/workflows
cat > .github/workflows/ci.yml << 'EOF'
name: CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        
    - name: Install dependencies
      run: npm install
      
    - name: Build
      run: npm run build
      
    - name: Run tests (if any)
      run: npm test --if-present
EOF
```

---

## 📋 **Complete Command Sequence**

Copy and paste these commands (update YOUR-USERNAME and YOUR-REPO-NAME):

```bash
# 1. Initialize Git
git init
git add .
git commit -m "Initial commit: Complete BALANCE habit tracking app"

# 2. Add remote (UPDATE THESE!)
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git

# 3. Push to GitHub
git branch -M main
git push -u origin main
```

---

## ✅ **Verification Checklist**

After pushing, verify on GitHub:

- [ ] Code is visible in repository
- [ ] README.md displays properly
- [ ] `.env` file is NOT in the repository (check!)
- [ ] All documentation files are present
- [ ] Repository has a good description
- [ ] Optional: Add topics/tags (react, typescript, supabase, habit-tracker)

---

## 🏷️ **Recommended GitHub Topics/Tags**

Add these to your repository for better discoverability:

- `react`
- `typescript`
- `supabase`
- `habit-tracker`
- `tailwindcss`
- `mobile-first`
- `react-router`
- `recharts`
- `authentication`
- `couple-app`

---

## 🎉 **You're Done!**

Your code is now on GitHub and ready to share with the world!

### **Next Steps:**

1. ⭐ Star your own repo (why not!)
2. 📱 Add screenshots to README
3. 🚀 Set up Vercel/Netlify deployment
4. 📢 Share with the community

---

**Need help?** Check the [GitHub Docs](https://docs.github.com/en/get-started)
