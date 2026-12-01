StudyFlow — University Study Management App
StudyFlow is a clean, responsive university study management web app built with HTML, Tailwind CSS, and JavaScript. It helps students organize subjects, track daily tasks, schedule study sessions, write revision notes, monitor upcoming exams, and view progress charts with localStorage persistence.
Features
Dashboard: Displays today's date, welcome banner, summary stat cards (total subjects, today's tasks, completed tasks, upcoming exams), subject progress bars, and quick task checkboxes.
Subjects: Manage enrolled courses with teacher names, total topics, progress percentages, color tags, and a subject details modal.
Tasks / To-Do: Add, edit, delete, search, and filter tasks by status (All, Pending, Completed) with priority badges and completion checkboxes.
Study Planner: Schedule daily or weekly study sessions with subject, topic, date, and time slot, and mark sessions as done.
Notes: Create, edit, delete, and search subject-wise revision notes.
Exams: Track upcoming exam dates, times, and venues with automatic days-remaining countdown badges.
Progress: View task and study session completion stats, subject progress bars, and an interactive Chart.js bar chart.
Responsive Navigation: Sidebar navigation on desktop and a slide-out menu drawer on mobile, plus a Reset Demo Data button for easy project demonstrations.
Tech Stack
HTML5 — Semantic single-page structure
Tailwind CSS (CDN) — Clean, responsive styling
Vanilla JavaScript (ES6+) — State management, DOM rendering, and CRUD operations
Chart.js (CDN) — Subject progress bar chart
Lucide Icons (CDN) — Minimal UI icons
Browser localStorage — Client-side data persistence with pre-loaded sample data
How to Run
1. Download or clone this repository.
2. Open study_management_app.html (or index.html) directly in any modern web browser—no build step or backend server required.
Viva & Project Highlights
Zero Backend Complexity: Runs entirely in the browser using localStorage with a safe fallback to in-memory state.
Modular Code Organization: JavaScript is clearly structured into date helpers, sample data, state management, navigation, modals/toasts, and per-page renderers for
