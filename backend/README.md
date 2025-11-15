# Backend

Supabase Edge Functions for the Feedback API.

## Structure

```
backend/
├── supabase/
│   ├── functions/
│   │   └── feedback-api/
│   │       └── index.ts    # Main API handler
│   └── migrations/
│       └── 001_create_feedbacks_table.sql  # Database schema
└── DATABASE_SETUP.md       # Database setup and access guide
```

## Database Setup

**📖 See [DATABASE_SETUP.md](./DATABASE_SETUP.md) for complete database setup and access instructions.**

Quick setup:
1. Go to your Supabase Dashboard → SQL Editor
2. Run the SQL from `supabase/migrations/001_create_feedbacks_table.sql`
3. Or copy the SQL from the DATABASE_SETUP.md file

## API Endpoints

The `feedback-api` function provides the following endpoints:

- `POST /feedback` - Create a new feedback entry
- `GET /feedback` - Get all feedback entries
- `GET /stats` - Get feedback statistics

## Deployment

Deploy to Supabase using the Supabase CLI:

```bash
supabase functions deploy feedback-api
```

## Environment Variables

Set these in your Supabase project:
- `SUPABASE_URL` - Your Supabase project URL
- `SUPABASE_ANON_KEY` - Your Supabase anonymous key

## Checking the Database

### Quick Methods:

1. **Supabase Dashboard** (Easiest):
   - Go to [app.supabase.com](https://app.supabase.com)
   - Click "Table Editor" → Select `feedbacks` table
   - View all your data in a table format

2. **SQL Editor**:
   - In Supabase Dashboard → SQL Editor
   - Run: `SELECT * FROM feedbacks ORDER BY created_at DESC;`

See [DATABASE_SETUP.md](./DATABASE_SETUP.md) for detailed instructions and SQL queries.

