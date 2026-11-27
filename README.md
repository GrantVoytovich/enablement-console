# Enablement console

An internal console for moving AI use cases from first idea to measured impact, through five stages: **Intake → Analyze → Build & Test → Train → Measure**.

Single-file front-end prototype (vanilla HTML/CSS/JS, no build step). Open `index.html` in a browser.

## Pages

- **Overview** — stat cards, an hours-saved area chart, a pipeline donut, and recent activity.
- **Use cases** — stage/team filters with a table and kanban board view.
- **Use case detail** — a five-stage stepper, per-stage data, a key-facts panel, and a "move to next stage" action.
- **Prompt library** — reusable prompts with pass/fail checks, model comparison, and a leaderboard.
- **Training**, **Reports**, **Members**, **Settings**.
- Command menu (Ctrl/Cmd-K) and a responsive mobile layout.

## Notes

Prototype with example data. Actions like "Run tests", "Move to…", and "Save key" update the UI but are not wired to a backend.

Fonts are loaded from Google Fonts; everything else is inline, so the page works offline once fonts are cached.
