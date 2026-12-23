# Employee Advocacy & Leaderboard App — AI Build Guide
<br>

Use this reusable prompt blueprint to build a gamified team leaderboard and reward tracker modeled after Visibill.
<br>

## 1. App Brief (Fill This In First)
- App Name: [e.g., Visibill]
- Tagline: [e.g., Post. Rank. Rise.]
- Target Activity: [e.g., Employee LinkedIn posts, comments, and shares]
- Target Audience: [e.g., Marketing teams, founders, and company employees]
- Reward Structure: [e.g., Individual point rankings plus a collective company prize progress bar]
- Visual Aesthetic: [e.g., Energetic, modern SaaS dashboard with clean cards, rank badges, and progress bars]
<br>

## 2. Core Layout & UI Components
- Header: Display the app name, tagline, and a quick button to log a new post or activity.
- Company Prize Progress Bar: Show a visual progress bar at the top tracking total team points toward the next unlocked reward.
- Live Leaderboard: Display ranked team members with avatars, point totals, post counts, and top-three badges.
- Wall of Fame: A dedicated showcase section highlighting top-performing posts or standout employee contributions.
- Activity Submission Modal: A simple form where team members paste their post link or select an activity type to earn points.
<br>

## 3. Gamification & Data Logic
- Point Rules: Assign clear point values for different actions (for example, publishing an original post vs. commenting or resharing).
- Real-Time Updates: Automatically recalculate individual ranks and the collective company prize bar whenever a new entry is logged.
- Database & Auth (Optional): Support simple team login and persistent storage (such as Supabase) so company rankings save across sessions, or run with sample demo data for quick previews.
<br>

## 4. Instructions for the AI Builder
1. Read the App Brief above and propose the point system, database tables, and screen layout before generating code.
2. Pre-populate the leaderboard, Wall of Fame, and prize bar with realistic sample data so the dashboard looks active immediately.
3. Make the dashboard responsive so employees can log posts and check rankings from both desktop and mobile.
