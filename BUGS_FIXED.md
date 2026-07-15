# Tech Assessment - Bugs Found and Fixed

## Summary
Found and fixed **7 intentional bugs** across the frontend (React/Vite), backend (Node.js/Express), and database layers.

---

## Bug #1: CORS Origin Typo

- **Feature/Page Affected:** API Requests, Authentication
- **Symptom (Plain English):** API requests from the frontend were blocked with CORS errors. The browser console showed the CORS origin header contained "localhast:5173" instead of "localhost:5173", preventing communication between frontend and backend.
- **Fix Summary (Plain English):** Fixed the typo in the CORS configuration from "localhast" to "localhost" so the frontend and backend can properly communicate.
- **Code/Technical Details:** 
  - **File:** `src/app.js` (Line 15)
  - **Changed:** `origin: "http://localhast:5173"` → `origin: "http://localhost:5173"`

---

## Bug #2: Movie.findById() Filters by Wrong Column

- **Feature/Page Affected:** Movie Details Page
- **Symptom (Plain English):** When trying to view a movie by its ID, the API returned incorrect results or no results at all. The function was searching by producer_id instead of the movie id.
- **Fix Summary (Plain English):** Changed the database filter to use the correct "id" column instead of "producer_id" so movies can be retrieved by their unique identifier.
- **Code/Technical Details:**
  - **File:** `src/models/Movie.js` (Line 47)
  - **Changed:** `.where({ producer_id: id })` → `.where({ id })`

---

## Bug #3: Login Toast Message Function Called Incorrectly

- **Feature/Page Affected:** Login Page
- **Symptom (Plain English):** The success/error toast messages on the login page were not displaying correctly. The function was being called with two separate arguments instead of a single object.
- **Fix Summary (Plain English):** Corrected the function call to pass a single object with "message" and "type" properties, matching the expected function signature.
- **Code/Technical Details:**
  - **File:** `client/src/pages/auth/Login.jsx` (Lines 32, 38)
  - **Changed:** 
    - `showToast(res?.message || "Something went wrong", res.status)` 
    - → `showToast({ message: res?.message || "Something went wrong", type: "success" })`
    - `showToast(err.response?.data?.message || "Something went wrong", "error")`
    - → `showToast({ message: err.response?.data?.message || "Something went wrong", type: "error" })`

---

## Bug #4: Typo in Actor Error Message

- **Feature/Page Affected:** Edit Actor Page
- **Symptom (Plain English):** When loading an actor fails, an error message displays "Actor Not Fount" with a misspelled word "Fount" instead of "Found", appearing unprofessional to users.
- **Fix Summary (Plain English):** Corrected the typo in the error message string from "Fount" to "Found".
- **Code/Technical Details:**
  - **File:** `client/src/pages/actor/EditActor.jsx` (Line 45)
  - **Changed:** `"Actor Not Fount"` → `"Actor Not Found"`

---

## Bug #5: Register Form Missing Password Confirmation Validation

- **Feature/Page Affected:** Registration Page
- **Symptom (Plain English):** The registration form accepted and submitted passwords that didn't match, even though there's a "Confirm Password" field. Users could accidentally register with mismatched passwords.
- **Fix Summary (Plain English):** Added validation to check that the password and confirm password fields match before allowing form submission. If they don't match, a user-friendly error message is displayed.
- **Code/Technical Details:**
  - **File:** `client/src/pages/auth/Register.jsx` (Line 23)
  - **Added validation:**
    ```javascript
    if (password !== confirmPassword) {
      showToast({
        message: "Passwords do not match",
        type: "error",
      });
      return;
    }
    ```

---

## Bug #6: Movie Plot Field Not Editable

- **Feature/Page Affected:** Edit Movie Page
- **Symptom (Plain English):** When updating a movie, the plot field could not be modified. The backend code for handling the plot update was commented out, making it impossible to edit a movie's plot.
- **Fix Summary (Plain English):** Uncommented the line that handles plot updates, allowing the plot field to be edited along with other movie properties.
- **Code/Technical Details:**
  - **File:** `src/controllers/movieController.js` (Line 109)
  - **Changed:** Uncommented `if (plot !== undefined) dataToUpdate.plot = plot;`

---

## Bug #7: Missing Backend Root Route ("Cannot GET /")

- **Feature/Page Affected:** Server Startup / Base URL
- **Symptom (Plain English):** Accessing the backend directly at `http://localhost:3000/` resulted in a "Cannot GET /" error, making it seem like the server was broken or not configured correctly.
- **Fix Summary (Plain English):** Added a default route for the root path (`/`) to gracefully handle requests and return a "Backend Server is Running" message.
- **Code/Technical Details:**
  - **File:** `src/app.js` (Lines 29-32)
  - **Added:**
    ```javascript
    // Default Route
    app.get("/", (req, res) => {
      res.send("Backend Server is Running");
    });
    ```

---

## Testing
All bugs have been identified and fixed. The application should now:
- ✅ Allow frontend-backend communication without CORS errors
- ✅ Correctly retrieve movies by their ID
- ✅ Display login toast messages properly
- ✅ Show correctly spelled error messages
- ✅ Validate matching passwords during registration
- ✅ Allow editing of movie plot information
- ✅ Provide a default status message for the backend root URL

---

## Files Modified
1. `src/app.js` - CORS fix & Default root route
2. `src/models/Movie.js` - findById fix
3. `src/controllers/movieController.js` - Plot field fix
4. `client/src/pages/auth/Login.jsx` - Toast message fix
5. `client/src/pages/actor/EditActor.jsx` - Typo fix
6. `client/src/pages/auth/Register.jsx` - Password validation fix
7. `.env` - Backend port configuration
8. `client/.env` - Frontend API URL configuration
