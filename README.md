# CanSTEM AI Tutor (web app)

A prototype of a voice-first course tutor, built with Next.js and React. Students ask questions about a course by text or live voice, and answers draw on the files uploaded for that course.

**Status: prototype.** This is a separate experiment. It is not a live school system, and it is not part of CanSTEM's learning platform.

## Workspaces

- **Student:** course dashboard and a tutor page with chat, live voice, and optional read-aloud.
- **Teacher:** assigned courses, student lists, and course file uploads.
- **Admin:** users, courses, teacher assignments, enrollments, and course files.

## How it works

This repository holds only the web app. Sign-in, data, and every AI request go through a separate private API, which is not included here.

- **Course answers:** the app sends the question to the API. The API searches the course's uploaded files with OpenAI file search (vector stores) before it answers. If nothing relevant is found, it falls back to general help.
- **Live voice:** the browser opens a WebRTC session with the OpenAI Realtime API. The API creates the session and exchanges the connection offer, so the main OpenAI key stays on the server.

Main code: `src/app/student/courses/[courseId]/tutor/page.js` (chat and voice), `src/app/teacher/page.js`, `src/app/admin/page.js`, and `src/lib/api.js` (API client).

## Run locally

Requires Node.js 20.9 or later.

```bash
npm install
npm run dev
```

Open http://localhost:3000. Set `NEXT_PUBLIC_API_BASE_URL` in `.env.local` to the address of a running API. Without the API, the login page opens but sign-in, chat, and voice do not work.

```bash
npm run build
```

## Stack

Next.js (App Router), React, Tailwind CSS, WebRTC.
