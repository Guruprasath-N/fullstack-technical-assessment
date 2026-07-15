# Candidate Bug Report

**Candidate Name:** [Your Name]  
**Date:** [Date]  
**Position:** [Job Title]

---

## Instructions

For every bug you discover and fix during this assessment, please duplicate the template below.

**Important:** Please describe the **Symptom** and your **Fix Summary** in simple, plain English. You may include technical details in the "Code/Technical Details" section for the engineering team to review later. 

**Note:** Please copy this template format into a new **Google Doc** and share the link as part of your final submission.

---

### Bug #1

- **Feature/Page Affected:** Backend Setup (package.json)
- **Symptom (Plain English):** Running `npm run seed` failed with a "Cannot find module 'database/seed.js'" error.
- **Fix Summary (Plain English):** I updated the `seed` script in `package.json` to point to the correct Knex seed runner command.
- **Code/Technical Details:** Changed `"seed": "node database/seed.js"` to `"seed": "knex seed:run"` in `package.json`.

---

### Bug #2

- **Feature/Page Affected:** Backend Setup (package.json)
- **Symptom (Plain English):** Running `npm run dev` failed because the command `concurrently` was not recognized.
- **Fix Summary (Plain English):** I installed `concurrently` as a development dependency.
- **Code/Technical Details:** Ran `npm install -D concurrently`.

### Bug #3

- **Feature/Page Affected:** Backend Setup (.env)
- **Symptom (Plain English):** The backend failed to start with an "address already in use :::3001" error, and it was running on the wrong port according to the instructions.
- **Fix Summary (Plain English):** I changed the PORT variable in the `.env` file from 3001 to 3000 to match the expected configuration.
- **Code/Technical Details:** Updated `PORT=3000` in `.env`.

---

### Bug #4

- **Feature/Page Affected:** All pages — Login, Register, Movie, Actor, Producer (Frontend API URL)
- **Symptom (Plain English):** Clicking any Submit button on any form showed a "Something went wrong" error toast. No API call ever succeeded.
- **Fix Summary (Plain English):** The frontend was configured to call the backend at the wrong port (3001) and was also missing the `/api` path prefix that all backend routes use. I corrected the `VITE_APP_API_URL` in `client/.env`.
- **Code/Technical Details:** Changed `VITE_APP_API_URL=http://localhost:3001` to `VITE_APP_API_URL=http://localhost:3000/api` in `client/.env`.

---

### Bug #5

- **Feature/Page Affected:** All API calls (Frontend HTTP Service)
- **Symptom (Plain English):** Even after fixing the URL, POST requests with JSON body (like Login and Register) would fail because the `Content-Type: application/json` header was being stripped.
- **Fix Summary (Plain English):** The Axios request interceptor was overwriting all headers with a new object, which removed the `Content-Type` header set in the instance defaults. I fixed it to only add the Authorization token without replacing the other headers.
- **Code/Technical Details:** Fixed the interceptor in `client/src/services/httpServices.js` to set `config.headers["Authorization"]` directly instead of replacing the entire `headers` object.

---

### Bug #6

- **Feature/Page Affected:** Producers page — Search by name
- **Symptom (Plain English):** Searching for a producer by name never returned matching results; the search filter was silently ignored.
- **Fix Summary (Plain English):** There was a typo in the service function — the field was misspelled as `naame` (double 'a') which meant the correct `name` field was intentionally set to `undefined`, so the server never received a name to filter by.
- **Code/Technical Details:** Fixed `naame: data.name, name: undefined` → `name: data.name` in `GetProducers` in `client/src/services/Index.js`.

---

### Bug #7

- **Feature/Page Affected:** All protected routes — Actors, Movies, Producers (Backend Auth Middleware)
- **Symptom (Plain English):** After logging in successfully, any page that loads data (actors list, movies list, producers list) failed silently or returned "Invalid or expired token". The backend was rejecting every valid token immediately after it was issued.
- **Fix Summary (Plain English):** The token expiry check in the backend auth middleware was using the system's timezone offset in the calculation, which caused it to subtract ~5.5 hours from the token's expiry time. This made all tokens appear already expired the moment they were created. I removed this incorrect manual check since `jwt.verify()` already handles expiry correctly on its own.
- **Code/Technical Details:** Removed the faulty manual expiry check using `new Date().getTimezoneOffset() * 60000` from `src/middleware/authMiddleware.js` (lines 19–26). The correct `jwt.verify()` call on line 28 was already present and sufficient.

---

### Bug #8

- **Feature/Page Affected:** Movies page — Pagination
- **Symptom (Plain English):** The first page of movies was always empty. Only starting from the second page did movies appear, and the results were always offset by one full page.
- **Fix Summary (Plain English):** The page offset calculation was wrong — it multiplied `page * limit` instead of `(page - 1) * limit`. For page 1 with limit 10, it was skipping the first 10 records instead of starting at 0.
- **Code/Technical Details:** Changed `const offset = page * limit` → `const offset = (page - 1) * limit` in `src/controllers/movieController.js` (line 12).

---

_(Copy and paste the template block above for additional bugs)_
