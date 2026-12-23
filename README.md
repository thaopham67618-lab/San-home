# SAN HOME — Luxury Apartment Website

A bilingual (Vietnamese / English) React + Vite website for SAN HOME, with apartment galleries, filters, WhatsApp/email contact, booking enquiries and an admin dashboard.

## 1. Requirements
- Node.js 20 or newer
- GitHub account
- Supabase account (free tier is enough to get started)

## 2. Run locally
```bash
npm install
cp .env.example .env
npm run dev
```
Open the local URL printed by Vite.

## 3. Configure Supabase
1. Create a project at https://supabase.com.
2. Open **SQL Editor**, paste and run `supabase/schema.sql`.
3. In **Project Settings → API**, copy the Project URL and `anon` / publishable key.
4. Put them in `.env`:
```env
VITE_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
VITE_WHATSAPP_NUMBER=84901234567
VITE_CONTACT_EMAIL=hello@sanhome.vn
```
5. In Supabase **Authentication → Users**, create the admin user manually. Use that email/password in the website Admin login.
6. Add listings through the Admin dashboard. The SQL policies allow authenticated users to manage records, so only create accounts for trusted administrators.

### Important security notes
- Never put a Supabase `service_role` key in this website or in GitHub. The browser must use only the anon/publishable key.
- The public website can read only `published = true` apartments.
- Public users can submit booking enquiries but cannot read the enquiries. Signed-in admins can read and manage them.
- For a real booking confirmation / payment system, add server-side availability checks, payment provider integration and transactional notifications. This starter submits a booking **request**, it does not guarantee a confirmed reservation or prevent date conflicts.

## 4. Add your own apartment content
In Admin → Add residence, fill in the listing fields. Add direct image URLs, one URL per line. Use images you own or have permission to publish. For production, upload images to Supabase Storage and use the public image URLs.

Sample listings and Unsplash photos are demonstration content. Replace all sample property details, photos, prices, contact details and availability before publishing.

## 5. Deploy with GitHub Pages
1. Create a new GitHub repository named `san-home`.
2. Upload the project files (do not upload `node_modules` or `.env`).
3. Go to **Settings → Secrets and variables → Actions → New repository secret** and add:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
   - `VITE_WHATSAPP_NUMBER`
   - `VITE_CONTACT_EMAIL`
4. Create `.github/workflows/deploy.yml` (included in this project).
5. In GitHub → **Settings → Pages**, set Source to **GitHub Actions**.
6. Push to the `main` branch. GitHub Actions will build and publish the website.

The workflow automatically uses the repository name as the base path. If you use a custom domain, set `VITE_BASE_PATH` to `/` in the workflow build environment and configure the custom domain in GitHub Pages.

## 6. Update the website
Edit the files locally or directly on GitHub, then commit changes. GitHub Actions will publish the new build.

## Features in this starter
- Responsive luxury editorial layout
- Vietnamese / English language switch
- Apartment cards and image gallery
- Bedroom and neighbourhood filters
- Detail page with amenities and starting price
- Booking enquiry form
- WhatsApp and email contact links
- Supabase email/password admin sign-in
- Admin create/edit/delete apartment listings
- Admin view booking enquiries

## Limitations to understand
- Booking form sends an enquiry only; it is not a live inventory calendar.
- Admin image field currently takes image URLs; it does not upload files directly.
- WhatsApp/email links need your actual business contact details.
- Configure Supabase RLS exactly as supplied and test with a separate visitor browser before launch.
