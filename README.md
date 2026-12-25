# IEEE Student Branch Events Website

**In simple words:** This is the official website of our IEEE Student Branch — the place students visit to see what events the branch is organising, learn about its chapters and team, and register for events. It is live at **https://ieee-sb-events.vercel.app**.

## Why it exists

A student branch runs workshops, talks, competitions and meetups all year. Without a website, every event announcement lives in a poster or a forwarded message that gets lost, and there is no single place showing what the branch does, who runs it, or what is coming next.

This site gives the branch a permanent home on the internet: events, chapters, team, and registration in one place, with an admin side so branch members can update content without editing code.

## What a student can do

- **See upcoming and past events** (`/events`) with posters and details — workshops, orientations, competitions and meetups
- **Explore the chapters** (`/chapters`) — the branch's technical societies and what each one does
- **Meet the team** (`/team`) — the student leaders running the branch
- **Register for events** (`/register`) and create an account (`/login`, `/profile`)
- **Learn about the branch** (`/about`) and get in touch (`/contact`)

## What branch admins can do

- **Admin panel** (`/admin`) to manage events and site content
- Upload event posters and media
- Export registration data to spreadsheets (Excel export with `xlsx`) for attendance and certificates

## How it is built

| Part | Technology |
| --- | --- |
| Framework | Next.js (App Router) + React |
| Styling & motion | Tailwind CSS, Framer Motion, Lucide icons |
| Database | MongoDB with Mongoose |
| Authentication | bcrypt password hashing, custom login/register flow |
| Hosting | Vercel |

## Project structure

```text
app/
├── page.js       # Home page
├── events/       # Event listing and details
├── chapters/     # Technical chapters
├── team/         # Branch team members
├── about/ contact/   # About the branch, contact page
├── register/ login/ profile/  # Student accounts
├── admin/        # Admin panel for branch members
├── api/          # Backend API routes
├── models/       # MongoDB models
└── components/   # Reusable UI components
public/           # Event posters and images
```

## Run it locally

```bash
npm install
npm run dev
```

Then open http://localhost:3000. You will need MongoDB and a `.env` file with your database connection.

## My role

I built and maintained this website for the IEEE Student Branch while serving in branch leadership — the public site students use to discover and register for events, plus the admin tools the branch team uses to run them.
