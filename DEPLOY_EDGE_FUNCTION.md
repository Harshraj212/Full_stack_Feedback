# Deploy Edge Function - Step by Step Guide

## Quick Deployment (5 minutes)

### Step 1: Open Supabase Dashboard
1. Go to: **https://app.supabase.com**
2. Sign in
3. Select your project

### Step 2: Create Edge Function
1. Click **"Edge Functions"** in the left sidebar
2. Click **"Create a new function"** button (or "New Function")
3. **Function name**: Type `feedback-api` (exactly this name, no spaces)
4. Click **"Create"** or **"Continue"**

### Step 3: Copy the Code
1. Open this file on your computer:
   - `backend/supabase/functions/feedback-api/index.ts`
2. **Select ALL** the code (Ctrl+A)
3. **Copy** it (Ctrl+C)
4. Go back to Supabase Dashboard
5. **Delete** any default code in the editor
6. **Paste** your code (Ctrl+V)

### Step 4: Deploy
1. Click the **"Deploy"** button (usually at the top right)
2. Wait 10-30 seconds for deployment
3. You should see a success message

### Step 5: Set Environment Variables (CRITICAL!)

The function needs these environment variables to work:

1. In Supabase Dashboard, go to:
   - **Project Settings** (gear icon) → **Edge Functions** → **Secrets**
   - OR click on your function → **Settings** tab

2. Add these two secrets:

   **Secret 1:**
   - Name: `SUPABASE_URL`
   - Value: Your project URL (get it from Settings → API → Project URL)
   - Example: `https://abcdefghijklmnop.supabase.co`

   **Secret 2:**
   - Name: `SUPABASE_ANON_KEY`
   - Value: Your anon public key (get it from Settings → API → anon public)
   - Example: `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`

3. Click **"Save"** or **"Add Secret"** for each one

### Step 6: Create Database Table

Before the function can save data, create the table:

1. Go to **SQL Editor** in Supabase Dashboard
2. Click **"New query"**
3. Copy and paste this SQL:

```sql
CREATE TABLE IF NOT EXISTS feedbacks (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT NOT NULL,
  message TEXT NOT NULL,
  rating INTEGER NOT NULL CHECK (rating >= 1 AND rating <= 5),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_feedbacks_created_at ON feedbacks(created_at DESC);

ALTER TABLE feedbacks ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Allow anonymous read access" ON feedbacks
  FOR SELECT USING (true);

CREATE POLICY "Allow anonymous insert access" ON feedbacks
  FOR INSERT WITH CHECK (true);
```

4. Click **"Run"** (or press Ctrl+Enter)
5. You should see "Success" message

### Step 7: Test It!

1. Go back to your app (http://localhost:5173)
2. Try submitting the feedback form
3. It should work now! ✅

---

## Verify Deployment

To check if your function is deployed:

1. Go to **Edge Functions** in Supabase Dashboard
2. You should see `feedback-api` in the list
3. Status should be "Active" or show a green checkmark

---

## Troubleshooting

**Function not appearing?**
- Make sure you clicked "Deploy" after pasting the code
- Check for any syntax errors in the code

**Still getting "Cannot connect to API"?**
- Make sure environment variables are set (Step 5)
- Check that the function name is exactly `feedback-api`
- Verify your `.env` file has correct `VITE_SUPABASE_URL`

**Getting database errors?**
- Make sure you created the `feedbacks` table (Step 6)
- Check the function logs in Supabase Dashboard → Edge Functions → feedback-api → Logs

---

## Need Help?

Check the browser console (F12) for detailed error messages. The Network tab will show you exactly what's happening with the API request.

