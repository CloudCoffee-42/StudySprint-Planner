# Project memory

## Product intent & audience

- "StudySprint" — a study planner web app for students tracking study time, exams, and focus sessions.
- Dashboard shows per-subject study time (last 7 days) as a pie/donut chart with legend (subject, hours, %) and total weekly hours in center.
- "AI Coach" — a small roaming robot assistant overlay that floats slowly around the entire page, offering contextual study tips; acts as a friendly guide/motivator layer.

## Brand personality & voice

- Friendly, encouraging, productivity-focused; celebratory feedback on completing focus sessions.
- AI Coach speaks in a personable, motivational tone; tips are data-driven (based on real user progress).
- Cuteness is an explicit user priority for the coach's character design.

## Visual design & UX direction

- Vite + React + Tailwind, lucide-react icons, `@/` path alias.
- "Glass-card" card style throughout; supports dark mode.
- Bottom of dashboard uses a two-column layout for exam countdown and focus timer.
- Interactive charts with hover tooltips; colored slices per subject.
- Circular progress ring for the focus timer with start/pause/resume/reset and 25/45/60-min presets.
- AI Coach (cuteness-pass applied): teal/sky palette, chunky round body/head, big sparkly teal eyes with catchlights that blink, rosy blush cheeks, happy smile, heart on antenna plus gently pulsing heart on chest, flapping stubby wings, tiny feet; scales up on hover. Floats above content; movement is deliberately slow and calm — new destination every ~16s, each glide taking ~15s, gentle bobbing. Flips to face travel direction. Click opens dismissable speech bubble with contextual tip; respects `prefers-reduced-motion` (stays still).

## Decisions, constraints & rationale

- Pie chart chosen over bar chart for per-subject study time.
- Exams stored in browser (localStorage-style persistence); list supports add/delete; exams ≤7 days away highlighted in red.
- Timer presets fixed at 25/45/60 minutes.
- AI Coach tip logic derives from existing session/goal data (greets new users, celebrates weekly goal, reports hours remaining, suggests weakest subject) — no separate tip content store.
- Coach built with existing deps only; slow drift cadence + cute design chosen to feel calming rather than distracting; animation disabled/reduced for reduced-motion accessibility.

## Open questions & assumptions

- Charting is implemented with existing deps (no new chart libraries assumed installed).
- Exam data and settings are client-side only; no backend or auth is in place.
- Exact study-time data source (manual entry vs. tracked sessions) not yet clarified.
- Whether the slow 15s glide / 16s roam cadence is the right pace, and positioning bounds, may need tuning from feedback.