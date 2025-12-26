# Apply Profiles Migration to Supabase

The profile page is showing a loading screen because the `profiles` table doesn't exist in your Supabase database yet. You need to apply the migration.

## Option 1: Apply Migration via Supabase CLI (Recommended)

### Step 1: Check if Supabase CLI is installed
```powershell
supabase --version
```

### Step 2: If not installed, install it
```powershell
npm install -g supabase
```

### Step 3: Login to Supabase
```powershell
supabase login
```

### Step 4: Link to your project
```powershell
supabase link --project-ref qrtwvjeargiqisofrhkt
```

### Step 5: Apply the migration
```powershell
supabase db push
```

## Option 2: Apply Migration via Supabase Dashboard (Manual)

1. Go to your Supabase Dashboard: https://supabase.com/dashboard/project/qrtwvjeargiqisofrhkt
2. Navigate to **SQL Editor**
3. Click **New Query**
4. Copy and paste the contents of `supabase/migrations/20231227_create_profiles.sql`
5. Click **Run** to execute the SQL

## Option 3: Quick Fix - Run SQL Directly

Open the Supabase SQL Editor and run this SQL:

```sql
-- Create profiles table
CREATE TABLE IF NOT EXISTS public.profiles (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE UNIQUE,
    full_name TEXT,
    phone TEXT,
    bio TEXT,
    avatar_url TEXT,
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Create index on user_id for faster queries
CREATE INDEX IF NOT EXISTS idx_profiles_user_id ON public.profiles(user_id);

-- Enable Row Level Security
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;

-- Create policy: Users can view their own profile
CREATE POLICY "Users can view own profile"
    ON public.profiles
    FOR SELECT
    USING (auth.uid() = user_id);

-- Create policy: Users can insert their own profile
CREATE POLICY "Users can insert own profile"
    ON public.profiles
    FOR INSERT
    WITH CHECK (auth.uid() = user_id);

-- Create policy: Users can update their own profile
CREATE POLICY "Users can update own profile"
    ON public.profiles
    FOR UPDATE
    USING (auth.uid() = user_id);

-- Create policy: Users can delete their own profile
CREATE POLICY "Users can delete own profile"
    ON public.profiles
    FOR DELETE
    USING (auth.uid() = user_id);

-- Function to handle new user profile creation
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO public.profiles (user_id, full_name)
    VALUES (
        NEW.id,
        COALESCE(NEW.raw_user_meta_data->>'full_name', '')
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Trigger to automatically create profile on user signup
DROP TRIGGER IF EXISTS on_auth_user_created ON auth.users;
CREATE TRIGGER on_auth_user_created
    AFTER INSERT ON auth.users
    FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();
```

## After Migration

Once the migration is applied:
1. Refresh the profile page
2. The page should load successfully
3. You can now update your profile information

## Troubleshooting

If you still see the loading screen:
- Check browser console for errors (F12)
- Verify the migration was applied successfully in Supabase Dashboard > Database > Tables
- Look for the `profiles` table
