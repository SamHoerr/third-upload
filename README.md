# WH Semmer Electric Private App Prototype

This is a deployable Next.js prototype for a private WH Semmer Electric contractor management platform.

## Run locally
npm install
npm run dev

Open http://localhost:3000

## Deploy privately to Vercel
1. Create a GitHub repo and upload these files.
2. Create a Vercel account.
3. Import the GitHub repo into Vercel.
4. Deploy.
5. Add your custom domain in Vercel Project Settings > Domains.

## Current access
The /admin page has a prototype login gate. In production, replace this with Supabase Auth and restrict account creation to approved emails only.

## Included screens
- Public home/customer lookup
- Admin dashboard
- Customers
- Materials with internal photo upload fields
- Inventory tracking
- Estimates
- Bill Out / Invoices
- Job templates
- Reports
- Settings

## Production integrations to add
- Supabase database/auth/storage
- Stripe payments
- Email delivery
- Real PDF generation
- Role-based permissions
