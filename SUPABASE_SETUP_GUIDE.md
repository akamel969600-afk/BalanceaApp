# BALANCE App - Supabase Setup Guide

## Overview
This guide walks you through setting up Supabase for the BALANCE habit tracking app, including authentication, database tables, and security policies.

## Prerequisites
- A Supabase account (sign up at https://supabase.com)
- Supabase project created

## Step 1: Get Your Supabase Credentials

1. Go to your Supabase project dashboard
2. Navigate to **Settings** → **API**
3. Copy these values:
   - **Project URL** (e.g., `https://your-project-id.supabase.co`)
   - **anon/public key** (this is safe to use in client-side code)

## Step 2: Configure Environment Variables

The app uses the provided Supabase info utilities. Your credentials are automatically available via:

```typescript
import { projectId, publicAnonKey } from '/utils/supabase/info';
```

## Step 3: Enable Email Authentication

1. In your Supabase dashboard, go to **Authentication** → **Providers**
2. Ensure **Email** provider is enabled
3. **Disable** "Confirm email" for prototyping (you can enable it later with an email server)
4. Save changes

## Step 4: Optional - Enable Social Login

### Google OAuth (Recommended for production)
1. Go to **Authentication** → **Providers**
2. Enable **Google** provider
3. Follow the setup guide: https://supabase.com/docs/guides/auth/social-login/auth-google
4. Add your Google OAuth credentials

### Apple OAuth
1. Enable **Apple** provider in Supabase
2. Follow: https://supabase.com/docs/guides/auth/social-login/auth-apple

### GitHub OAuth
1. Enable **GitHub** provider
2. Follow: https://supabase.com/docs/guides/auth/social-login/auth-github

## Step 5: Create Database Tables

Run these SQL commands in **SQL Editor** in your Supabase dashboard:

### 1. Users Table (extends auth.users)

```sql
-- Create users table that extends Supabase auth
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

-- Create indexes
CREATE INDEX idx_users_household ON users(household_id);
CREATE INDEX idx_users_email ON users(email);

-- Enable RLS
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

-- RLS Policies
CREATE POLICY "Users can view own profile"
  ON users FOR SELECT
  USING (auth.uid() = id);

CREATE POLICY "Users can update own profile"
  ON users FOR UPDATE
  USING (auth.uid() = id);

CREATE POLICY "Users can view household members"
  ON users FOR SELECT
  USING (
    household_id IN (
      SELECT household_id FROM users WHERE id = auth.uid()
    )
  );
```

### 2. Households Table

```sql
-- Helper function to generate short invite codes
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

-- Create households table
CREATE TABLE public.households (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  household_name TEXT,
  invite_code TEXT UNIQUE NOT NULL DEFAULT generate_invite_code(),
  created_by_user_id UUID REFERENCES users(id) NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Create indexes
CREATE INDEX idx_households_invite_code ON households(invite_code);

-- Enable RLS
ALTER TABLE households ENABLE ROW LEVEL SECURITY;

-- RLS Policies
CREATE POLICY "Users can view own household"
  ON households FOR SELECT
  USING (
    id IN (
      SELECT household_id FROM users WHERE id = auth.uid()
    )
  );

CREATE POLICY "Users can create household"
  ON households FOR INSERT
  WITH CHECK (created_by_user_id = auth.uid());

CREATE POLICY "Owners can update household"
  ON households FOR UPDATE
  USING (created_by_user_id = auth.uid());
```

### 3. Household Members Table

```sql
CREATE TABLE public.household_members (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  household_id UUID REFERENCES households(id) ON DELETE CASCADE NOT NULL,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE NOT NULL,
  role TEXT CHECK (role IN ('owner', 'member')) NOT NULL,
  joined_at TIMESTAMPTZ DEFAULT NOW(),
  
  UNIQUE(household_id, user_id)
);

-- Create indexes
CREATE INDEX idx_household_members_household ON household_members(household_id);
CREATE INDEX idx_household_members_user ON household_members(user_id);

-- Enable RLS
ALTER TABLE household_members ENABLE ROW LEVEL SECURITY;

-- RLS Policies
CREATE POLICY "Users can view household members"
  ON household_members FOR SELECT
  USING (
    household_id IN (
      SELECT household_id FROM users WHERE id = auth.uid()
    )
  );
```

### 4. Daily Logs Table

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

-- Create indexes for efficient queries
CREATE INDEX idx_daily_logs_user_date ON daily_logs(user_id, date DESC);
CREATE INDEX idx_daily_logs_household_date ON daily_logs(household_id, date DESC);
CREATE INDEX idx_daily_logs_date ON daily_logs(date DESC);

-- Enable RLS
ALTER TABLE daily_logs ENABLE ROW LEVEL SECURITY;

-- RLS Policies
CREATE POLICY "Users can view own logs"
  ON daily_logs FOR SELECT
  USING (user_id = auth.uid());

CREATE POLICY "Users can view household logs"
  ON daily_logs FOR SELECT
  USING (
    household_id IN (
      SELECT household_id FROM users WHERE id = auth.uid()
    )
  );

CREATE POLICY "Users can create own logs"
  ON daily_logs FOR INSERT
  WITH CHECK (user_id = auth.uid());

CREATE POLICY "Users can update own logs"
  ON daily_logs FOR UPDATE
  USING (user_id = auth.uid());

CREATE POLICY "Users can delete own logs"
  ON daily_logs FOR DELETE
  USING (user_id = auth.uid());
```

### 5. Streaks Table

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

-- Create index
CREATE INDEX idx_streaks_user ON streaks(user_id);

-- Enable RLS
ALTER TABLE streaks ENABLE ROW LEVEL SECURITY;

-- RLS Policies
CREATE POLICY "Users can view own streaks"
  ON streaks FOR SELECT
  USING (user_id = auth.uid());

CREATE POLICY "Users can manage own streaks"
  ON streaks FOR ALL
  USING (user_id = auth.uid());
```

## Step 6: Create Database Functions

### Auto-create user profile on signup

```sql
-- Trigger function to create user profile after signup
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.users (id, email, name)
  VALUES (
    NEW.id,
    NEW.email,
    COALESCE(NEW.raw_user_meta_data->>'name', 'User')
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Trigger that calls the function
CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();
```

### Calculate Prayer Score Function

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

## Step 7: Test Your Setup

### Test Authentication
1. Try signing up a new user
2. Check if profile was auto-created in `users` table
3. Try logging in with the credentials

### Test Household Creation
1. Create a household for a user
2. Check `households` table for the new entry
3. Note the generated `invite_code`

### Test Household Joining
1. Sign up a second user
2. Use the invite code to join the household
3. Check both users can see each other's data

## Step 8: Security Checklist

✅ Row Level Security (RLS) enabled on all tables  
✅ Users can only access their own data and household members' data  
✅ Invite codes are unique and randomly generated  
✅ Email confirmation can be enabled for production  
✅ OAuth providers configured (optional)  

## Step 9: Next Steps

### For Production
1. Enable email confirmation in Authentication settings
2. Set up custom email templates
3. Configure OAuth providers properly
4. Add rate limiting
5. Set up database backups
6. Monitor usage and performance

### For Development
1. Use the app with test accounts
2. Test all authentication flows
3. Verify data syncs correctly
4. Test household sharing features

## Troubleshooting

### Common Issues

**Issue: "User already registered" error**
- Check if email confirmation is disabled for prototyping
- Verify the user doesn't already exist in `auth.users`

**Issue: "Row Level Security policy violation"**
- Check if RLS policies are correctly set up
- Verify the user is authenticated
- Check if the user belongs to the household

**Issue: "Invite code not working"**
- Verify the invite code exists in `households` table
- Check if it's case-sensitive (convert to uppercase)

**Issue: "Cannot read user profile"**
- Check if the trigger created the user profile
- Manually insert a profile if needed
- Verify RLS policies allow reading

## API Reference

### Common Queries

**Get current user's profile:**
```typescript
const { data: profile } = await supabase
  .from('users')
  .select('*')
  .eq('id', userId)
  .single();
```

**Get household members:**
```typescript
const { data: members } = await supabase
  .from('users')
  .select('*')
  .eq('household_id', householdId);
```

**Get daily logs for a date range:**
```typescript
const { data: logs } = await supabase
  .from('daily_logs')
  .select('*')
  .eq('user_id', userId)
  .gte('date', startDate)
  .lte('date', endDate)
  .order('date', { ascending: false });
```

## Support

For more information:
- Supabase Docs: https://supabase.com/docs
- Supabase Auth Guide: https://supabase.com/docs/guides/auth
- Supabase RLS Guide: https://supabase.com/docs/guides/auth/row-level-security

---

**Note**: This setup guide is designed for prototyping. For production deployments, ensure you:
- Enable email confirmation
- Set up proper error handling
- Implement rate limiting
- Configure backups
- Monitor security logs
