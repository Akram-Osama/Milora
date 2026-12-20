# Milora — cloud-backed web app starter

Milora now includes Supabase email/password authentication and per-user cloud workspace storage.

## Stack
- Existing responsive HTML/CSS/JavaScript frontend
- Supabase Auth
- Supabase PostgreSQL (`user_workspaces` JSONB workspace record)
- Row Level Security (RLS) enforcing per-user data isolation

## Setup
1. Create a Supabase project.
2. Open the Supabase SQL Editor and run `supabase-schema.sql`.
3. In Supabase Project Settings → API, obtain the Project URL and public Publishable key if you ever need to change projects.
4. The supplied project URL and public Publishable key have already been added to `config.js`. Never use the Secret/service_role key in frontend code.
5. Serve the folder from a static web host (or local dev server). Do not open `index.html` directly as a `file://` URL.
6. In Supabase Authentication → URL Configuration, set the Site URL to your deployed domain and add your local/deployed URLs to Redirect URLs.
7. For a first test, create an account with an email address you control. If email confirmation is enabled, confirm the email before signing in.

## Current functionality
- Sign up, sign in, and sign out
- User-specific cloud workspace
- Existing goals, milestones, tasks, calendar, habits, and settings UI
- Debounced cloud saves after data changes

## Important architecture note
The current app stores the user's nested goal/habit workspace as one JSONB document per account. This preserves the prototype's existing data model and is suitable for an early MVP. Before scaling to complex collaboration, analytics, or subscriptions, migrate goals, milestones, tasks, habits, and habit completions into normalized relational tables.

## Security notes
- RLS is enabled and policies restrict every row to `auth.uid() = user_id`.
- Only the public anon/publishable key belongs in `config.js`.
- Never expose a Supabase `service_role` key in browser code.
- Do not store highly sensitive personal information in this MVP.
- Enable email confirmation and configure production redirect URLs before public launch.
