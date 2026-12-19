# StudySprint — Smart Study Planner

I built **StudySprint** for the **IAIB 2026 (BUILD - Education)** problem statement. It is a simple, browser-based personal study tracker designed to help students see where their study time goes, spot weaker or neglected subjects, and stay on track with a weekly study-hours goal. Everything runs directly in the browser with no login or backend server required.

## Live Demo & Video
* **Live App:** [Insert your live deployed link here] *(Opens directly in incognito with no sign-up)*
* **Demo Video:** [Insert your 2–3 minute Unlisted YouTube or Google Drive link here]

## Screenshots
* **Dashboard (Desktop):** ![Dashboard Screenshot](./screenshots/dashboard.png)
* **Mobile View:** ![Mobile Screenshot](./screenshots/mobile.png)

## Features I Built
* **F1 — Add a Study Session:** A validated form to log new sessions while rejecting blank fields, negative numbers, or impossible dates. Each log records:
  * **Date:** The date of the study session
  * **Subject:** The subject studied
  * **Minutes Studied:** A positive number of minutes
  * **Confidence:** A rating from 1 to 5
* **F2 — Saved History:** Shows all saved records sorted newest first. Data is saved locally in the browser (`localStorage`), so nothing is lost on refresh or when reopening the page.
* **F3 — Edit & Delete:** Allows correcting or removing any entry, immediately updating dashboard totals, charts, progress bars, and alerts.
* **F4 — Filter & Search:** Lets users filter study logs by subject/category and date range, or search to find specific entries easily.
* **F5 — Weekly Goal & Dashboard:** Users can set a weekly study-hours target and track:
  * Total hours studied in the last 7 days (today and the 6 days before it)
  * Study time per subject (visual chart)
  * Weakest subject based on the lowest recorded confidence
  * Progress bar toward the weekly goal
* **F6 — Smart Alerts:** Dynamic messages that update automatically as records change, including:
  * Inactivity reminders (e.g., *"You haven't studied Science for 3 days. Time to revise it!"*)
  * Weekly target gap reminders (e.g., *"You're 7 hours short of this week's target."*)

## Bonus Features
*(Delete any line below that you did not build)*
* Exam countdown
* Focus timer
* Study streak / revision reminders
* AI study coach suggestions based on dashboard data

## How I Use It (Example Journey)
1. I set a goal of **10 study hours per week**.
2. I log a session: **Maths · 45 minutes · Confidence 3**.
3. If I haven't studied **Science** for 3 days, the dashboard alerts me to revise it.
4. Adding, editing, or deleting a session updates my weekly progress, subject chart, and alerts right away.

## Tools, Libraries & AI Used
* **Frontend:** React, Vite, TypeScript
* **Styling:** Tailwind CSS, PostCSS
* **Code Quality:** ESLint
* **Storage:** Browser `localStorage`
* **App Builder / AI Tools:** [List the exact tools you used, e.g., Bolt.new, Gemini]

## Running Locally
1. Clone this repository:
   ```bash
   git clone [https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git](https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git)
