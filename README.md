# Full-Stack Feedback Dashboard

A full-stack feedback collection and analytics dashboard built with React, TypeScript, and Supabase.

## Project Structure

```
Full-stack-feedback-main/
├── frontend/          # React + TypeScript frontend application
│   ├── src/          # Source code
│   ├── package.json  # Frontend dependencies
│   └── ...
├── backend/          # Supabase Edge Functions (backend)
│   └── supabase/     # Supabase functions
│       └── functions/
│           └── feedback-api/
└── README.md         # This file
```

## Getting Started

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the frontend directory with your Supabase credentials:
   ```
   VITE_SUPABASE_URL=your_supabase_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

### Backend Setup

The backend uses Supabase Edge Functions. See the `backend/` directory for the API implementation.

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint
- `npm run typecheck` - Run TypeScript type checking

## Technologies Used

- **Frontend**: React, TypeScript, Vite, Tailwind CSS
- **Backend**: Supabase Edge Functions (Deno)
- **Database**: PostgreSQL (via Supabase)
