# Smart Campus Room Availability Checker

A small React + TypeScript web app for checking campus room availability using fictional booking data.
Built for AI-Driven Software Engineering Practice #14 (KBTU).

## Tech stack
React 18, TypeScript, Vite, Tailwind CSS, Vitest

## Setup
1. Install Node.js (v18 or newer)
2. Clone the repository:
   git clone https://github.com/Azamatkyzy24/smart-campus-practice-14.git
   cd smart-campus-practice-14
3. Install dependencies:
   npm install
4. Run the app:
   npm run dev

## Tests and checks
- Run tests: `npm test`
- Type check: `npm run typecheck`
- Lint: `npm run lint`

## Acceptance criteria
- AC1: start time is in the future
- AC2: duration is > 0 and ≤ 120 minutes
- AC3: overlapping bookings are unavailable
- AC4: blocked room is unavailable
- AC5: result is clear; bookings remain unchanged
- AC6: invalid inputs show understandable feedback

## Data
All bookings and rooms are fictional. No secrets or real user data are stored.