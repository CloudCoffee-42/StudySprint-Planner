# StudySprint — Smart Study Planner

A browser-based personal study tracker built for the **IAIB 2026 (BUILD - Education)** problem statement. StudySprint helps students log daily study sessions, identify weaker or neglected subjects, and track progress toward a weekly study-hours goal—all without requiring a login or backend server.

## Live Demo & Video
* **Live App:** [Add your deployed app link here] *(No login required; opens in incognito)*
* **Demo Video (2–3 min):** [Add your Unlisted YouTube or Google Drive link here]

## Screenshots
*(Upload screenshots of your dashboard, log form, and mobile view to your repo and link them here)*
* Dashboard View: `![Dashboard](./screenshots/dashboard.png)`
* Mobile View: `![Mobile View](./screenshots/mobile.png)`

## Key Features
* **F1 — Add a Study Session:** Form to log sessions with validation to reject blank fields, negative numbers, or impossible dates. Fields logged:
  * **Date:** Date of the study session
  * **Subject:** The subject studied
  * **Minutes Studied:** Positive number of minutes
  * **Confidence:** Rating from 1 to 5
* **F2 — Saved History:** Displays all saved records (newest first). Data is stored locally in the browser (`localStorage`), so entries remain available after refreshing or reopening.
* **F3 — Edit & Delete:** Correct or remove any study session; dashboard totals, charts, progress bars, and smart alerts update immediately.
* **F4 — Filter & Search:** Filter logs by subject/category and date range, or search to find specific records quickly.
* **F5 — Weekly Goal & Dashboard:** Set a weekly study-hours target and view:
  * Total hours studied in the last 7 days (today and the 6 days before it)
  * Study time per subject (chart)
  * Weakest subject based on the lowest recorded confidence
  * Progress bar toward the weekly target
* **F6 — Smart Alerts:** Dynamic messages that update as your data changes, including:
  * Inactivity reminders (e.g., *"You haven't studied Science for 3 days. Time to revise it!"*)
  * Weekly target gap alerts (e.g., *"You're 7 hours short of this week's target."*)

## Optional Bonus Features Included
*(Remove any that you didn't build)*
* Exam countdown
* Focus timer
* Study streak or revision reminders
* AI study coach suggestions based on dashboard data

## Example User Journey
1. A student sets a goal of **10 study hours per week**.
2. They log: **Maths · 45 minutes · Confidence 3**.
3. If they haven't studied **Science** for 3 days, the dashboard alerts them to revise it.
4. Adding, editing, or deleting a session immediately updates their weekly progress, subject chart, and alerts.

## Tools, Libraries & AI Used
*(Per submission guidelines, list every tool, app builder, library, and AI tool used)*
* **Frontend Framework:** Vite, React, TypeScript
* **Styling:** Tailwind CSS, PostCSS
* **Linting:** ESLint
* **App Builder / AI Tools:** [e.g., Bolt.new, ChatGPT, Gemini — keep only what you actually used]
* **Storage:** Browser `localStorage` (no account or server required)

## Getting Started (Run Locally)
1. Clone this repository:
   ```bash
   git clone [https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git](https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git)
