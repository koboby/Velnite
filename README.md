# Velnite
Admin-only editorial blog with public reading pages. Visitors cannot submit or publish. No ebook/PDF uploads.

## Run
Node.js 20+: copy `.env.example` to `.env`, set Supabase URL and anon key, then `npm install`, `npm run dev`; build with `npm run build`.

## Supabase
Run `supabase/schema.sql`. Create an Auth user and insert its UUID into `public.admin_users` (SQL comment). Create public Storage bucket `velnite-images`. Admin-only insert/update/delete policies are included.

## Image limit
Admin-selected images are client-side resized/re-encoded as WebP/JPEG and repeatedly reduced until strictly less than 100,000 bytes. If the browser cannot achieve that, upload is refused. Externally hosted images are outside this uploader's control.

Deploy to Vercel/Netlify with VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY configured. Set Supabase Auth Site URL/redirects. Only publish content you own or are licensed to republish.
