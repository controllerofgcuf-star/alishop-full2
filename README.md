AliShop — Full Daraz-connected demo (Next.js)
============================================

What this is
-------------
- A full demo Next.js storefront (AliShop) with:
  - Home (product listing), Cart, Contact pages
  - Daraz OAuth connect button
  - Server API routes stubs for Daraz integration (auth, oauth-callback, create-order, status, webhook)
- Security: DOES NOT include any secrets. You must add DARAZ_APP_KEY and DARAZ_APP_SECRET as env vars.

Quick start (local)
-------------------
1. Install dependencies:
   npm install
2. Create a .env.local file in project root with:
   DARAZ_APP_KEY=504482
   DARAZ_APP_SECRET=YOUR_APP_SECRET_HERE
   DARAZ_REDIRECT_URI=http://localhost:3000/api/daraz/oauth-callback
3. Run development server:
   npm run dev
4. Open http://localhost:3000

Deploy on Vercel
----------------
1. Push this repo to GitHub and import into Vercel
2. Set environment variables in Vercel project settings (DARAZ_APP_KEY, DARAZ_APP_SECRET, DARAZ_REDIRECT_URI)
3. Deploy. Set DARAZ_REDIRECT_URI in Daraz Console to your deployed URL + /api/daraz/oauth-callback

Files included
--------------
- pages/index.jsx         (home - product list)
- pages/cart.jsx          (cart & checkout)
- pages/contact.jsx       (contact form)
- pages/_app.jsx          (global styles)
- pages/api/daraz/*.js    (server route examples)
- public/images/*         (placeholder images)
- package.json, README.md

Notes
-----
- The server API files contain pseudocode for Daraz API calls. You must implement signing & token exchange per Daraz docs.
- Never commit DARAZ_APP_SECRET or seller tokens to Git.
