# Where to Get Your Supabase API Key and URL

## Step-by-Step Instructions

### Step 1: Go to Supabase Dashboard
1. Open your browser
2. Go to: **https://app.supabase.com**
3. Sign in to your account
4. Select your project

### Step 2: Navigate to API Settings
1. In the left sidebar, click on **"Settings"** (the gear icon ⚙️)
2. Click on **"API"** in the settings menu

### Step 3: Find Your Credentials

You'll see a page with several sections. You need these two values:

#### 1. Project URL (for `VITE_SUPABASE_URL`)
- Look for the section labeled **"Project URL"** or **"Config"**
- You'll see a URL like: `https://xxxxxxxxxxxxx.supabase.co`
- **Copy this entire URL**

#### 2. API Keys (for `VITE_SUPABASE_ANON_KEY`)
- Look for the section labeled **"Project API keys"** or **"API Keys"**
- You'll see multiple keys listed:
  - **anon public** - This is the one you need! ✅
  - **service_role** - Don't use this one (it's for server-side only)
- **Copy the "anon public" key** (it's a long string starting with `eyJ...`)

### Step 4: Update Your .env File

Open the `.env` file in the `frontend/` folder and replace the values:

```env
VITE_SUPABASE_URL=https://your-actual-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Important:**
- Replace `https://your-actual-project-id.supabase.co` with your actual Project URL
- Replace `eyJ...` with your actual anon public key
- **No quotes needed** around the values
- **No spaces** around the `=` sign

### Step 5: Restart Your Dev Server

After updating `.env`:
1. Stop your server (Ctrl+C)
2. Start it again: `npm run dev`

---

## Visual Guide

The page should look something like this:

```
Settings → API
├── Project URL
│   └── https://xxxxxxxxxxxxx.supabase.co  ← Copy this
│
└── Project API keys
    ├── anon public: eyJhbGciOiJIUzI1NiIs...  ← Copy this one
    └── service_role: eyJhbGciOiJIUzI1NiIs...  ← Don't use this
```

---

## Quick Reference

- **Location**: Supabase Dashboard → Settings → API
- **What to copy**: 
  - Project URL (for `VITE_SUPABASE_URL`)
  - anon public key (for `VITE_SUPABASE_ANON_KEY`)
- **File to update**: `frontend/.env`

---

## Where Your Data is Stored

Once you have the credentials set up:

1. **View your data** in Supabase Dashboard:
   - Go to **"Table Editor"** in the left sidebar
   - Click on **"feedbacks"** table
   - You'll see all submitted feedbacks there!

2. **Or use SQL Editor**:
   - Go to **"SQL Editor"** in the left sidebar
   - Run: `SELECT * FROM feedbacks;`
   - See all your data in query results

