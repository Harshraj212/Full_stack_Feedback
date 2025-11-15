# Fix "Failed to fetch" Error

## What This Error Means

"Failed to fetch" means your browser cannot connect to the API endpoint. This usually happens because:

1. **The Supabase Edge Function is not deployed** (most common)
2. **Network/CORS issues**
3. **Incorrect API URL**

## Solution: Deploy the Supabase Edge Function

The API endpoint needs to be deployed to Supabase. Here's how:

### Method 1: Using Supabase Dashboard (Easiest) ⭐

1. **Go to Supabase Dashboard**
   - Open: https://app.supabase.com
   - Sign in and select your project

2. **Create the Edge Function**
   - Click **"Edge Functions"** in the left sidebar
   - Click **"Create a new function"** or **"New Function"**
   - Name it: `feedback-api` (exactly this name)

3. **Add the Code**
   - Open the file: `backend/supabase/functions/feedback-api/index.ts`
   - Copy ALL the code from that file
   - Paste it into the Supabase editor

4. **Deploy**
   - Click **"Deploy"** or **"Save"**
   - Wait for deployment to complete (usually 10-30 seconds)

5. **Set Environment Variables** (Important!)
   - In the Edge Function settings, add these environment variables:
     - `SUPABASE_URL` = Your project URL (from Settings → API)
     - `SUPABASE_ANON_KEY` = Your anon key (from Settings → API)
   - Or go to: **Project Settings** → **Edge Functions** → **Secrets**

### Method 2: Using Supabase CLI

1. **Install Supabase CLI** (if not installed):
   ```bash
   npm install -g supabase
   ```

2. **Login**:
   ```bash
   supabase login
   ```

3. **Link your project**:
   ```bash
   cd backend
   supabase link --project-ref your-project-ref
   ```
   (Find project ref in: Supabase Dashboard → Settings → General → Reference ID)

4. **Deploy**:
   ```bash
   supabase functions deploy feedback-api
   ```

5. **Set secrets** (environment variables):
   ```bash
   supabase secrets set SUPABASE_URL=your-project-url
   supabase secrets set SUPABASE_ANON_KEY=your-anon-key
   ```

## Verify Deployment

After deploying, verify it's working:

1. **Check in Dashboard**:
   - Go to **Edge Functions** → You should see `feedback-api` listed
   - It should show status as "Active" or "Deployed"

2. **Test the endpoint**:
   - Open browser console (F12)
   - Go to Network tab
   - Try submitting the form again
   - Look for the request to `/functions/v1/feedback-api/feedback`
   - Check the response status

## Quick Checklist

Before the form will work, make sure:

- [ ] `.env` file exists in `frontend/` folder with correct values
- [ ] Dev server restarted after creating `.env`
- [ ] `feedbacks` table created in database (see DATABASE_SETUP.md)
- [ ] Edge Function `feedback-api` is deployed
- [ ] Edge Function has environment variables set (SUPABASE_URL and SUPABASE_ANON_KEY)

## Still Not Working?

1. **Check browser console** (F12 → Console tab):
   - Look for detailed error messages
   - Check the Network tab to see the failed request

2. **Verify API URL**:
   - Should be: `https://your-project.supabase.co/functions/v1/feedback-api/feedback`
   - Check that your `.env` file has the correct `VITE_SUPABASE_URL`

3. **Check Edge Function logs**:
   - In Supabase Dashboard → Edge Functions → feedback-api → Logs
   - Look for any error messages

4. **Test with curl** (optional):
   ```bash
   curl -X POST https://your-project.supabase.co/functions/v1/feedback-api/feedback \
     -H "Authorization: Bearer your-anon-key" \
     -H "Content-Type: application/json" \
     -d '{"name":"Test","email":"test@test.com","message":"Test message","rating":5}'
   ```

## Common Issues

**"404 Not Found"**
- Edge Function not deployed → Deploy it (Method 1 or 2 above)

**"401 Unauthorized"**
- Wrong API key → Check your `.env` file
- Missing Authorization header → Already handled in code

**"500 Internal Server Error"**
- Database table doesn't exist → Create it (see DATABASE_SETUP.md)
- Missing environment variables in Edge Function → Set them (Step 5 in Method 1)

**"CORS error"**
- Edge Function CORS headers should be set (already in the code)
- Make sure the function is deployed correctly

