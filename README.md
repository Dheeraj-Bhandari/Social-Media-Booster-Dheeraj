# Campaign Tracker

A campaign management app with dashboard analytics and news integration.

**Tech Stack:** Next.js 14, FastAPI, PostgreSQL (Supabase), Tailwind CSS

## Live Demo

- Frontend: https://social-media-booster-dheeraj.vercel.app/
- Backend API: https://social-media-booster-dheeraj.onrender.com
- API Docs: https://social-media-booster-dheeraj.onrender.com/docs

## Features

- Create, edit, delete campaigns with filtering & sorting
- Dashboard with charts (status breakdown, budget by category, timeline)
- Trending news feed via NewsAPI

## Local Setup

### Backend

```bash
cd backend
python -m venv venv
venv\Scripts\activate  # Windows
pip install -r requirements.txt
cp .env.example .env   # add your keys
uvicorn app.main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
cp .env.example .env.local  # set API URL
npm run dev
```

## Environment Variables

**Backend (.env)**
- `DATABASE_URL` - Supabase connection string
- `NEWS_API_KEY` - from newsapi.org
- `FRONTEND_URL` - for CORS

**Frontend (.env.local)**
- `NEXT_PUBLIC_API_URL` - backend URL

## Testing the App

1. Go to `/campaigns` → create a campaign
2. Edit it, then delete it
3. Check `/dashboard` for updated charts
4. Browse `/trends` for news, try the search

## Run Tests

```bash
cd backend
pytest tests/ -v
```
