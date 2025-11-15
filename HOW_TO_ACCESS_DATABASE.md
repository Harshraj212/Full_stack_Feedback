# How to Access Your Database

## 🚀 Quick Access (Easiest Method)

### Step 1: Go to Supabase Dashboard
1. Open your web browser
2. Go to: **https://app.supabase.com**
3. Sign in with your account

### Step 2: Select Your Project
- Click on your project from the project list

### Step 3: View Your Data
You have two options:

#### Option A: Table Editor (Visual Interface)
1. Click **"Table Editor"** in the left sidebar
2. Click on the **`feedbacks`** table
3. You'll see all your feedback data in a table format
4. You can:
   - View all records
   - Edit records
   - Add new records manually
   - Filter and search

#### Option B: SQL Editor (Query Interface)
1. Click **"SQL Editor"** in the left sidebar
2. Click **"New query"**
3. Type this query to see all feedbacks:
   ```sql
   SELECT * FROM feedbacks ORDER BY created_at DESC;
   ```
4. Click **"Run"** (or press Ctrl+Enter)
5. You'll see all your data below

## 📊 Useful SQL Queries

Copy and paste these into the SQL Editor:

```sql
-- View all feedbacks
SELECT * FROM feedbacks ORDER BY created_at DESC;

-- Count total feedbacks
SELECT COUNT(*) as total FROM feedbacks;

-- Get average rating
SELECT AVG(rating) as average_rating FROM feedbacks;

-- Get positive feedbacks (rating >= 4)
SELECT * FROM feedbacks WHERE rating >= 4;

-- Get negative feedbacks (rating < 3)
SELECT * FROM feedbacks WHERE rating < 3;

-- Get recent 10 feedbacks
SELECT * FROM feedbacks ORDER BY created_at DESC LIMIT 10;
```

## 🔧 If You Don't Have a Supabase Project Yet

1. Go to **https://app.supabase.com**
2. Click **"New Project"**
3. Fill in:
   - Project name
   - Database password (save this!)
   - Region (choose closest to you)
4. Wait for project to be created (2-3 minutes)
5. Once created, go to **SQL Editor**
6. Run the SQL from: `backend/supabase/migrations/001_create_feedbacks_table.sql`
7. Then follow the steps above to view your data

## 🔑 Getting Your Connection Details

To use the database in your app:

1. In Supabase Dashboard, go to **Settings** → **API**
2. Copy:
   - **Project URL** → Use as `VITE_SUPABASE_URL`
   - **anon public key** → Use as `VITE_SUPABASE_ANON_KEY`
3. Create a `.env` file in the `frontend/` folder:
   ```
   VITE_SUPABASE_URL=https://your-project.supabase.co
   VITE_SUPABASE_ANON_KEY=your-anon-key-here
   ```

## 🎯 Direct Database Connection (Advanced)

If you want to connect using a database client (like pgAdmin, DBeaver, or VS Code extensions):

1. In Supabase Dashboard, go to **Settings** → **Database**
2. Find **Connection string** section
3. Copy the connection string (it looks like: `postgresql://postgres:[password]@db.[project].supabase.co:5432/postgres`)
4. Use this in your database client

**Note:** Replace `[password]` with your database password that you set when creating the project.

