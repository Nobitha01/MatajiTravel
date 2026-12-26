# Mataji Travels

A responsive travel website for Mataji Travels, Visakhapatnam, built with HTML5, CSS3, vanilla JavaScript and Supabase.

## Features
- Public travel website for destinations, packages, vehicles and gallery.
- Booking enquiries stored in Supabase and continued through WhatsApp.
- Admin-only sign-in and content management.
- No customer login or online payments.

## Setup
1. Configure the Supabase project URL and publishable key in `config.js` (copy `config.example.js`).
2. Serve the folder using a local static server such as VS Code Live Server.
3. Open `index.html`; administrator sign-in is at `admin.html`.

Never expose a Supabase service-role key in browser code. Use the publishable key and enforce access through Row Level Security.

## Deployment
Deploy static assets behind a CDN, optimize images, enable caching and load-test the complete stack before estimating concurrent-user capacity. Source code alone cannot guarantee 100,000 simultaneous visitors.
