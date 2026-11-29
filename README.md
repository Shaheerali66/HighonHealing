# High on Healing

**Your Safe Space to Talk, Heal, and Grow**

High on Healing is an online mental health support and counseling platform built for university students and young adults. It connects users with psychology graduates from HEC-recognized universities working under professional supervision, alongside a 24/7 AI-assisted guidance chatbot and role-based dashboards for students, counselors, and administrators.

---

## 1. Project Overview

High on Healing was created to make mental health support approachable, affordable, and confidential for students and young professionals. Many young people struggle with academic pressure, anxiety, burnout, and personal challenges but hesitate to seek help due to cost, stigma, or lack of flexible scheduling.

The platform brings together:
- A public website for exploring verified counselors, reading healing stories, and viewing transparent pricing plans.
- A Student Dashboard for browsing consultants, booking sessions, tracking progress, and chatting with an AI support assistant.
- A Consultant Dashboard for managing schedules, students, earnings, and profiles.
- An Admin Dashboard for overseeing users, counselor applications, support queries, pricing plans, and live platform statistics.

---

## 2. Problem Statement

Students and young adults frequently face barriers when seeking mental health care:
- **High Costs:** Traditional private therapy sessions are often unaffordable on a student budget.
- **Social Stigma:** Fear of judgment from peers or family discourages people from visiting clinics in person.
- **Inflexible Hours:** Academic schedules and long workdays make daytime appointments difficult.
- **Lack of Immediate Support:** When stress or panic hits late at night, students often have no accessible starting point for guidance.

---

## 3. Our Solution

High on Healing addresses these challenges by providing:
- **Affordable Plans:** Subscription tiers starting at PKR 500/month, designed specifically for students.
- **Confidential Online Access:** Private, online-first counseling sessions (Video Call, Phone Call, or Chat) from anywhere.
- **Supervised Psychology Graduates:** Access to psychology graduates from HEC-recognized universities under professional supervision.
- **24/7 Immediate Guidance:** An always-available chatbot that offers grounding exercises, breathing techniques, and help with booking a counselor.
- **Relatable Community Stories:** A Healing Stories section showing how others navigated similar challenges.

---

## 4. Key Features

### Implemented & Working Features
- **Public Website:** Responsive multi-page web application with smooth animations (`Home`, `About`, `Psychologists`, `Healing Stories`, `Pricing`, `Contact`, and `Privacy Policy`).
- **Centralized Psychologist Directory:** Single source of truth for counselor profiles displayed across the homepage carousel, public Psychologists page, individual profile pages (`/psychologists/:slug`), Student Dashboard, and Admin Dashboard.
- **Role-Based Dashboards:** Dedicated interfaces for Students (`/dashboard/student`), Counselors (`/dashboard/consultant`), and Administrators (`/dashboard/admin`).
- **Session Booking & Management:** Students can book sessions with active counselors, and counselors/admins can view and update session statuses (`upcoming`, `completed`, `cancelled`).
- **Real-Time Pricing Management:** Administrators can update Starter, Growth, and Premium Care plan prices (in PKR) from Admin Settings, automatically reflecting on both the Homepage and Pricing page.
- **Admin Operations:** Live platform statistics (Total Students, Active Counselors, Sessions Today, Pending Reviews), weekly session chart, user status management, counselor application approvals, and support query replies.
- **24/7 AI Chatbot:** Interactive assistant inside the Student and Counselor dashboards for coping tips and booking guidance.
- **Real-Time Synchronization:** Instant updates across browser tabs and sessions using Supabase Realtime and browser `BroadcastChannel`.

### Demo / Prototype Distinctions
- **Healing Stories & Initial Psychologist Data:** `src/data/stories.js` and `src/data/psychologists.js` are marked as demo content intended to be replaced with consented, verified production records and photos.
- **Authentication Layer:** `src/services/auth.js` currently manages login/signup sessions via `localStorage` (`hoh_current_session`) for prototype flexibility alongside the centralized database.
- **In-Dashboard Messaging & Earnings:** The messaging UI and counselor earnings views currently operate as local/demo interfaces without dedicated payment gateway or real-time chat tables in Supabase.

---

## 5. User Roles

| Role | Dashboard Route | Responsibilities & Capabilities |
| :--- | :--- | :--- |
| **Student** | `/dashboard/student` | Browse active counselors, book sessions, view upcoming/past sessions, message counselors, log/view wellness progress, and use the 24/7 AI Chat. |
| **Counselor (Consultant)** | `/dashboard/consultant` | View and manage scheduled sessions, view student list, message students, review earnings summary, update profile details, and access AI Chat. |
| **Administrator** | `/dashboard/admin` | Monitor live platform stats and weekly session activity, manage student and counselor accounts, approve or reject counselor applications, reply to and resolve support queries, and update subscription pricing. |

*Note: AI Chat is intentionally excluded from the Admin Dashboard.*

---

## 6. How It Works

1. **Discover:** A visitor lands on the public website (`/`), explores how High on Healing works, reads Healing Stories (`/stories`), checks Pricing (`/pricing`), or browses Psychologists (`/psychologists`).
2. **Register or Log In:** The user creates an account (`/signup`) or signs in (`/login`) and selects their role (`Student`, `Counselor`, or `Admin`).
3. **Access the Dashboard:**
   - **Students** can immediately chat with the AI assistant for coping tips, browse available counselors in the `Consultants` tab, and book a session (`Video Call`, `Phone Call`, or `Chat`).
   - **Counselors** review booked appointments in their `Schedule` tab, manage student interactions, and keep their profile up to date.
   - **Admins** oversee platform health in `Overview`, approve new counselors in `Approvals`, resolve user inquiries in `Queries`, and adjust plan prices in `Settings`.
4. **Live Updates:** Any change made by an admin or student (such as approving a counselor, updating a price, or booking a session) propagates immediately across connected views.

---

## 7. Platform Modules

### Public Website
- **Home (`/`):** Hero introduction, platform overview, featured psychologists carousel, pricing section, and student testimonials.
- **About (`/about`):** Mission, vision, supervision model, and team overview.
- **Psychologists (`/psychologists` & `/psychologists/:slug`):** Searchable directory and individual profile pages showing qualifications, affiliations, specializations, languages, and session modes.
- **Healing Stories (`/stories` & `/stories/:slug`):** Collection of personal recovery journeys with background, what helped, current outlook, and reviews.
- **Pricing (`/pricing`):** Transparent monthly plans (`Starter`, `Growth`, `Premium Care`) synced live with the database.
- **Contact (`/contact`):** Support inquiry form connected to the Admin Queries queue.
- **Privacy Policy (`/privacy`):** Details on data collection, confidentiality, and protection practices.

### Dashboards & AI Chatbot
- **Student Dashboard (`/dashboard/student`):** Tabs for `Consultants`, `My Sessions`, `Messages`, `Progress`, and `AI Chat`.
- **Consultant Dashboard (`/dashboard/consultant`):** Tabs for `Schedule`, `Students`, `Messages`, `Earnings`, `Profile`, and `AI Chat`.
- **Admin Dashboard (`/dashboard/admin`):** Tabs for `Overview`, `Users`, `Approvals`, `Queries`, and `Settings`.
- **AI Chatbot (`src/components/AIChatbot.jsx`):** Embedded chat interface with quick-action prompts and instant responses.

---

## 8. AI Integration

The platform includes a built-in **AI Chatbot** (`AIChatbot.jsx`) accessible to students and counselors.

- **Purpose:** Offers 24/7 immediate emotional check-ins, practical self-help exercises (such as 4-7-8 breathing and the 5-4-3-2-1 grounding technique), tips for exam stress and sleep hygiene, and step-by-step guidance on booking a human counselor.
- **How It Works:** Uses client-side keyword and pattern matching across predefined categories (`greetings`, `stress`, `anxiety`, `depression`, `booking`, `sleep`, `exams`, and `default` fallback) with quick-action buttons for common concerns.
- **Limitations:** The chatbot is a rule-based assistant, not a generative large language model (LLM). It does not store clinical records, provide medical diagnoses, prescribe treatment, or replace licensed mental health professionals and emergency crisis services.

---

## 9. System Architecture

High on Healing is built as a single-page application (SPA) with a unified data layer:

```text
+-------------------------------------------------------+
|                React Frontend (Vite)                  |
|   Public Pages   |   Auth Pages   |   3 Dashboards    |
+-------------------------------------------------------+
            |                               |
            v                               v
+-----------------------+       +-----------------------+
|   Auth Service        |       |   Central DB Service  |
|   (src/services/      |       |   (src/services/      |
|    auth.js)           |       |    db.js)             |
+-----------------------+       +-----------------------+
                                    |               |
                    (When configured)               (Fallback)
                                    v               v
                        +---------------+   +-------------------+
                        |   Supabase    |   |   localStorage +  |
                        |  (PostgreSQL  |   |  BroadcastChannel |
                        |  & Realtime)  |   |  (hoh_realtime_bus)|
                        +---------------+   +-------------------+
```

- **Frontend:** React components render public pages and role-specific dashboards using React Router DOM.
- **Data Abstraction (`src/services/db.js`):** All reads, writes, and live subscriptions go through one centralized service so components never maintain conflicting copies of psychologists, pricing, sessions, users, approvals, or queries.
- **Storage Modes:** When Supabase environment variables are present, the app connects to PostgreSQL and Supabase Realtime. If Supabase is not configured, it seamlessly falls back to `localStorage` (`hoh_central_db_v1`) so the app remains functional locally.

---

## 10. Real-Time Synchronization

To keep all views consistent without requiring manual page refreshes:
- **Database Subscriptions:** `supabase/schema.sql` enables `supabase_realtime` on `psychologists`, `pricing_plans`, `sessions`, `support_queries`, `counselor_applications`, and `profiles`.
- **Cross-Tab Event Bus:** `src/services/db.js` uses the browser `BroadcastChannel` (`hoh_realtime_bus`) alongside an in-memory listener registry (`subscribeToDB` / `notify`).
- **Automatic Propagation:**
  - Updating plan prices in **Admin Settings** immediately updates the **Pricing** page and **Homepage**.
  - Approving a counselor in **Admin Approvals** updates their status and makes them visible in the **Public Psychologists** directory and **Student Consultants** tab.
  - Booking a session in the **Student Dashboard** updates **Consultant Schedule** and **Admin Overview** statistics (`Sessions Today` and `Weekly Sessions`).

---

## 11. Technology Stack

| Technology | Purpose |
| :--- | :--- |
| **React** | Component-based user interface for public pages and dashboards |
| **Vite** | Fast development server and production bundler |
| **React Router DOM** | Client-side routing for public pages, profiles, auth, and dashboards |
| **Framer Motion** | Smooth page transitions and scroll-triggered animations |
| **React Icons** | Consistent iconography across navigation, cards, and dashboards |
| **Supabase (`@supabase/supabase-js`)** | PostgreSQL database, Row Level Security, and real-time subscriptions |
| **TypeScript** | Type checking during production builds (`tsc && vite build`) |
| **Vanilla CSS** | Custom design system, responsive grids, and glassmorphic card styling |
| **Vercel Analytics & Speed Insights** | Web traffic and performance monitoring in production |

---

## 12. Database & Security

### Database Schema (`supabase/schema.sql`)
The PostgreSQL schema defines seven core tables:
- `profiles`: User metadata extending `auth.users` (`student`, `counselor`, `admin`).
- `psychologists`: Master directory of counselors, credentials, specializations, and active/pending status.
- `pricing_plans`: Subscription tiers (`starter`, `growth`, `premium`), prices, and feature lists.
- `sessions`: Scheduled appointments linking students and counselors.
- `support_queries`: Contact form and user support submissions with admin replies and status.
- `counselor_applications`: Pending counselor onboarding applications.
- `student_progress`: Student mood scores and AI interaction counts.

### Privacy & Access Control
- **Row Level Security (RLS):** Enabled on all tables in `supabase/schema.sql`.
  - Unauthenticated visitors can read only `Active` psychologists and public `pricing_plans`.
  - Only authenticated administrators (`public.is_admin()`) can modify pricing, manage user profiles, approve applications, or manage all queries.
  - Students can view and create their own sessions, while counselors and admins can update session statuses.
- **Environment Safety:** Supabase URL and anonymous keys are loaded via Vite environment variables (`import.meta.env.VITE_SUPABASE_URL` and `import.meta.env.VITE_SUPABASE_ANON_KEY`) and are never hardcoded in source files.

---

## 13. Project Structure

```text
HighonHealing/
├── public/                     # Static assets (logo, story image directory)
├── supabase/
│   └── schema.sql              # PostgreSQL tables, RLS policies, realtime & seed data
├── src/
│   ├── assets/                 # Images and brand graphics
│   ├── components/             # Reusable UI (Navbar, Footer, PsychAvatar, AIChatbot, Carousel)
│   ├── data/                   # Initial seed datasets (psychologists.js, stories.js, stats.js)
│   ├── pages/
│   │   ├── dashboards/         # StudentDashboard, ConsultantDashboard, AdminDashboard
│   │   ├── HomePage.jsx        # Landing page
│   │   ├── AboutPage.jsx       # Mission and team page
│   │   ├── PsychologistsListPage.jsx & PsychologistPage.jsx
│   │   ├── StoriesListPage.jsx & StoryPage.jsx
│   │   ├── PricingPage.jsx     # Real-time pricing plans
│   │   ├── ContactPage.jsx     # Support form
│   │   ├── PrivacyPage.jsx     # Privacy policy
│   │   └── LoginPage.jsx & SignupPage.jsx
│   ├── services/
│   │   ├── supabase.js         # Supabase client initialization
│   │   ├── db.js               # Centralized data store and real-time sync
│   │   └── auth.js             # Session management service
│   ├── App.jsx                 # Route definitions and analytics wrapper
│   └── main.jsx                # Application entry point
├── index.html                  # HTML entry template
├── package.json                # Dependencies and npm scripts
├── tsconfig.json               # TypeScript configuration
└── vercel.json                 # SPA rewrite rules for Vercel hosting
```

---

## 14. Installation & Setup

### Prerequisites
- Node.js (v18 or higher recommended)
- npm
- A Supabase project (optional; the app runs in local fallback mode if omitted)

### Local Setup Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Shaheerali66/HighonHealing.git
   cd HighonHealing
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables (optional for Supabase):**
   Create a `.env` file in the root directory and add your Supabase credentials:
   ```env
   VITE_SUPABASE_URL=your_supabase_project_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```
   *Do not commit your `.env` file or secret keys to version control.*

4. **Set up the database (if using Supabase):**
   Open your Supabase project's **SQL Editor**, paste the contents of `supabase/schema.sql`, and execute it to create tables, RLS policies, realtime publications, and initial pricing seed data.

5. **Run the development server:**
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser.

6. **Build for production:**
   ```bash
   npm run build
   ```

---

## 15. Live Website

- **GitHub Repository:** [https://github.com/Shaheerali66/HighonHealing](https://github.com/Shaheerali66/HighonHealing)
- **Vercel Deployment:** The project is configured for automatic production deployment on Vercel (`vercel.json`) from the `main` branch. You can access the active live URL from the Vercel project dashboard or the repository's **Deployments** section on GitHub.

---

## 16. Future Improvements

The following enhancements are planned or recommended for future versions and are not yet implemented:
- **Full Supabase Authentication:** Migrate `src/services/auth.js` from `localStorage` session handling to full Supabase Auth (`supabase.auth`) with email verification and password recovery.
- **Live Video & Audio Calling:** Integrate WebRTC or a third-party video SDK for in-browser counseling sessions.
- **Persistent Real-Time Messaging:** Connect student-counselor chat messages to a dedicated Supabase table with encryption and read receipts.
- **AI Enhancement with Safety Guardrails:** Upgrade the rule-based chatbot to an LLM-powered assistant with automated crisis detection and immediate helpline escalation.
- **Online Payment Integration:** Integrate local Pakistani payment gateways (such as JazzCash, Easypaisa, or bank cards) for automated PKR subscription billing.
- **Verified Media Uploads:** Enable profile photo uploads for counselors and consented story images via Supabase Storage.
