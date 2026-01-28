# ⚡ BALANCE App - Quick Start

## 🚀 **Get Started in 3 Steps**

### **Step 1: Run SQL Setup** (2 minutes)

1. Open your Supabase Dashboard → **SQL Editor**
2. Copy/paste the SQL from `SETUP_INSTRUCTIONS.md` (Step 1)
3. Click **Run**

### **Step 2: Disable Email Confirmation** (30 seconds)

1. Go to **Authentication** → **Providers** → **Email**
2. **Uncheck** "Confirm email"
3. Save

### **Step 3: Test Your App** (5 minutes)

1. **Sign Up**: Create an account
2. **Log In**: Sign in with your credentials  
3. **Create Household**: Get your invite code
4. **Share Code**: Give it to your partner
5. **Start Tracking**: Log your daily habits!

---

## 📱 **User Journey**

```
Splash Screen (2s)
  ↓
Welcome Page
  ↓
Login/Signup
  ↓
Household Setup
  ↓
Main App Dashboard
  ↓
Track: Prayers | Food | Sport | Learning
  ↓
Daily Summary → Analytics
```

---

## 🔑 **Important Files**

| File | Purpose |
|------|---------|
| `/src/app/context/AuthContext.tsx` | Authentication state |
| `/src/lib/supabase.ts` | Supabase client config |
| `/supabase/functions/server/index.tsx` | Backend API endpoints |
| `/src/app/pages/WelcomePage.tsx` | Landing page |
| `/src/app/pages/LoginPage.tsx` | Login screen |
| `/src/app/pages/SignupPage.tsx` | Sign up screen |
| `/src/app/pages/HouseholdSetupPage.tsx` | Household creation/join |

---

## 🎨 **Design System**

- **Primary Gradient**: `#1FA37C` → `#27C3B2`
- **Success**: `#22C55E`
- **Warning**: `#F59E0B`
- **Error**: `#EF4444`
- **Font**: Inter / Poppins (English), IBM Plex Arabic (Arabic)
- **Rounded Cards**: 2xl, 3xl border radius
- **Shadows**: Soft, modern

---

## 🏗️ **Architecture**

```
Frontend (React + Tailwind)
    ↓
Authentication (Supabase Auth)
    ↓
Server (Supabase Edge Functions)
    ↓
Database (PostgreSQL + RLS)
```

---

## 🧪 **Testing Checklist**

- [ ] Can sign up with new account
- [ ] Can log in with credentials
- [ ] Can create household
- [ ] Can see invite code
- [ ] Partner can join with code
- [ ] Can track prayers
- [ ] Can track food
- [ ] Can track sport
- [ ] Can track learning
- [ ] KPI updates in real-time
- [ ] Can see daily summary
- [ ] Can view analytics
- [ ] Can switch between Me/Partner/Household views

---

## 💡 **Pro Tips**

1. **Invite Code Format**: Always 6 uppercase chars (e.g., `ABC123`)
2. **Skip Household**: Click "Skip for now" to test solo
3. **Logout**: Go to Settings → Logout
4. **Reset**: Delete account in Supabase Auth dashboard

---

## 🐛 **Troubleshooting**

**"User already registered"**
→ Check if email confirmation is disabled

**"Unauthorized" errors**
→ Make sure you're logged in

**"Invalid invite code"**
→ Code must be exactly 6 characters, uppercase

**Can't see partner's data**
→ Make sure you're both in the same household

---

## 📞 **Need Help?**

Check these files:
- `DATABASE_SCHEMA.md` - Full database documentation
- `SUPABASE_SETUP_GUIDE.md` - Detailed setup guide
- `SETUP_INSTRUCTIONS.md` - Complete instructions

---

**🎉 You're all set! Enjoy using BALANCE!** 🚀
