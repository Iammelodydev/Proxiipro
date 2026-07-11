# ProxiiPro

A local services marketplace — find and contact verified electricians, plumbers, tailors, and tutors near you. Built as a single HTML file, fully interactive.

## Live Demo

https://iammelodydev.github.io/Proxi_pro/

## Folder Structure

ProxiiPro/
├── index.html
└── Proxi-removebg-preview.png
|__ README.md

## What actually works right now

### Accounts
- **Sign up** — create an account with name, email, and password (validates email format, requires 6+ character password, blocks duplicate emails)
- **Sign in** — log back in with your email and password
- **Sessions persist** — once signed in, refreshing the page keeps you logged in
- **Signed-in state** — the nav swaps "Sign in / Join free" for your name + a "Sign out" button

### Search & browse
- Hero search bar filters providers by name, category, or skill
- Category cards (Electricians, Plumbers, Tailors, Tutors) jump straight to filtered results
- "Browse" in the nav returns home; "How it works" and "For providers" scroll smoothly to their sections on the homepage

### Results page filtering (all fully functional)
- Search box
- Category chips
- Price range slider
- Minimum rating filter
- Availability filters (today / this week) + "Verified only"
- Sort by: top rated, price (low/high), most reviews, nearest
- Pagination
- Active filter tags — click the × on any tag to remove just that filter

### Provider profiles
- Every "View profile" click opens that provider's own real profile — bio, skills, pricing packages, and reviews are unique per provider (6 sample providers included, each fully filled in)

### Contact
- Sidebar enquiry form validates input and saves the enquiry with a success message
- "Message on WhatsApp" opens a real WhatsApp chat pre-filled with a message to that provider's number

## How the "pages" work

It's one HTML file with three sections that get shown/hidden by JavaScript — no reloads, no real routing:

    showPage('home')     // landing page
    showPage('results')  // search results
    showPage('profile')  // a provider's profile

## Where the data lives (read this before "launching" for real)

This is a no-backend build — everything is stored in the visitor's own browser via `localStorage`:

- Accounts and sessions → only exist on the device that created them, gone if browser data is cleared
- Passwords → stored in plain text, fine for a demo, **not safe for real users**
- Enquiries → saved locally, not sent anywhere or emailed to anyone
- Provider info → hardcoded in the `providers` array in the `<script>` section, not pulled from a database

None of this is a bug — it's expected for a no-backend prototype. It lets you demo full sign-up → search → contact flows before building a real server. When you're ready to add a real backend (a database, secure password hashing, real notifications), let me know and I'll help you plan it.

## Customizing

- **Logo**: swap out `Proxi-removebg-preview.png` (same filename) or update the `<img src="...">` path near the top of `index.html`
- **Brand color**: search for `#1D9E75` — that's the green used everywhere
- **Providers**: edit the `providers` array in the `<script>` section — each entry has a name, category, price, tags, bio, pricing packages, and reviews