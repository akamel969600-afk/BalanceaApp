# BALANCE App - Technical Architecture

## 🏗️ System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                         FRONTEND                             │
│                    (React + TypeScript)                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Welcome    │→ │  Login/      │→ │  Household   │     │
│  │   Screen     │  │  Signup      │  │   Setup      │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│                                              ↓               │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              PROTECTED APP ROUTES                     │  │
│  ├──────────────────────────────────────────────────────┤  │
│  │  Home │ Prayers │ Food │ Sport │ Learning │ Summary │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                              │
└──────────────────┬───────────────────────────────┬─────────┘
                   │                               │
                   ↓                               ↓
         ┌─────────────────┐           ┌──────────────────┐
         │  AuthContext    │           │   DataContext    │
         │  (User State)   │           │  (App Data)      │
         └────────┬────────┘           └────────┬─────────┘
                  │                             │
                  ↓                             ↓
         ┌─────────────────────────────────────────────────┐
         │          SUPABASE CLIENT (SDK)                  │
         │         (@supabase/supabase-js)                 │
         └────────┬────────────────────────────┬───────────┘
                  │                            │
                  ↓                            ↓
    ┌─────────────────────┐      ┌────────────────────────┐
    │   SUPABASE AUTH     │      │   EDGE FUNCTIONS       │
    │   (Built-in)        │      │   (Hono Server)        │
    └─────────────────────┘      └──────────┬─────────────┘
                                             │
                                             ↓
                              ┌──────────────────────────────┐
                              │   POSTGRESQL DATABASE         │
                              │   (Row Level Security)        │
                              ├──────────────────────────────┤
                              │  • users                     │
                              │  • households                │
                              │  • household_members         │
                              │  • daily_logs                │
                              └──────────────────────────────┘
```

---

## 📊 Data Flow

### **1. Authentication Flow**

```
User Opens App
    ↓
SplashScreen checks auth state
    ↓
┌─────────────────┬─────────────────┐
│   Logged In?    │   Not Logged    │
│                 │      In         │
├─────────────────┼─────────────────┤
│ Has Household?  │  WelcomePage    │
│  Yes → /app     │  Login/Signup   │
│  No → /household│                 │
└─────────────────┴─────────────────┘
```

### **2. Household Creation Flow**

```
User logs in
    ↓
HouseholdSetupPage
    ↓
Choose: Create or Join
    ↓
┌──────────────────────────┬─────────────────────────┐
│      CREATE              │        JOIN             │
├──────────────────────────┼─────────────────────────┤
│ Enter household name     │ Enter invite code       │
│        ↓                 │        ↓                │
│ Server generates code    │ Server finds household  │
│        ↓                 │        ↓                │
│ Show code to user        │ Add user as member      │
│        ↓                 │        ↓                │
│ User shares with partner │ Redirect to /app        │
└──────────────────────────┴─────────────────────────┘
```

### **3. Daily Tracking Flow**

```
User opens tracking page (Prayers/Food/Sport/Learning)
    ↓
Modify data (e.g., mark prayer as prayed)
    ↓
DataContext updates local state
    ↓
Auto-calculate scores
    ↓
[Future] Save to Supabase via API
    ↓
KPI ring updates in real-time
    ↓
Analytics charts update
```

---

## 🔐 Security Architecture

### **Row Level Security (RLS) Policies**

```sql
-- Users can only see their own profile
users: WHERE auth.uid() = id

-- Users can only see their household
households: WHERE id IN (SELECT household_id FROM users WHERE id = auth.uid())

-- Users can only see household members' data
daily_logs: WHERE household_id IN (SELECT household_id FROM users WHERE id = auth.uid())
```

### **API Authentication**

```
Client Request
    ↓
Include: Authorization: Bearer {access_token}
    ↓
Server verifies with supabase.auth.getUser(token)
    ↓
If valid → Process request
If invalid → 401 Unauthorized
```

---

## 📁 File Structure

```
/src
├── /app
│   ├── App.tsx                    # Root component with providers
│   ├── /context
│   │   ├── AuthContext.tsx        # Authentication state
│   │   └── DataContext.tsx        # App data state
│   ├── /pages
│   │   ├── WelcomePage.tsx       # Landing
│   │   ├── LoginPage.tsx         # Login
│   │   ├── SignupPage.tsx        # Sign up
│   │   ├── HouseholdSetupPage.tsx # Household
│   │   ├── HomePage.tsx          # Dashboard
│   │   ├── PrayersPage.tsx       # Prayer tracking
│   │   ├── FoodPage.tsx          # Food tracking
│   │   ├── SportPage.tsx         # Sport tracking
│   │   ├── LearningPage.tsx      # Learning tracking
│   │   ├── DailySummaryPage.tsx  # Summary
│   │   ├── AnalyticsPage.tsx     # Charts
│   │   └── SettingsPage.tsx      # Settings
│   ├── /components
│   │   ├── SplashScreen.tsx      # Initial loader
│   │   ├── RootLayout.tsx        # App shell
│   │   ├── BottomNav.tsx         # Navigation
│   │   ├── KPIRing.tsx          # Animated ring
│   │   └── /ui                   # Shadcn components
│   └── routes.ts                 # React Router config
├── /lib
│   └── supabase.ts               # Supabase client
└── /styles
    ├── index.css                 # Global styles
    ├── theme.css                 # Theme variables
    └── fonts.css                 # Font imports

/supabase
└── /functions
    └── /server
        ├── index.tsx             # API endpoints
        └── kv_store.tsx          # KV utilities

/
├── DATABASE_SCHEMA.md            # Full database docs
├── SUPABASE_SETUP_GUIDE.md       # Setup instructions
├── SETUP_INSTRUCTIONS.md         # Quick setup
├── QUICK_START.md                # Fast start guide
└── ARCHITECTURE.md               # This file
```

---

## 🔄 State Management

### **AuthContext**
```typescript
{
  user: User | null,              // Supabase auth user
  profile: UserProfile | null,    // Database profile
  session: Session | null,        // Auth session
  loading: boolean,               // Loading state
  signUp: (email, password, name) => Promise,
  signIn: (email, password) => Promise,
  signOut: () => Promise,
  updateProfile: (updates) => Promise
}
```

### **DataContext**
```typescript
{
  householdData: HouseholdData,   // All household data
  currentView: 'me' | 'partner' | 'household',
  setCurrentView: (view) => void,
  updatePrayers: (prayers) => void,
  updateDiet: (committed) => void,
  updateSport: (did) => void,
  updateLearning: (did, note) => void,
  getCurrentDayData: () => DayData
}
```

---

## 🎯 Scoring Algorithm

```typescript
// Prayer Score (0-100)
Prayer Score = (Sum of all 5 prayers) / 5 * 100

Each Prayer:
  Missed = 0
  Prayed Late Alone = 0.60
  Prayed On Time Alone = 0.80
  Prayed Late Jamaah = 0.75
  Prayed On Time Jamaah = 1.00

// Final KPI (0-100)
Daily KPI = 
  (Prayer Score × 0.50) +
  (Food Score × 0.20) +
  (Sport Score × 0.20) +
  (Learning Score × 0.10)

Where:
  Food Score = dietCommitted ? 100 : 0
  Sport Score = didSport ? 100 : 0
  Learning Score = learnedToday ? 100 : 0
```

---

## 📡 API Endpoints

| Endpoint | Method | Auth | Purpose |
|----------|--------|------|---------|
| `/auth/signup` | POST | No | Create account |
| `/household/create` | POST | Yes | Create household |
| `/household/join` | POST | Yes | Join household |
| `/daily-log` | POST | Yes | Save daily log |
| `/daily-logs` | GET | Yes | Fetch logs |

**Base URL**: `https://{projectId}.supabase.co/functions/v1/make-server-1e116399/`

---

## 🚀 Performance Optimizations

1. **Lazy Loading**: Routes are code-split
2. **Memoization**: Components use React.memo where appropriate
3. **Debouncing**: Input changes are debounced
4. **Optimistic Updates**: UI updates immediately, syncs in background
5. **Local Caching**: Auth state and data cached in localStorage

---

## 🔮 Future Enhancements

1. **Real-time Sync**: Use Supabase Realtime channels
2. **Offline Mode**: Service worker + IndexedDB
3. **Push Notifications**: Daily reminders at 10 PM
4. **Analytics Dashboard**: Advanced charts and insights
5. **Social Features**: Share achievements
6. **Gamification**: Badges, streaks, challenges
7. **Multi-language**: Full RTL support for Arabic
8. **Dark Mode**: Toggle between light/dark themes

---

## 📊 Database Schema Diagram

```
┌─────────────┐
│  auth.users │ (Supabase managed)
└──────┬──────┘
       │ 1:1
       ↓
┌─────────────┐      ┌──────────────┐
│    users    │─────→│  households  │
│             │ N:1  │              │
└──────┬──────┘      └───────┬──────┘
       │                     │
       │ N:M                 │
       ↓                     ↓
┌──────────────────┐  ┌──────────────┐
│ household_members│  │ daily_logs   │
└──────────────────┘  └──────────────┘
```

**Relationships:**
- User → Household (Many-to-One via household_id)
- User → Daily Logs (One-to-Many)
- Household → Daily Logs (One-to-Many)
- Household ← → Users (Many-to-Many via household_members)

---

**🎉 This is your complete technical reference!**
