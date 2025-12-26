# Authentication & Database Setup Guide

## Overview
This guide will help you set up authentication and the emotion records database for the Emotion Detection application.

## Prerequisites
- Supabase project already created
- Supabase CLI installed (optional, for local development)

## Setup Steps

### 1. Enable Email Authentication

1. Go to your Supabase Dashboard
2. Navigate to **Authentication** → **Providers**
3. Enable **Email** provider
4. Configure email templates if desired

### 2. Create the Database Table

You have two options to create the `emotion_records` table:

#### Option A: Using Supabase Dashboard (Recommended)

1. Go to your Supabase Dashboard
2. Navigate to **SQL Editor**
3. Click **New Query**
4. Copy and paste the contents of `supabase/migrations/20231225_create_emotion_records.sql`
5. Click **Run** to execute the migration

#### Option B: Using Supabase CLI

If you have the Supabase CLI installed and linked to your project:

```bash
cd shopj
supabase db push
```

### 3. Verify the Setup

1. Go to **Table Editor** in your Supabase Dashboard
2. You should see the `emotion_records` table
3. Check that Row Level Security (RLS) is enabled
4. Verify the policies are in place under **Authentication** → **Policies**

## Database Schema

The `emotion_records` table has the following structure:

| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID | Primary key (auto-generated) |
| `user_id` | UUID | Foreign key to auth.users |
| `emotion` | TEXT | Detected emotion label |
| `confidence` | NUMERIC | Confidence score (0-100) |
| `age` | INTEGER | Estimated age |
| `is_smiling` | BOOLEAN | Whether person is smiling |
| `is_emergency` | BOOLEAN | Whether emergency was detected |
| `timestamp` | TIMESTAMPTZ | When emotion was detected |
| `created_at` | TIMESTAMPTZ | Record creation time |

## Row Level Security (RLS)

The table has RLS enabled with the following policies:

- **SELECT**: Users can only view their own records
- **INSERT**: Users can only insert records for themselves
- **UPDATE**: Users can only update their own records
- **DELETE**: Users can only delete their own records

This ensures complete data privacy and security.

## Testing

1. Sign up for a new account in the application
2. Start the emotion detection
3. Check the Supabase Dashboard → **Table Editor** → `emotion_records`
4. You should see new records being created in real-time

## Troubleshooting

### Records not saving
- Check that you're logged in
- Verify RLS policies are correctly set up
- Check browser console for errors

### Authentication not working
- Verify `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` are set in `.env`
- Check that email provider is enabled in Supabase Dashboard
- Verify email confirmation settings

## Next Steps

Once the database is set up:
1. Users can sign up and log in
2. Emotion detections are automatically saved to their account
3. Users can view their analytics in the Analytics page
4. All data is private and secured with RLS

For more information, see the main README.md file.
