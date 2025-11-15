# 🚀 Quick Deploy - Copy & Paste Ready

## Step 1: Deploy Edge Function

1. Go to: **https://app.supabase.com** → Your Project → **Edge Functions**
2. Click **"Create a new function"**
3. Name: `feedback-api`
4. **Copy ALL code below and paste into the editor:**

```typescript
import { createClient } from 'npm:@supabase/supabase-js@2.57.4';

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE, OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type, Authorization, X-Client-Info, Apikey',
};

Deno.serve(async (req: Request) => {
  if (req.method === 'OPTIONS') {
    return new Response(null, {
      status: 200,
      headers: corsHeaders,
    });
  }

  try {
    const supabaseUrl = Deno.env.get('SUPABASE_URL')!;
    const supabaseKey = Deno.env.get('SUPABASE_ANON_KEY')!;
    const supabase = createClient(supabaseUrl, supabaseKey);

    const url = new URL(req.url);
    const path = url.pathname;

    if (path.endsWith('/feedback') && req.method === 'POST') {
      const body = await req.json();
      const { name, email, message, rating } = body;

      if (!name || !name.trim()) {
        return new Response(
          JSON.stringify({ error: 'Name is required' }),
          {
            status: 400,
            headers: { ...corsHeaders, 'Content-Type': 'application/json' },
          }
        );
      }

      if (!message || !message.trim()) {
        return new Response(
          JSON.stringify({ error: 'Message is required' }),
          {
            status: 400,
            headers: { ...corsHeaders, 'Content-Type': 'application/json' },
          }
        );
      }

      if (!email || !email.trim()) {
        return new Response(
          JSON.stringify({ error: 'Email is required' }),
          {
            status: 400,
            headers: { ...corsHeaders, 'Content-Type': 'application/json' },
          }
        );
      }

      if (!rating || rating < 1 || rating > 5) {
        return new Response(
          JSON.stringify({ error: 'Rating must be between 1 and 5' }),
          {
            status: 400,
            headers: { ...corsHeaders, 'Content-Type': 'application/json' },
          }
        );
      }

      const { data, error } = await supabase
        .from('feedbacks')
        .insert([{ name: name.trim(), email: email.trim(), message: message.trim(), rating }])
        .select()
        .single();

      if (error) {
        return new Response(
          JSON.stringify({ error: error.message }),
          {
            status: 500,
            headers: { ...corsHeaders, 'Content-Type': 'application/json' },
          }
        );
      }

      return new Response(
        JSON.stringify({ data }),
        {
          status: 201,
          headers: { ...corsHeaders, 'Content-Type': 'application/json' },
        }
      );
    }

    if (path.endsWith('/feedback') && req.method === 'GET') {
      const { data, error } = await supabase
        .from('feedbacks')
        .select('*')
        .order('created_at', { ascending: false });

      if (error) {
        return new Response(
          JSON.stringify({ error: error.message }),
          {
            status: 500,
            headers: { ...corsHeaders, 'Content-Type': 'application/json' },
          }
        );
      }

      return new Response(
        JSON.stringify({ data }),
        {
          status: 200,
          headers: { ...corsHeaders, 'Content-Type': 'application/json' },
        }
      );
    }

    if (path.endsWith('/stats') && req.method === 'GET') {
      const { data, error } = await supabase
        .from('feedbacks')
        .select('rating');

      if (error) {
        return new Response(
          JSON.stringify({ error: error.message }),
          {
            status: 500,
            headers: { ...corsHeaders, 'Content-Type': 'application/json' },
          }
        );
      }

      const totalCount = data.length;
      const avgRating = totalCount > 0
        ? data.reduce((sum, item) => sum + item.rating, 0) / totalCount
        : 0;
      const positiveCount = data.filter(item => item.rating >= 4).length;
      const negativeCount = data.filter(item => item.rating < 3).length;

      return new Response(
        JSON.stringify({
          data: {
            totalCount,
            avgRating: parseFloat(avgRating.toFixed(2)),
            positiveCount,
            negativeCount,
          },
        }),
        {
          status: 200,
          headers: { ...corsHeaders, 'Content-Type': 'application/json' },
        }
      );
    }

    return new Response(
      JSON.stringify({ error: 'Not found' }),
      {
        status: 404,
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      }
    );
  } catch (error) {
    return new Response(
      JSON.stringify({ error: error.message }),
      {
        status: 500,
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      }
    );
  }
});
```

5. Click **"Deploy"**

---

## Step 2: Set Environment Variables

1. Go to: **Project Settings** → **Edge Functions** → **Secrets**
2. Add these two secrets:

**Secret 1:**
- Name: `SUPABASE_URL`
- Value: (Get from Settings → API → Project URL)

**Secret 2:**
- Name: `SUPABASE_ANON_KEY`
- Value: (Get from Settings → API → anon public key)

---

## Step 3: Create Database Table

1. Go to: **SQL Editor** in Supabase Dashboard
2. Click **"New query"**
3. **Copy and paste this SQL:**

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

4. Click **"Run"**

---

## ✅ Done!

Now try submitting the form again. It should work! 🎉

