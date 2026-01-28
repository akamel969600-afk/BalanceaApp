# BALANCE App - Cloud Database Schema & Backend Design

## Overview
This document defines the complete backend architecture for the BALANCE habit tracking app, including database schema, authentication flow, security rules, and API patterns.

## Technology Stack
- **Authentication**: Supabase Auth (Email/Password, OAuth providers)
- **Database**: Supabase PostgreSQL
- **Real-time Sync**: Supabase Realtime subscriptions
- **Storage**: Local storage for offline support + cloud sync

## Authentication Flow

### 1. User Registration
```
POST /auth/signup
Body: { email, password, name }
→ Creates user in auth.users
→ Creates profile in public.users
→ Returns: { user, session }
```

### 2. User Login
```
POST /auth/login
Body: { email, password }
→ Validates credentials
→ Returns: { user, session }
```

### 3. Password Reset
```
POST /auth/reset-password
Body: { email }
→ Sends reset email
→ User clicks link → enters new password
```

### 4. OAuth (Google/Apple)
```
POST /auth/oauth
Provider: google | apple
→ Redirects to provider
→ Returns with session
```

## Database Schema (PostgreSQL)

### Table: `users` (extends Supabase auth.users)
```sql
CREATE TABLE public.users (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  email TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  avatar_url TEXT,
  household_id UUID REFERENCES households(id),
  household_role TEXT CHECK (household_role IN ('owner', 'member')),
  reminder_time TEXT DEFAULT '22:00',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_users_household ON users(household_id);
CREATE INDEX idx_users_email ON users(email);
```

### Table: `households`
```sql
CREATE TABLE public.households (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  household_name TEXT,
  invite_code TEXT UNIQUE NOT NULL,
  created_by_user_id UUID REFERENCES users(id) NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_households_invite_code ON households(invite_code);
CREATE UNIQUE INDEX idx_households_invite_code_unique ON households(invite_code);

-- Function to generate short invite code
CREATE OR REPLACE FUNCTION generate_invite_code()
RETURNS TEXT AS $$
DECLARE
  chars TEXT := 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
  result TEXT := '';
  i INTEGER;
BEGIN
  FOR i IN 1..6 LOOP
    result := result || substr(chars, floor(random() * length(chars) + 1)::integer, 1);
  END LOOP;
  RETURN result;
END;
$$ LANGUAGE plpgsql;
```

### Table: `household_members`
```sql
CREATE TABLE public.household_members (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  household_id UUID REFERENCES households(id) ON DELETE CASCADE NOT NULL,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE NOT NULL,
  role TEXT CHECK (role IN ('owner', 'member')) NOT NULL,
  joined_at TIMESTAMPTZ DEFAULT NOW(),
  
  UNIQUE(household_id, user_id)
);

-- Indexes
CREATE INDEX idx_household_members_household ON household_members(household_id);
CREATE INDEX idx_household_members_user ON household_members(user_id);
```

### Table: `daily_logs`
```sql
CREATE TABLE public.daily_logs (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE NOT NULL,
  household_id UUID REFERENCES households(id) ON DELETE CASCADE NOT NULL,
  date DATE NOT NULL,
  
  -- Prayers data (JSONB for flexibility)
  prayers JSONB DEFAULT '{
    "fajr": {"status": "missed", "timing": null, "mode": null},
    "dhuhr": {"status": "missed", "timing": null, "mode": null},
    "asr": {"status": "missed", "timing": null, "mode": null},
    "maghrib": {"status": "missed", "timing": null, "mode": null},
    "isha": {"status": "missed", "timing": null, "mode": null}
  }'::jsonb,
  
  -- Food data
  food JSONB DEFAULT '{
    "breakfast_text": "",
    "lunch_text": "",
    "dinner_text": "",
    "diet_committed": false
  }'::jsonb,
  
  -- Sport data
  sport JSONB DEFAULT '{
    "did_sport": false
  }'::jsonb,
  
  -- Learning data
  learning JSONB DEFAULT '{
    "learned_today": false,
    "learned_what_text": ""
  }'::jsonb,
  
  -- Computed scores
  computed JSONB DEFAULT '{
    "prayer_score": 0,
    "food_score": 0,
    "sport_score": 0,
    "learning_score": 0,
    "daily_kpi": 0
  }'::jsonb,
  
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  
  UNIQUE(user_id, date)
);

-- Indexes for efficient queries
CREATE INDEX idx_daily_logs_user_date ON daily_logs(user_id, date DESC);
CREATE INDEX idx_daily_logs_household_date ON daily_logs(household_id, date DESC);
CREATE INDEX idx_daily_logs_date ON daily_logs(date DESC);
```

### Table: `streaks`
```sql
CREATE TABLE public.streaks (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE NOT NULL,
  category TEXT CHECK (category IN ('prayer', 'diet', 'sport', 'learning')) NOT NULL,
  current_streak INTEGER DEFAULT 0,
  longest_streak INTEGER DEFAULT 0,
  last_updated_date DATE,
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  
  UNIQUE(user_id, category)
);

CREATE INDEX idx_streaks_user ON streaks(user_id);
```

## Row-Level Security (RLS) Policies

### Users Table
```sql
-- Enable RLS
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

-- Users can read their own profile
CREATE POLICY "Users can view own profile"
  ON users FOR SELECT
  USING (auth.uid() = id);

-- Users can update their own profile
CREATE POLICY "Users can update own profile"
  ON users FOR UPDATE
  USING (auth.uid() = id);

-- Users can view household members
CREATE POLICY "Users can view household members"
  ON users FOR SELECT
  USING (
    household_id IN (
      SELECT household_id FROM users WHERE id = auth.uid()
    )
  );
```

### Households Table
```sql
ALTER TABLE households ENABLE ROW LEVEL SECURITY;

-- Users can read households they belong to
CREATE POLICY "Users can view own household"
  ON households FOR SELECT
  USING (
    id IN (
      SELECT household_id FROM users WHERE id = auth.uid()
    )
  );

-- Users can create households
CREATE POLICY "Users can create household"
  ON households FOR INSERT
  WITH CHECK (created_by_user_id = auth.uid());

-- Owners can update their household
CREATE POLICY "Owners can update household"
  ON households FOR UPDATE
  USING (
    created_by_user_id = auth.uid()
  );
```

### Daily Logs Table
```sql
ALTER TABLE daily_logs ENABLE ROW LEVEL SECURITY;

-- Users can view their own logs
CREATE POLICY "Users can view own logs"
  ON daily_logs FOR SELECT
  USING (user_id = auth.uid());

-- Users can view household members' logs
CREATE POLICY "Users can view household logs"
  ON daily_logs FOR SELECT
  USING (
    household_id IN (
      SELECT household_id FROM users WHERE id = auth.uid()
    )
  );

-- Users can insert their own logs
CREATE POLICY "Users can create own logs"
  ON daily_logs FOR INSERT
  WITH CHECK (user_id = auth.uid());

-- Users can update their own logs
CREATE POLICY "Users can update own logs"
  ON daily_logs FOR UPDATE
  USING (user_id = auth.uid());

-- Users can delete their own logs
CREATE POLICY "Users can delete own logs"
  ON daily_logs FOR DELETE
  USING (user_id = auth.uid());
```

### Streaks Table
```sql
ALTER TABLE streaks ENABLE ROW LEVEL SECURITY;

-- Users can view their own streaks
CREATE POLICY "Users can view own streaks"
  ON streaks FOR SELECT
  USING (user_id = auth.uid());

-- Users can manage their own streaks
CREATE POLICY "Users can manage own streaks"
  ON streaks FOR ALL
  USING (user_id = auth.uid());
```

## Database Functions

### Calculate Daily KPI
```sql
CREATE OR REPLACE FUNCTION calculate_daily_kpi(log_data daily_logs)
RETURNS NUMERIC AS $$
DECLARE
  prayer_score NUMERIC := 0;
  food_score NUMERIC := 0;
  sport_score NUMERIC := 0;
  learning_score NUMERIC := 0;
  total_kpi NUMERIC;
BEGIN
  -- Prayer score calculation
  prayer_score := calculate_prayer_score(log_data.prayers);
  
  -- Food score
  IF (log_data.food->>'diet_committed')::boolean THEN
    food_score := 100;
  END IF;
  
  -- Sport score
  IF (log_data.sport->>'did_sport')::boolean THEN
    sport_score := 100;
  END IF;
  
  -- Learning score
  IF (log_data.learning->>'learned_today')::boolean THEN
    learning_score := 100;
  END IF;
  
  -- Total KPI with weights
  total_kpi := (prayer_score * 0.50) + 
               (food_score * 0.20) + 
               (sport_score * 0.20) + 
               (learning_score * 0.10);
  
  RETURN ROUND(total_kpi, 2);
END;
$$ LANGUAGE plpgsql;
```

### Calculate Prayer Score
```sql
CREATE OR REPLACE FUNCTION calculate_prayer_score(prayers_data JSONB)
RETURNS NUMERIC AS $$
DECLARE
  prayer_names TEXT[] := ARRAY['fajr', 'dhuhr', 'asr', 'maghrib', 'isha'];
  prayer_name TEXT;
  total_score NUMERIC := 0;
  prayer_score NUMERIC;
  prayer_status TEXT;
  prayer_timing TEXT;
  prayer_mode TEXT;
BEGIN
  FOREACH prayer_name IN ARRAY prayer_names
  LOOP
    prayer_status := prayers_data->prayer_name->>'status';
    prayer_timing := prayers_data->prayer_name->>'timing';
    prayer_mode := prayers_data->prayer_name->>'mode';
    
    IF prayer_status = 'prayed' THEN
      IF prayer_timing = 'ontime' AND prayer_mode = 'jamaah' THEN
        prayer_score := 1.00;
      ELSIF prayer_timing = 'ontime' AND prayer_mode = 'alone' THEN
        prayer_score := 0.80;
      ELSIF prayer_timing = 'late' AND prayer_mode = 'jamaah' THEN
        prayer_score := 0.75;
      ELSIF prayer_timing = 'late' AND prayer_mode = 'alone' THEN
        prayer_score := 0.60;
      ELSE
        prayer_score := 0;
      END IF;
    ELSE
      prayer_score := 0;
    END IF;
    
    total_score := total_score + prayer_score;
  END LOOP;
  
  RETURN (total_score / 5.0) * 100;
END;
$$ LANGUAGE plpgsql;
```

### Update Streaks Trigger
```sql
CREATE OR REPLACE FUNCTION update_streaks()
RETURNS TRIGGER AS $$
BEGIN
  -- Update prayer streak
  IF check_prayer_complete(NEW.prayers) THEN
    UPDATE streaks
    SET current_streak = current_streak + 1,
        longest_streak = GREATEST(longest_streak, current_streak + 1),
        last_updated_date = NEW.date
    WHERE user_id = NEW.user_id AND category = 'prayer';
  ELSE
    UPDATE streaks
    SET current_streak = 0,
        last_updated_date = NEW.date
    WHERE user_id = NEW.user_id AND category = 'prayer';
  END IF;
  
  -- Similar logic for diet, sport, learning...
  
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_streaks_trigger
  AFTER INSERT OR UPDATE ON daily_logs
  FOR EACH ROW
  EXECUTE FUNCTION update_streaks();
```

## API Patterns

### Household Operations

#### Create Household
```typescript
async function createHousehold(userId: string, householdName?: string) {
  const inviteCode = generateInviteCode(); // 6-char code
  
  const { data: household } = await supabase
    .from('households')
    .insert({
      household_name: householdName,
      invite_code: inviteCode,
      created_by_user_id: userId
    })
    .select()
    .single();
  
  // Add creator as owner
  await supabase.from('household_members').insert({
    household_id: household.id,
    user_id: userId,
    role: 'owner'
  });
  
  // Update user's household_id
  await supabase.from('users').update({
    household_id: household.id,
    household_role: 'owner'
  }).eq('id', userId);
  
  return household;
}
```

#### Join Household
```typescript
async function joinHousehold(userId: string, inviteCode: string) {
  // Find household by invite code
  const { data: household } = await supabase
    .from('households')
    .select('*')
    .eq('invite_code', inviteCode.toUpperCase())
    .single();
  
  if (!household) throw new Error('Invalid invite code');
  
  // Add user as member
  await supabase.from('household_members').insert({
    household_id: household.id,
    user_id: userId,
    role: 'member'
  });
  
  // Update user's household_id
  await supabase.from('users').update({
    household_id: household.id,
    household_role: 'member'
  }).eq('id', userId);
  
  return household;
}
```

### Daily Log Operations

#### Save/Update Daily Log
```typescript
async function saveDailyLog(userId: string, date: string, logData: DailyLogData) {
  const { data: user } = await supabase
    .from('users')
    .select('household_id')
    .eq('id', userId)
    .single();
  
  // Calculate scores
  const computed = {
    prayer_score: calculatePrayerScore(logData.prayers),
    food_score: logData.food.diet_committed ? 100 : 0,
    sport_score: logData.sport.did_sport ? 100 : 0,
    learning_score: logData.learning.learned_today ? 100 : 0,
    daily_kpi: 0 // Will be calculated
  };
  
  computed.daily_kpi = 
    computed.prayer_score * 0.50 +
    computed.food_score * 0.20 +
    computed.sport_score * 0.20 +
    computed.learning_score * 0.10;
  
  // Upsert (insert or update if exists)
  const { data } = await supabase
    .from('daily_logs')
    .upsert({
      user_id: userId,
      household_id: user.household_id,
      date: date,
      prayers: logData.prayers,
      food: logData.food,
      sport: logData.sport,
      learning: logData.learning,
      computed: computed,
      updated_at: new Date().toISOString()
    })
    .select()
    .single();
  
  return data;
}
```

#### Get User's Logs (with date range)
```typescript
async function getUserLogs(userId: string, startDate: string, endDate: string) {
  const { data } = await supabase
    .from('daily_logs')
    .select('*')
    .eq('user_id', userId)
    .gte('date', startDate)
    .lte('date', endDate)
    .order('date', { ascending: false });
  
  return data;
}
```

#### Get Household Logs
```typescript
async function getHouseholdLogs(householdId: string, startDate: string, endDate: string) {
  const { data } = await supabase
    .from('daily_logs')
    .select(`
      *,
      users (
        name,
        avatar_url
      )
    `)
    .eq('household_id', householdId)
    .gte('date', startDate)
    .lte('date', endDate)
    .order('date', { ascending: false });
  
  return data;
}
```

## Real-time Subscriptions

### Subscribe to Daily Logs Changes
```typescript
const subscription = supabase
  .channel('daily_logs_changes')
  .on(
    'postgres_changes',
    {
      event: '*',
      schema: 'public',
      table: 'daily_logs',
      filter: `household_id=eq.${householdId}`
    },
    (payload) => {
      console.log('Daily log changed:', payload);
      // Update UI with new data
    }
  )
  .subscribe();
```

## Offline Support Strategy

1. **Local Storage Cache**
   - Store recent logs in localStorage
   - Queue pending changes when offline
   
2. **Sync on Reconnect**
   - Detect online/offline status
   - Sync queued changes when back online
   - Resolve conflicts (last write wins or merge)

3. **Optimistic Updates**
   - Update UI immediately
   - Sync to cloud in background
   - Rollback on error

## Security Considerations

1. **Authentication Required**
   - All API calls require valid session
   - Session tokens auto-refresh
   
2. **Data Validation**
   - Validate all inputs server-side
   - Use database constraints
   - Sanitize user input

3. **Rate Limiting**
   - Limit API calls per user
   - Prevent abuse

4. **Privacy**
   - Users only see their household data
   - No cross-household data access
   - GDPR compliance for data deletion

## Performance Optimization

1. **Indexes**
   - Add indexes on frequently queried fields
   - Composite indexes for complex queries

2. **Caching**
   - Cache frequently accessed data
   - Invalidate on updates

3. **Query Optimization**
   - Use selective queries
   - Limit result sets
   - Paginate large datasets

## Backup & Recovery

1. **Automated Backups**
   - Daily database backups
   - Point-in-time recovery

2. **Data Export**
   - Users can export their data
   - JSON or CSV format

3. **Account Deletion**
   - Soft delete with recovery period
   - Hard delete after 30 days
