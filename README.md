# PRIUNI AI Starter Project

This package contains a responsive front-end prototype and an initial database schema.

## Included
- `public/index.html` — clickable front-end prototype
- `supabase/schema.sql` — initial PostgreSQL tables
- `.env.example` — configuration placeholders

## Important limitations
This is not a live SaaS yet. The prototype does not include real AI API calls, user authentication, connected database persistence, social network publishing, subscription billing, or production security. Do not enter real customer data or secrets.

## Preview
Open `public/index.html` in a browser.

## Next steps
1. Deploy the static `public` folder to a hosting provider.
2. Configure Supabase Auth and secure row-level security before storing customer data.
3. Add server-side AI integrations; never expose secret API keys in browser code.
4. Implement official social platform OAuth/API integrations and payment processing.
