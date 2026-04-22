# Allgood
# MyApp — Allgood

A scalable SaaS foundation built with plain HTML/CSS/JS, Supabase, and Vercel.

## Features
- **Auth** — Sign up, sign in, sign out via Supabase Auth
- **Blog CMS** — Create, edit, delete posts with draft/published status
- **Row Level Security** — Each user only sees their own data
- **Vercel Ready** — Clean URLs and security headers configured

---

## Setup (5 minutes)

### 1. Create a Supabase Project
1. Go to [supabase.com](https://supabase.com) → New Project
2. Note your **Project URL** and **anon public key** (Settings → API)

### 2. Run the Database Schema
1. In Supabase Dashboard → **SQL Editor** → New query
2. Paste the contents of `supabase-schema.sql`
3. Click **Run**

### 3. Configure Your Keys
Open `js/config.js` and replace:
```js
const SUPABASE_URL = 'https://YOUR_PROJECT_ID.supabase.co';
const SUPABASE_ANON_KEY = 'YOUR_ANON_KEY_HERE';
```

### 4. Deploy to Vercel
Option A — Vercel CLI:
```bash
npm i -g vercel
vercel
```

Option B — Vercel Dashboard:
1. Push this folder to a GitHub repo
2. Go to [vercel.com](https://vercel.com) → New Project → Import repo
3. Deploy (no build settings needed — it's static!)

---

## Project Structure

```
saas-starter/
├── index.html              # Login / Sign up page
├── pages/
│   └── dashboard.html      # Main app dashboard
├── css/
│   └── style.css           # All styles
├── js/
│   ├── config.js           # ⚠️ Add your Supabase keys here
│   ├── auth.js             # Login / signup logic
│   └── dashboard.js        # Posts CRUD + navigation
├── supabase-schema.sql     # Run once in Supabase SQL editor
└── vercel.json             # Vercel deployment config
```

---

## Extending the App

### Add a new database table
1. Write a `CREATE TABLE` statement in Supabase SQL Editor
2. Add RLS policies (copy the pattern from `supabase-schema.sql`)
3. Use `_supabase.from('your_table')` in a new JS file

### Add a new page/section
1. Create a new `<div id="view-yourname">` in `dashboard.html`
2. Add a nav link with `data-view="yourname"`
3. Call `showView('yourname')` to navigate to it

### Enable email confirmation
In Supabase Dashboard → **Authentication** → **Email** → toggle on/off email confirmation.

---

## Daily Workflow

1. Edit content directly from the dashboard
2. Push code changes to GitHub → Vercel auto-deploys
3. Scale database via Supabase Dashboard (indexes, new tables, etc.)
