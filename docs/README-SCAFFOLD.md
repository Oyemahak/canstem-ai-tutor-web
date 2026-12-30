# canstem-ai-tutor-web

Early notes on the web app's structure. See the [main README](../README.md) for the current overview.

This repo contains the frontend (Next.js) UI: login page, student dashboard, course tutor page, teacher page, and admin page.

> Note: The first scaffold ran in "mock mode". The current code calls the separate private API (`canstem-ai-tutor-api`) for sign-in, course data, course-file answers, and live voice through the OpenAI Realtime API. It is a prototype, not a live school system.

---

## Tech Stack
- Next.js (App Router)
- React
- Mobile-first UI (voice-first tutor experience)
- Works with backend: `canstem-ai-tutor-api`

---

## Features
- Login page (sign-in through the API)
- Student dashboard (course cards)
- Tutor page
  - Voice UI (live voice over WebRTC, plus mic button + transcript + send)
  - Chat UI (messages)
  - Auto-read answer toggle (browser TTS)
- Teacher page (assigned courses, students, uploads)
- Admin page (courses, uploads, users, enrollments)
