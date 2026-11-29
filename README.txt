================================================================================
HIGH ON HEALING - COMPLETE PROJECT DOCUMENTATION
================================================================================

1. PROJECT INTRODUCTION
--------------------------------------------------------------------------------

1.1 Project Name
High on Healing

1.2 Project Purpose
High on Healing is an online mental health support and counseling web
platform. Its main purpose is to give university students and young adults a
private, affordable, and easy-to-use space to talk about stress, anxiety,
academic pressure, and emotional well-being.

1.3 Problem Statement
Many students and young people experience mental health challenges such as
exam stress, panic attacks, burnout, sleep trouble, and social anxiety.
However, they often avoid getting help because:
- Traditional private counseling is expensive for students.
- Social stigma and fear of judgment stop people from visiting clinics.
- Academic and work schedules make daytime in-person visits difficult.
- Immediate emotional guidance is hard to find late at night or during sudden
  stressful moments.

1.4 Proposed Solution
High on Healing solves these problems by offering an online-first platform that
connects users with psychology graduates from Higher Education Commission
(HEC) recognized universities working under professional supervision. It also
provides affordable monthly subscription plans, a 24/7 automated support
chatbot for immediate coping tips, and role-based dashboards for students,
counselors, and administrators.

1.5 Target Audience
- Primary Audience: University and college students in Pakistan who need
  affordable, confidential mental health support.
- Secondary Audience: Young working professionals dealing with work stress,
  counselors/psychology graduates offering supervised sessions, and platform
  administrators managing operations.

1.6 Project Objectives
- Provide confidential online mental health counseling at student-friendly
  prices starting from PKR 500 per month.
- Maintain a single, centralized directory of approved psychologists across the
  public website and dashboards.
- Offer 24/7 immediate self-help guidance through a built-in chatbot.
- Enable real-time synchronization so administrative changes (such as pricing
  updates or counselor approvals) appear across the platform immediately.
- Give students, counselors, and administrators separate dashboards tailored
  to their needs.


2. PROJECT BASICS
--------------------------------------------------------------------------------

2.1 What is High on Healing?
High on Healing is a web-based mental health support platform. Visitors can
learn about available counselors, read personal recovery stories, view monthly
pricing plans, and sign up to book online or in-person counseling sessions.

2.2 Why Was It Developed?
It was developed as a student-focused mental health initiative to bridge the
gap between young people needing emotional support and qualified psychology
graduates who can offer affordable care under professional supervision.

2.3 How Does the Platform Work?
A visitor opens the website, explores counselor profiles and pricing plans, and
creates an account as a Student or Counselor. Once logged in, students use their
dashboard to chat with the 24/7 AI assistant, browse active counselors, book
appointments, and track their progress. Counselors manage their schedules and
students, while administrators oversee user accounts, counselor applications,
support queries, and pricing settings.

2.4 What Services Does It Provide?
- Supervised mental health counseling (Video Call, Phone Call, or Chat).
- 24/7 rule-based AI chatbot for breathing exercises, grounding techniques, and
  booking guidance.
- Progress and mood tracking views for students.
- Public educational and community pages, including Healing Stories and
  detailed psychologist profiles.

2.5 What Makes It Different From Other Platforms?
- Designed specifically around Pakistani university students and young adults,
  with pricing in Pakistani Rupees (PKR).
- Combines supervised psychology graduates from HEC-recognized universities with
  senior clinical panel leadership.
- Synchronizes public pages and internal dashboards in real time from a single
  centralized data source.


3. KEY FEATURES
--------------------------------------------------------------------------------

3.1 User Registration and Login (Implemented - Prototype Session Layer)
Users can register (/signup) and sign in (/login) by selecting a role
(Student, Counselor, or Admin). Currently, session state is stored in the
browser using localStorage (under key hoh_current_session).

3.2 Psychologist and Counsellor Profiles (Implemented - Synchronized)
The platform displays verified counselor profiles on the Homepage carousel, the
public Psychologists directory (/psychologists), individual profile pages
(/psychologists/:slug), the Student Dashboard, and the Admin Dashboard. Only
active and approved professionals appear publicly. Initial profile data in
src/data/psychologists.js is marked as demo seed content for replacement with
verified details.

3.3 Healing Stories (Implemented - Demo Content)
The Healing Stories section (/stories and /stories/:slug) presents personal
stories of students and young professionals describing where their struggles
started, what helped them, how they feel today, and their review. The data in
src/data/stories.js is clearly marked as demo content to be replaced with real,
consented stories.

3.4 Appointment and Consultation System (Implemented)
Students can book sessions with active counselors by choosing a session type
(Video Call, Phone Call, or Chat), date, and time. Booked sessions appear in
the Student Dashboard (My Sessions), Consultant Dashboard (Schedule), and Admin
Dashboard statistics (Sessions Today and Weekly Sessions Chart).

3.5 AI Chatbot (Implemented - Rule-Based)
An interactive chatbot component (AIChatbot) is available inside the Student
Dashboard and Consultant Dashboard. It responds 24/7 to keywords related to
greetings, stress, anxiety, depression, sleep issues, exams, and session
booking, and provides quick-action buttons.

3.6 Pricing and Subscription Plans (Implemented - Real-Time Synced)
Three monthly plans in PKR are available: Starter (PKR 500/month), Growth
(PKR 1500/month), and Premium Care (PKR 3000/month). Administrators can update
these prices from Admin Settings, and the new prices automatically appear on
both the Homepage and the Pricing page (/pricing). Automated online payment
checkout is not yet connected.

3.7 Mental Health Progress Tracking (Implemented - Student View & DB Schema)
The Student Dashboard includes a Progress tab to view mood scores and wellness
activity. A corresponding student_progress table exists in the database schema.

3.8 Real-Time Data Synchronization (Implemented)
Updates to psychologists, pricing plans, sessions, user accounts, counselor
approvals, and support queries synchronize automatically across open tabs and
sessions without requiring a manual page reload.

3.9 Other Existing Features
- Public Contact Form (/contact) connected directly to the Admin Queries tab.
- Privacy Policy page (/privacy) explaining data handling and confidentiality.
- PsychAvatar component for consistent profile pictures and fallback initials.


4. USER ROLES AND DASHBOARDS
--------------------------------------------------------------------------------

4.1 Student Role (/dashboard/student)
- Permissions: Read active psychologists, book and view own sessions, submit
  support queries, access AI Chat, and view own progress. Cannot edit public
  pricing or approve counselors.
- Dashboard Tabs and Responsibilities:
  1. Consultants: Browse and filter active counselors and start booking.
  2. My Sessions: View upcoming, completed, or cancelled appointments.
  3. Messages: Interface for communicating with counselors (prototype UI).
  4. Progress: View mood tracking and wellness progress.
  5. AI Chat: Use the 24/7 automated support chatbot.

4.2 Counselor / Consultant Role (/dashboard/consultant)
- Permissions: View and update assigned sessions, manage own profile details,
  view assigned students, and access AI Chat.
- Dashboard Tabs and Responsibilities:
  1. Schedule: View booked sessions and update session status.
  2. Students: View list of students they are working with.
  3. Messages: Interface for student communication (prototype UI).
  4. Earnings: Summary view of session earnings (demo/prototype UI).
  5. Profile: View and update counselor profile information.
  6. AI Chat: Access the automated support chatbot.

4.3 Administrator Role (/dashboard/admin)
- Permissions: Full management access over users, counselor approvals, public
  psychologist visibility, support queries, and pricing plans.
- Dashboard Tabs and Responsibilities:
  1. Overview: View real-time statistics (Total Students, Active Counselors,
     Sessions Today, Pending Reviews), Weekly Sessions Chart, and Recent
     Activity log.
  2. Users: View registered students and counselors and manage account status.
  3. Approvals: Review pending counselor applications and approve or reject
     them. Approving a counselor adds them to the active public directory.
  4. Queries: Read incoming support queries, send replies, and mark them as
     resolved.
  5. Settings: Update monthly prices (PKR) for Starter, Growth, and Premium
     Care plans.
- Note: AI Chat is intentionally removed from the Admin Dashboard.


5. TECHNOLOGY STACK
--------------------------------------------------------------------------------

- Frontend: React (v19/compatible via Vite) - Builds interactive user
  interfaces using reusable components.
- Build Tool: Vite (v8.0.10) - Provides a fast local development server and
  bundles code for production.
- Routing: React Router DOM (v7.14.2) - Handles navigation between public
  pages, dynamic profile pages, login/signup, and dashboards without full page
  reloads.
- Programming Languages: JavaScript (JSX) for application logic and UI
  components, TypeScript (v6.0.2) for type checking during builds, CSS for
  styling, and SQL (PostgreSQL) for database schema and security rules.
- Styling and Animations: Vanilla CSS (custom design tokens, responsive grids,
  and glassmorphic cards) and Framer Motion (v12.38.0) for smooth entrance and
  scroll animations.
- Icons: React Icons (v5.6.0) - Provides consistent vector icons across menus,
  buttons, and dashboards.
- Backend and Database: Supabase (@supabase/supabase-js v2.119.2) - Provides a
  hosted PostgreSQL database, Row Level Security (RLS), and real-time data
  subscriptions.
- Authentication: Custom client-side session service (src/services/auth.js)
  using browser localStorage alongside Supabase user profile schemas.
- APIs: Supabase Auto-Generated REST and Realtime APIs accessed through the
  official Supabase JavaScript client.
- AI Integration: Client-side rule-based keyword matching engine inside
  src/components/AIChatbot.jsx (no external paid LLM API is required).
- Real-Time Data Synchronization: Supabase Realtime (PostgreSQL logical
  replication) paired with the browser BroadcastChannel API (hoh_realtime_bus)
  and localStorage fallback.
- Hosting and Deployment: Vercel (configured with vercel.json for Single Page
  Application routing) plus Vercel Analytics (@vercel/analytics) and Vercel
  Speed Insights (@vercel/speed-insights).
- Version Control: Git and GitHub.
- Development Tools: Node.js, npm, and TypeScript compiler (tsc).


6. TECHNICAL BASICS
--------------------------------------------------------------------------------

6.1 Frontend and Backend
The frontend is everything the user sees and clicks in the browser (buttons,
forms, cards, and dashboards built with React and CSS). The backend is the
server-side system that stores data and enforces rules (handled here by
Supabase PostgreSQL and the service layer in src/services/).

6.2 Database
A database is an organized place to store information permanently so it is not
lost when the browser closes. High on Healing uses PostgreSQL (via Supabase)
for cloud storage and browser localStorage as an automatic local fallback.

6.3 API (Application Programming Interface)
An API is a messenger that lets the frontend talk to the database. Instead of
writing raw network requests manually, the app uses the Supabase client library
to send and receive data safely.

6.4 Authentication and Authorization
Authentication verifies who a user is (logging in with email and role).
Authorization controls what that user is allowed to see or change (for example,
only an Admin can change pricing plans or approve counselors).

6.5 CRUD Operations
CRUD stands for Create, Read, Update, and Delete:
- Create: Booking a new session, registering a user, submitting a query.
- Read: Viewing psychologist profiles, pricing plans, or dashboard stats.
- Update: Changing plan prices, resolving a support query, updating a session.
- Delete / Deactivate: Removing or deactivating records from admin views.

6.6 Client-Server Communication
When a user opens a page, the browser (client) requests data from Supabase
(server) over HTTPS. If Supabase is not configured locally, the data service
reads from localStorage so the app still works.

6.7 Real-Time Synchronization
Normally, a web page only shows new data after you refresh it. Real-time
synchronization pushes changes automatically to all open screens as soon as
data changes in the database or another browser tab.

6.8 Responsive Design
Responsive design means the layout automatically adjusts to look clean on
desktops, tablets, and mobile phones using flexible CSS grids and media
queries.

6.9 AI Integration
AI integration here means embedding an automated conversational assistant that
recognizes user concerns (like stress or exam anxiety) using pattern matching
and gives immediate, structured self-help tips.

6.10 Cloud Hosting
Cloud hosting runs the built website on remote servers (Vercel) so anyone can
access it on the internet 24/7 without needing a personal computer turned on.


7. SYSTEM ARCHITECTURE
--------------------------------------------------------------------------------

High on Healing follows a layered Single Page Application (SPA) architecture:

1. Presentation Layer (src/pages/ and src/components/):
   Public pages, authentication pages, and three role-based dashboards render
   the UI. They do not hold separate copies of master data.
2. Routing Layer (src/App.jsx):
   Maps URLs (such as /, /psychologists/:slug, /stories/:slug, and
   /dashboard/admin) to the correct components and wraps public pages with the
   Navbar and Footer.
3. Service Layer (src/services/db.js, src/services/auth.js,
   src/services/supabase.js):
   Acts as the single source of truth. Components call functions in db.js to
   fetch data, perform updates, and subscribe to live changes.
4. Data & Sync Layer (Supabase PostgreSQL + BroadcastChannel + localStorage):
   When VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY are set, db.js connects to
   Supabase and listens to supabase_realtime updates. When running without
   Supabase credentials, it persists data in localStorage (hoh_central_db_v1)
   and broadcasts changes across tabs via BroadcastChannel (hoh_realtime_bus).


8. COMPLETE PROJECT WORKFLOW
--------------------------------------------------------------------------------

Step 1 - Registration and Login:
A user visits /signup or /login, enters their name, email, password, and
selects their role (Student, Counselor, or Admin). auth.js registers or looks
up the user in db.js and saves the active session.

Step 2 - Exploring Psychologists:
Visitors and students view active psychologists on /psychologists or in the
Student Dashboard. Clicking a profile opens /psychologists/:slug with full
credentials, specializations, languages, and session mode.

Step 3 - Booking an Appointment:
From the Student Dashboard (Consultants tab), a student selects an active
counselor, picks Video Call, Phone Call, or Chat, and chooses a date and time.
db.js saves the session and notifies connected dashboards.

Step 4 - AI Chatbot Interaction:
In the Student or Consultant Dashboard, the user opens the AI Chat tab and
types a message or clicks a quick-action button. AIChatbot.jsx matches
keywords and returns coping exercises or booking instructions.

Step 5 - Admin Management and Approvals:
An administrator logs into /dashboard/admin. In Overview, they see live counts
calculated directly from stored users, active psychologists, today's sessions,
and pending approvals. In Approvals, approving a pending counselor updates
their status and makes them visible across the platform. In Queries, the admin
replies to user messages from /contact and marks them resolved.

Step 6 - Real-Time Pricing Updates:
In Admin Dashboard -> Settings, the admin edits the PKR prices for Starter,
Growth, or Premium Care and saves. db.js updates the pricing store and emits
a real-time event, immediately updating the Pricing page and Homepage.


9. DATABASE STRUCTURE
--------------------------------------------------------------------------------

The PostgreSQL schema in supabase/schema.sql defines seven tables:

1. profiles
   - Purpose: Stores user accounts extending Supabase auth.users.
   - Key Fields: id (UUID, Primary Key), name, email (Unique), role
     (student, counselor, admin), status (Active, Inactive), created_at.

2. psychologists
   - Purpose: Master directory of counselors shown on public pages and
     dashboards.
   - Key Fields: id (Text, Primary Key), slug (Unique), name, title,
     credentials, affiliation, city, image, about, specializations (array),
     languages (array), session_mode, rating, sessions_count, status (Active,
     Inactive, Pending), created_at, updated_at.

3. pricing_plans
   - Purpose: Stores subscription plans and prices in PKR.
   - Key Fields: id (starter, growth, premium), name, price, period,
     description, features (array), cta, popular, color, updated_at.

4. sessions
   - Purpose: Stores counseling appointments between students and counselors.
   - Key Fields: id (UUID, Primary Key), student_id, student_name,
     counselor_id (Foreign Key referencing psychologists.id), counselor_name,
     type (Video Call, Phone Call, Chat), date, time, status (upcoming,
     completed, cancelled), created_at.

5. support_queries
   - Purpose: Stores contact form and user support messages.
   - Key Fields: id (UUID, Primary Key), from_name, from_email, from_role,
     subject, message, reply, status (open, resolved), created_at.

6. counselor_applications
   - Purpose: Stores pending counselor onboarding applications for admin
     review.
   - Key Fields: id (UUID, Primary Key), name, qualification, university,
     status (pending, approved, rejected), created_at.

7. student_progress
   - Purpose: Tracks student mood scores and AI interaction counts.
   - Key Fields: id (UUID, Primary Key), student_id (Unique), mood_score,
     ai_interactions_count, updated_at.

Relationships:
- profiles.id references auth.users(id) with cascade delete.
- sessions.counselor_id references psychologists(id) with cascade delete.


10. SECURITY AND PRIVACY
--------------------------------------------------------------------------------

- Row Level Security (RLS): Enabled on every table in supabase/schema.sql.
  - Public visitors can only read Active psychologists and public pricing plans;
    they cannot write or alter pricing or user records.
  - A helper function public.is_admin() checks if the logged-in user has the
    admin role before allowing administrative updates.
  - Students can view and insert their own sessions; counselors and admins can
    update session statuses.
- Sensitive Information Management:
  - Supabase URL and anonymous public key are stored in environment variables
    (VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY) and never committed to Git.
  - No private user passwords, API secrets, or real patient clinical notes are
    hardcoded in the repository.
- Privacy Policy:
  - Publicly documented at /privacy, committing to minimal data collection and
    strict confidentiality.
- Current Security Limitation:
  - Because src/services/auth.js currently uses browser localStorage for
    prototype login sessions rather than full Supabase Auth JWT verification,
    production deployments should enforce full Supabase Auth sign-in for
    strict server-side RLS enforcement.


11. PROJECT FOLDER STRUCTURE
--------------------------------------------------------------------------------

HighonHealing/
  index.html                 - Main HTML template and page metadata
  package.json               - Project dependencies and build/dev scripts
  tsconfig.json              - TypeScript configuration
  vercel.json                - Rewrite rules for SPA routing on Vercel
  README.md / README.txt     - Project documentation files
  public/                    - Static public assets (logo, stories placeholder)
  supabase/
    schema.sql               - PostgreSQL tables, RLS policies, realtime & seed
  src/
    App.jsx                  - Main router and analytics integration
    main.jsx                 - React application entry point
    App.css / index.css      - Global styles and CSS design variables
    assets/                  - Brand logo and static images
    components/
      Navbar.jsx / .css      - Top navigation bar
      Footer.jsx / .css      - Site footer
      PsychAvatar.jsx        - Avatar image with fallback initials
      PsychologistsCarousel.jsx / .css - Homepage psychologist slider
      AIChatbot.jsx / .css   - 24/7 keyword-based mental health chatbot
    data/
      psychologists.js       - Initial psychologist dataset (demo seed)
      stories.js             - Healing Stories dataset (demo content)
      stats.js               - Static reference data
    services/
      supabase.js            - Supabase client initialization
      db.js                  - Centralized database & real-time sync engine
      auth.js                - User session management
    pages/
      HomePage.jsx / .css    - Landing page
      AboutPage.jsx / .css   - Mission, supervision model, and team
      PsychologistsListPage.jsx / .css - Full counselor directory
      PsychologistPage.jsx / .css      - Individual counselor profile
      StoriesListPage.jsx / .css       - Healing Stories grid
      StoryPage.jsx / .css             - Individual story detail page
      PricingPage.jsx / .css           - Live-synced PKR pricing plans
      ContactPage.jsx / .css           - Support query submission form
      PrivacyPage.jsx / .css           - Privacy policy page
      LoginPage.jsx / SignupPage.jsx   - Authentication pages
      dashboards/
        StudentDashboard.jsx           - Student portal
        ConsultantDashboard.jsx        - Counselor portal
        AdminDashboard.jsx             - Administrator portal
        Dashboards.css                 - Shared dashboard styles


12. INSTALLATION AND SETUP
--------------------------------------------------------------------------------

12.1 Requirements
- Node.js (version 18 or newer)
- npm (Node Package Manager)
- Git
- A Supabase account and project (optional; local fallback works without it)

12.2 Installation Commands
1. Clone the repository:
   git clone https://github.com/Shaheerali66/HighonHealing.git
   cd HighonHealing

2. Install dependencies:
   npm install

12.3 Environment Variables (Optional for Supabase)
Create a .env file in the project root directory with:
   VITE_SUPABASE_URL=your_supabase_project_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

If these variables are not provided, the app automatically runs using
browser localStorage as its data store. Never commit .env to GitHub.

12.4 Database Setup (If Using Supabase)
Open the SQL Editor in your Supabase dashboard, copy the contents of
supabase/schema.sql, and run it to create all tables, RLS policies, realtime
publications, and initial pricing rows.

12.5 Run and Build Locally
- Start development server:
  npm run dev
  Then open http://localhost:5173 in your browser.

- Create production build (runs TypeScript check and Vite bundle):
  npm run build

- Preview production build locally:
  npm run preview


13. DEPLOYMENT
--------------------------------------------------------------------------------

- Version Control & Repository:
  Source code is hosted on GitHub at:
  https://github.com/Shaheerali66/HighonHealing.git

- Hosting & Continuous Deployment (Vercel):
  The repository is connected to Vercel. Every push to the main branch
  automatically triggers a production build (tsc && vite build) and deploys the
  updated site. The vercel.json file rewrites all routes to /index.html so
  client-side React Router links work on direct page refresh.

- Live Website URL:
  The live application is hosted on Vercel and linked directly to the main
  branch of the GitHub repository above. The active production URL can be
  accessed from the Vercel project dashboard or the Deployments tab of the
  GitHub repository.


14. CURRENT LIMITATIONS AND FUTURE IMPROVEMENTS
--------------------------------------------------------------------------------

14.1 Current Limitations & Incomplete Features
- Authentication Prototype: Login and signup currently rely on localStorage
  session state (src/services/auth.js) rather than full Supabase Auth tokens.
- Rule-Based AI Chatbot: The chatbot uses predefined keyword matching instead
  of an advanced generative AI model, so it cannot handle complex or nuanced
  conversations.
- Demo Content: Stories (src/data/stories.js) and initial psychologist entries
  (src/data/psychologists.js) contain placeholder/demo content without real
  uploaded profile photographs.
- Messaging, Video, and Payments: In-dashboard messaging and counselor earnings
  are currently prototype UI views; live video calling and real payment
  processing (JazzCash/Easypaisa/Cards) are not yet integrated.

14.2 Future Improvements
- Integrate full Supabase Auth with email verification, password reset, and
  server-verified JWT roles.
- Add WebRTC or a video SDK for live in-browser video and audio counseling
  sessions.
- Connect real-time encrypted messaging between students and counselors in
  Supabase.
- Upgrade the AI Chatbot with a supervised LLM API and automated crisis
  detection with emergency helpline escalation.
- Integrate local payment gateways for automated PKR subscription billing.
- Add image upload support via Supabase Storage for verified counselor photos.


15. CONCLUSION
--------------------------------------------------------------------------------

High on Healing brings together accessible design, supervised mental health
care, 24/7 automated guidance, and real-time platform management in a single
web application. By lowering financial and social barriers for students while
giving counselors and administrators clear tools to manage care, the platform
provides a strong foundation for confidential, scalable student mental health
support.

================================================================================
