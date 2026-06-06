# ClearLine Cleaning Group — Static Website v6 Demo

Generated from the ClearLine v6 build prompt. Every page is self-contained HTML with inline CSS and JavaScript.

## Test locally
Unzip, then double-click `index.html`.

## Admin login
Username: `clearlineadmin`  
Password: `Admin2025!`

## Test in Replit
Create an HTML/CSS/JS project. Upload or manually create all files in the root. Click Run.

## Test on GitHub Pages
1. Create a new GitHub repository, e.g. `clearline-site-test`.
2. Upload every file from this folder into the root of the repo.
3. Go to Settings → Pages.
4. Source: Deploy from a branch.
5. Branch: main, Folder: /root.
6. Save and wait for the live GitHub Pages URL.

## Important
Forms, bookings, admin and payments are demo/localStorage only. Connect a secure backend before collecting real customer data or taking payments.


Update notes:
- services.html has been added as a main services landing page. The top Services navigation item now opens this page while keeping the dropdown for individual service pages.
- services.html includes a clear Where We Work section.
- about.html now includes client review cards and the existing Areas We Serve section.

GitHub Pages testing:
1. Create a new GitHub repository.
2. Upload every file from this folder into the repository root, not inside another folder.
3. Go to Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select main branch and /root folder, then Save.
6. Wait for GitHub to publish the live test URL.


## v6.1 update
- Admin dashboard now includes a mini website-builder area: page drafts, page type, page style, colour palettes, fonts, copy, images, icons and badges.
- Pricing/services management is separated from copy/design controls.
- Contact page social media buttons are controlled from Admin → Settings & Socials.
- Specialist booking calendar now uses 30-minute intervals and blocks the right amount of time behind the scenes based on service duration.
- Added an internal specialist calculator for your team.
- Specialist service pricing has been aligned with the uploaded specialist services price list, including carpet cleaning from £60 per standard room.


## v6 Mileage + Specialist Calendar Update
- Mileage is now included in residential, Airbnb, specialist booking, and admin internal calculator estimates.
- Default starting postcode: `AB12 3JS`.
- Default mileage charge: `£0.35 per mile`, taken from the supplied calculator file.
- Because this is a static demo, postcode mileage uses an AB outcode estimator, not a live maps API. Before go-live, connect Google Maps, Mapbox, or a backend mileage API for exact door-to-door distance.
- Specialist booking calendar uses 30-minute intervals and blocks the number of slots needed based on the selected service duration.
- Admin → Pricing & Services now includes Mileage Settings.

## Logo files included
This package includes the ClearLine logo in multiple filenames to prevent broken references during testing:
- `clearliners.png` — used by the website pages
- `clearliners.jpeg` — compatibility file for older calculator references
- `logo.png` and `logo.jpg` — backup logo assets

When uploading to GitHub, upload these image files into the same root folder as `index.html`.


## Logo and favicon update

This package includes the supplied ClearLine logo in the root folder as:

- `clearliners.png`
- `clearliners.jpg`
- `clearliners.jpeg`
- `logo.png`
- `logo.jpg`

It also includes favicon files:

- `favicon.png`
- `favicon.ico`
- `apple-touch-icon.png`

In `admin.html`, go to **Settings & Socials → Logo & Favicon** to upload a favicon for browser-preview testing. The admin upload uses localStorage in demo mode. Before go-live, keep the favicon files in the website root so GitHub Pages, Replit and Cloudflare can load them consistently.
