# Database Setup & Access Guide

## Database Table Structure

The application uses a `feedbacks` table in PostgreSQL (via Supabase) with the following structure:

```sql
CREATE TABLE feedbacks (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT NOT NULL,
  message TEXT NOT NULL,
  rating INTEGER NOT NULL CHECK (rating >= 1 AND rating <= 5),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

## How to Check Your Database

### Method 1: Supabase Dashboard (Recommended - Easiest)

1. **Go to your Supabase Dashboard**
   - Visit [https://app.supabase.com](https://app.supabase.com)
   - Sign in to your account
   - Select your project

2. **Access the Table Editor**
   - Click on "Table Editor" in the left sidebar
   - You'll see all your tables, including `feedbacks`
   - Click on `feedbacks` to view all records

3. **View Data**
   - You can see all feedback entries in a table format
   - Click on any row to view/edit details
   - Use filters and search to find specific entries

4. **Run SQL Queries**
   - Click on "SQL Editor" in the left sidebar
   - Write and execute SQL queries to check your data
   - Example queries are provided below

### Method 2: SQL Editor in Supabase Dashboard

1. Go to **SQL Editor** in your Supabase Dashboard
2. Create a new query and run:

```sql
-- View all feedbacks
SELECT * FROM feedbacks ORDER BY created_at DESC;

-- Count total feedbacks
SELECT COUNT(*) as total FROM feedbacks;

-- Get average rating
SELECT AVG(rating) as average_rating FROM feedbacks;

-- Get feedbacks with rating >= 4 (positive)
SELECT * FROM feedbacks WHERE rating >= 4;

-- Get feedbacks with rating < 3 (negative)
SELECT * FROM feedbacks WHERE rating < 3;

-- Get recent feedbacks (last 10)
SELECT * FROM feedbacks ORDER BY created_at DESC LIMIT 10;
```

### Method 3: Using Supabase CLI

If you have Supabase CLI installed:

```bash
# Connect to your database
supabase db connect

# Or use psql directly
psql "your-connection-string"

# Then run SQL queries
SELECT * FROM feedbacks;
```

### Method 4: Create the Table (If Not Exists)

If you haven't created the table yet, run this SQL in the Supabase SQL Editor:

```sql
-- Create the feedbacks table
CREATE TABLE IF NOT EXISTS feedbacks (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT NOT NULL,
  message TEXT NOT NULL,
  rating INTEGER NOT NULL CHECK (rating >= 1 AND rating <= 5),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Create an index on created_at for faster queries
CREATE INDEX IF NOT EXISTS idx_feedbacks_created_at ON feedbacks(created_at DESC);

-- Enable Row Level Security (RLS) - optional but recommended
ALTER TABLE feedbacks ENABLE ROW LEVEL SECURITY;

-- Create a policy to allow anonymous reads (adjust as needed)
CREATE POLICY "Allow anonymous read access" ON feedbacks
  FOR SELECT USING (true);

-- Create a policy to allow anonymous inserts (adjust as needed)
CREATE POLICY "Allow anonymous insert access" ON feedbacks
  FOR INSERT WITH CHECK (true);
```

## Quick Check Commands

### View All Data
```sql
SELECT * FROM feedbacks ORDER BY created_at DESC;
```

### Count Records
```sql
SELECT COUNT(*) FROM feedbacks;
```

### Check Table Structure
```sql
SELECT column_name, data_type, is_nullable 
FROM information_schema.columns 
WHERE table_name = 'feedbacks';
```

## Troubleshooting

If you get errors when trying to access the database:

1. **Table doesn't exist**: Run the CREATE TABLE SQL above
2. **Permission denied**: Check your RLS policies in Supabase
3. **Connection issues**: Verify your `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in your `.env` file

