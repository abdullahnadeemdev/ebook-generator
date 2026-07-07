# CHANGE.md — Code Quality Improvement Plan

This document lists every improvement identified in the codebase, ordered by severity and impact. Items are grouped by category and prioritized from most critical (production-breaking) to lowest (quality-of-life polish).

---

## TIER 1 — CRITICAL BUGS (Will break the app in production)

### 1. Fix password hashing middleware never executes
**File:** `backend/models/User.js:38`
**Bug:** `next` is referenced as a value, not called as a function — `next` vs `next()`.
**Impact:** The pre-save hook silently exits without hashing the password, so every new user's password is stored in plain text. This is a data security disaster.
**Fix:** Change `next;` to `next();` on line 38.

---

### 2. Fix assignment operator used instead of comparison in axios interceptor
**File:** `frontend/src/utils/axiosInstance.js:35`
**Bug:** `if ((error.response.status = 500))` — the `=` assigns 500 to `status` instead of comparing. The condition is always truthy.
**Impact:** Every API error is silently swallowed and reported as a 500, even 401 (unauthorized) and 404 (not found). Auth redirects and error messages are completely broken.
**Fix:** Change `= 500` to `=== 500`.

---

### 3. Fix email field not actually required in database
**File:** `backend/models/User.js:12`
**Bug:** `requiredL: true` — typo, Mongoose ignores unknown schema keys.
**Impact:** Users can register without an email address; the uniqueness index cannot enforce uniqueness on missing fields properly.
**Fix:** Change `requiredL` to `required`.

---

### 4. Fix drag-and-drop chapter IDs always undefined
**File:** `frontend/src/components/editor/ChapterSidebar/index.jsx:26–28`
**Bug:** Arrow function body without `return` — `chapter.id || \`new-${index + 1}\`` produces nothing.
**Impact:** `chapterIds` is `[undefined, undefined, ...]`, so `indexOf` always returns `-1`, completely breaking chapter drag-and-drop reordering.
**Fix:** Add `return` before `chapter.id || ...`, or convert to implicit return: `(chapter, index) => chapter.id || \`new-${index + 1}\``.

---

### 5. Fix `oven` typo crashing drag-and-drop
**File:** `frontend/src/components/editor/ChapterSidebar/index.jsx:35`
**Bug:** `chapterIds.indexOf(oven.id)` — `oven` is undefined; it should be `over`.
**Impact:** Every chapter drag throws a `ReferenceError: oven is not defined`, making reordering completely unusable.
**Fix:** Change `oven.id` to `over.id`.

---

### 6. Fix chapter deletion not updating selected index
**File:** `frontend/src/pages/EditorPage/index.jsx:97–99`
**Bug:** `prevIndex >= index ? Math.max(0, prevIndex - 1) : prevIndex;` — no `return` statement inside the updater function.
**Impact:** After deleting a chapter, the selected index is always set to `undefined`, causing the editor to show nothing or crash trying to access `book.chapters[undefined]`.
**Fix:** Add `return` before the ternary expression.

---

### 7. Fix logout not redirecting the user
**File:** `frontend/src/context/AuthContext.jsx:63`
**Bug:** `Navigate("/")` calls the `Navigate` component as a function — it does nothing outside JSX.
**Impact:** After logout, the user's tokens are cleared but they remain on the same page, still seeing authenticated UI with no session. They must manually navigate away.
**Fix:** Import and call `useNavigate()` hook inside the provider: `const navigate = useNavigate(); ... navigate("/");`.

---

### 8. Fix `handleChapterChange` reading from wrong event property
**File:** `frontend/src/pages/EditorPage/index.jsx:72`
**Bug:** `const { name, value } = e.trigger;` — `e.trigger` is always `undefined`; the correct property is `e.target`.
**Impact:** Every keystroke in the chapter editor crashes with `TypeError: Cannot destructure property 'name' of undefined`.
**Fix:** Change `e.trigger` to `e.target`.

---

### 9. Fix module-level PDF document instantiation in export controller
**File:** `backend/controller/exportController.js:18`
**Bug:** `const doc = new PDFDocument()` is called at module load time, not per request. PDFKit streams are single-use.
**Impact:** After the first PDF export request, the shared `doc` instance is in a finished/closed state. Every subsequent request silently fails or produces a corrupt PDF.
**Fix:** Move `new PDFDocument(...)` inside the route handler function, creating a fresh instance per request.

---

### 10. Fix typos in HTTP export response headers
**File:** `backend/controller/exportController.js` (DOCX export handler)
**Bug:** `res.setHeader("COntent-Type", ...)` and `res.setHeader("Content-Dispositon", ...)` — both header names are misspelled.
**Impact:** The browser never receives correct content type or disposition headers, so the file downloads as a raw binary blob with no name or type, often unrecognized.
**Fix:** Correct to `Content-Type` and `Content-Disposition`.

---

### 11. Fix filename sanitization regex is inverted
**File:** `backend/controller/exportController.js` (filename construction)
**Bug:** `book.title.replace(/^[a-zA-Z0-9]/g, "-")` — the `^` inside `[]` is a negation anchor only outside a character class; here it means "starts with", not "is not alphanumeric".
**Impact:** Filenames with special characters are not sanitized; alphanumeric characters get replaced with dashes instead.
**Fix:** Change to `/[^a-zA-Z0-9\s]/g` to replace non-alphanumeric characters.

---

### 12. Fix `"applicatio/pdf"` MIME type typo
**File:** `backend/controller/exportController.js` (PDF export handler)
**Bug:** `res.setHeader("Content-Type", "applicatio/pdf")` — truncated MIME type.
**Impact:** Browser does not recognize the response as a PDF, treats it as an unknown binary and may refuse to open it.
**Fix:** Change to `"application/pdf"`.

---

### 13. Fix `download` attribute typo on export links
**File:** `frontend/src/pages/EditorPage/index.jsx:200, 224`
**Bug:** `link.setAttribute("downlaod", ...)` — `downlaod` is not a recognized attribute, so the browser ignores it.
**Impact:** Both PDF and DOCX exports trigger navigation instead of downloading, replacing the current page with a binary stream.
**Fix:** Change both instances to `"download"`.

---

## TIER 2 — SECURITY VULNERABILITIES

### 14. Restrict CORS to known origins
**File:** `backend/server.js:23`
**Bug:** `app.use(cors())` allows all origins with no restrictions.
**Impact:** Any website on the internet can make authenticated requests to this API using a logged-in user's session, enabling CSRF-style attacks.
**Fix:** 
```js
app.use(cors({ origin: process.env.CLIENT_ORIGIN, credentials: true }));
```
Add `CLIENT_ORIGIN=http://localhost:5173` to `.env`.

---

### 15. Remove password field from auth middleware query
**File:** `backend/middlewares/authMiddleware.js:16`
**Bug:** `User.findById(decoded.id).select("+password")` fetches the password hash on every authenticated request.
**Impact:** Password hash lives in `req.user` across every request handler and any middleware that logs or serializes `req.user` would expose it.
**Fix:** Remove `.select("+password")` — password is already `select: false` on the schema.

---

### 16. Sanitize markdown before rendering as HTML
**File:** `frontend/src/components/editor/ChapterEditorTab/index.jsx`
**Bug:** `dangerouslySetInnerHTML={{ __html: formatMarkdown(content) }}` renders unsanitized user content.
**Impact:** Stored XSS attack — a malicious book chapter containing `<script>` tags or event handler attributes executes arbitrary JavaScript when the editor tab is opened.
**Fix:** Install `dompurify` and wrap the output: `DOMPurify.sanitize(formatMarkdown(content))`.

---

### 17. Add rate limiting to AI and auth endpoints
**File:** `backend/server.js`
**Missing:** No rate limiting middleware present.
**Impact:** The AI generation endpoint can be called thousands of times, incurring large Gemini API bills. Auth endpoints are vulnerable to brute-force password attacks.
**Fix:** Install `express-rate-limit` and apply limits:
```js
import rateLimit from "express-rate-limit";
app.use("/api/ai", rateLimit({ windowMs: 60_000, max: 10 }));
app.use("/api/auth", rateLimit({ windowMs: 60_000, max: 20 }));
```

---

### 18. Validate environment variables at startup
**File:** `backend/server.js`
**Missing:** No check that `MONGO_URI`, `SECRETKEY`, `GEMINI_API_KEY` are defined before the server starts.
**Impact:** The server starts silently with `undefined` secrets. JWT signing uses `undefined` as the secret (accepts any token), and DB connections fail only on first request.
**Fix:** Add a startup guard:
```js
const REQUIRED_ENV = ["MONGO_URI", "SECRETKEY", "GEMINI_API_KEY"];
REQUIRED_ENV.forEach(key => { if (!process.env[key]) throw new Error(`Missing env: ${key}`); });
```

---

### 19. Add `.gitignore` for `.env` files
**Missing:** Confirm `.env` is excluded from version control to prevent secret leaks.
**Fix:** Ensure `.env` is in root `.gitignore`. Add an `.env.example` file with all required keys (blank values) so developers know what to configure.

---

## TIER 3 — FUNCTIONAL BUGS (Feature works incorrectly)

### 20. Fix `isLoading` initial state never set to `true`
**File:** `frontend/src/pages/EditorPage/index.jsx:32`
**Bug:** `const [isLoading, setIsLoading] = useState(false)` — loading starts as false, so `if (isLoading || !book)` shows "Loading Editor..." only until the state updates.
**Impact:** On first render, before the fetch completes, `book` is `null` and `isLoading` is `false`, so the check `!book` catches it — but a race condition can cause a flash of broken UI if the component re-renders for another reason before `book` is set.
**Fix:** Initialize to `useState(true)` to guarantee the loading state is correct until `fetchBook` runs.

---

### 21. Fix `unused import` of `Children` from React
**File:** `frontend/src/context/AuthContext.jsx:6`
**Bug:** `Children` is imported from `react` but never used.
**Impact:** Minor bundle bloat; more importantly signals that code was written without linting enabled and imports are not being reviewed.
**Fix:** Remove `Children` from the import.

---

### 22. Fix `unused import` of `useReducer` and `useRef` in EditorPage
**File:** `frontend/src/pages/EditorPage/index.jsx:1`
**Bug:** `useReducer` is imported but never used.
**Fix:** Remove unused imports.

---

### 23. Fix `EditorPage` component exported as `index` (anonymous default)
**File:** `frontend/src/pages/EditorPage/index.jsx:28`
**Bug:** `const index = () => {` — component named `index`, not `EditorPage`.
**Impact:** React DevTools shows `<index>` instead of `<EditorPage>`. Stack traces in errors are unhelpful. React's hot-module reloading can also behave unpredictably with unnamed components.
**Fix:** Rename to `const EditorPage = () => {` and update `export default EditorPage`.

---

### 24. Connect Profile page to real auth and API
**File:** `frontend/src/pages/ProfilePage/index.jsx`
**Bug:** Hardcoded name/email (`"Abdullah Nadeem"`, `"abdullah@example.com"`), fake `setTimeout` save, and `handleLogout` only shows a toast with no actual logout logic.
**Impact:** The Profile page is entirely non-functional — users cannot view or update their real profile, and the "Sign Out" button does nothing.
**Fix:** 
- Use `useAuth()` context to populate `userData` from real session.
- Call a `PUT /api/auth/profile` endpoint (to be added) on save.
- Call `logout()` from `useAuth()` in `handleLogout`.

---

### 25. Fix console.log debug statements left in production code
**Files:**
- `frontend/src/pages/EditorPage/index.jsx:64` — `console.log("book", book)`
- `frontend/src/pages/EditorPage/index.jsx:183` — `console.log(error?.response?.data)`
- `frontend/src/components/editor/ChapterSidebar/index.jsx:29` — `console.log(chapterIds)`
**Impact:** Exposes internal book data and error structures in browser DevTools. Unprofessional; should never reach production.
**Fix:** Remove all `console.log` calls. Use `console.error` only for genuine error reporting, and only in development (gate behind `import.meta.env.DEV`).

---

### 26. Fix toast.error called with wrong signature
**File:** `frontend/src/pages/EditorPage/index.jsx:122`
**Bug:** `toast.error("Failed to save changes", error?.response?.data?.message)` — the second argument to `toast.error` is an options object, not a string.
**Impact:** The error message from the server is silently ignored; users always see the generic message with no detail.
**Fix:** Compose the message: `toast.error(error?.response?.data?.message || "Failed to save changes")`.

---

## TIER 4 — CODE QUALITY (Maintainability & professionalism)

### 27. Migrate to TypeScript
**Files:** All `*.jsx` files in `frontend/src/`
**Issue:** No type safety anywhere in the codebase. The bugs in items 1–13 above would all have been caught at compile time with proper types.
**Impact on quality:** TypeScript eliminates an entire class of bugs (wrong property names, missing returns, incorrect argument types) and makes refactoring safe.
**Fix:** Add `typescript` and `@types/*` packages. Rename files to `.tsx`. Start with shared types for `Book`, `Chapter`, `User` interfaces, then propagate.

---

### 28. Add React Error Boundaries
**Missing:** No error boundaries anywhere in the component tree.
**Impact:** A single JavaScript error in any component (e.g., accessing `.chapters` on a null book) unmounts the entire app and shows a blank white screen with no recovery option.
**Fix:** Create an `ErrorBoundary` component wrapping at minimum the router outlet and the `EditorPage`. Display a user-friendly fallback with a "Reload" button.

---

### 29. Standardize and centralize error handling
**Files:** Multiple pages and the axios instance.
**Issue:** Error handling is inconsistent — some catch blocks use `error?.response?.data?.message`, some use `error.message`, some show nothing. The axios interceptor swallows all non-500 errors due to bug #2.
**Fix:** Create a `handleApiError(error)` utility that extracts the best available message and returns it. Use it everywhere. Add a global axios response interceptor that redirects to `/login` on 401.

---

### 30. Add loading skeleton states instead of plain text
**File:** `frontend/src/pages/EditorPage/index.jsx:238–243`
**Issue:** Loading state shows `<p>Loading Editor...</p>` with no styling, which looks broken.
**Fix:** Replace with a proper skeleton loader that mirrors the editor layout (sidebar placeholder, content area placeholder). This is standard UX in production apps.

---

### 31. Paginate the books list API
**File:** `backend/routes/bookRoutes.js` and `frontend/src/pages/DashboardPage`
**Issue:** `GET /api/books` fetches every book for the user with no limit.
**Impact:** With 50+ books, this becomes a slow query with a large JSON payload. At 500+ books the page will visibly lag.
**Fix:** Add `?page=1&limit=20` query parameters to the API. Implement infinite scroll or pagination controls on the dashboard.

---

### 32. Add cover image upload validation
**File:** `frontend/src/pages/EditorPage/index.jsx:128–149` and backend upload handler.
**Issue:** No validation of file type or size before upload.
**Impact:** Users can upload non-image files (PDFs, executables) as cover images, and very large files will timeout or exhaust server memory.
**Fix:** 
- Frontend: Check `file.type.startsWith("image/")` and `file.size < 5_000_000` before calling the API.
- Backend: Configure multer with `fileFilter` and `limits.fileSize`.

---

### 33. Add a global 404 and error handler to Express
**File:** `backend/server.js`
**Missing:** No catch-all 404 route, no centralized error middleware.
**Impact:** Unknown routes return Express's default HTML error page instead of a JSON response — breaks any frontend that tries to `JSON.parse` the response. Unhandled thrown errors in route handlers crash the process.
**Fix:** 
```js
app.use((req, res) => res.status(404).json({ message: "Route not found" }));
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ message: "Internal server error" });
});
```

---

### 34. Memoize expensive components to prevent unnecessary re-renders
**Files:** `frontend/src/components/editor/ChapterSidebar`, `BookCard` on dashboard.
**Issue:** No `React.memo`, `useMemo`, or `useCallback` used anywhere. Every state change in `EditorPage` re-renders the entire sidebar and all chapter items.
**Impact:** Typing in the chapter editor triggers a full sidebar re-render on every keystroke, which is noticeable on slower machines or with many chapters.
**Fix:** Wrap `ChapterSidebar`, `SortableItem`, and `BookCard` in `React.memo`. Memoize callbacks passed as props with `useCallback`.

---

### 35. Replace hardcoded `BASE_URL` with environment variable
**File:** `frontend/src/utils/apiPaths.js`
**Issue:** `BASE_URL` is likely hardcoded to `http://localhost:3000`.
**Impact:** Every developer must manually change this before deploying. Staging/production environments will call the wrong API.
**Fix:** Change to `const BASE_URL = import.meta.env.VITE_API_BASE_URL || "http://localhost:3000"` and add `VITE_API_BASE_URL=` to `.env.example`.

---

### 36. Add `helmet` for HTTP security headers
**File:** `backend/server.js`
**Missing:** No security headers set on responses.
**Impact:** Missing headers like `X-Content-Type-Options`, `X-Frame-Options`, and `Strict-Transport-Security` are flagged by all standard security scanners and are required for OWASP compliance.
**Fix:** `npm install helmet` and add `app.use(helmet())` before any routes.

---

### 37. Implement token expiry handling in the frontend
**File:** `frontend/src/utils/axiosInstance.js`
**Missing:** When the backend returns 401 (expired/invalid token), the frontend does nothing — the user sees API failures silently.
**Fix:** In the axios response interceptor, handle 401 by clearing localStorage and redirecting to `/login`:
```js
if (error.response?.status === 401) {
  localStorage.clear();
  window.location.href = "/login";
}
```

---

### 38. Add a `README.md` with setup instructions
**Missing:** No documentation on how to run the project locally.
**Impact:** Any developer (or your future self) cloning this repo has to reverse-engineer the setup from `package.json` and the code.
**Fix:** Add a `README.md` with: prerequisites, environment variable setup, how to run frontend/backend, and a brief description of the architecture.

---

### 39. Add an `.env.example` file
**Missing:** No example environment file.
**Impact:** New contributors do not know what environment variables are required to start the app.
**Fix:** Create `backend/.env.example`:
```
MONGO_URI=
PORT=3000
SECRETKEY=
GEMINI_API_KEY=
CLIENT_ORIGIN=http://localhost:5173
```

---

### 40. Add a test suite
**Missing:** Zero test files in the entire project.
**Impact:** Every change to the codebase must be manually tested end-to-end. Regressions are caught only in production. This is the single biggest gap between a junior and senior codebase.
**Fix (starting points):**
- **Unit tests:** Test `processMarkdownToDocx`, `formatMarkdown`, and auth controller logic with Jest.
- **Integration tests:** Test API routes with Supertest + a test MongoDB (use `mongodb-memory-server`).
- **Component tests:** Test the `EditorPage` state transitions with React Testing Library.
- **E2E tests:** Add a basic login → create book → export smoke test with Playwright.

---

## Summary Table

| # | Change | Tier | Effort |
|---|--------|------|--------|
| 1 | Password hashing never executes (`next` → `next()`) | Critical Bug | 1 min |
| 2 | Assignment vs. comparison in axios (`=` → `===`) | Critical Bug | 1 min |
| 3 | Email not required in schema (`requiredL` → `required`) | Critical Bug | 1 min |
| 4 | Drag-and-drop IDs always undefined (missing `return`) | Critical Bug | 1 min |
| 5 | `oven` typo crashes drag-and-drop (`oven` → `over`) | Critical Bug | 1 min |
| 6 | Chapter deletion breaks selected index (missing `return`) | Critical Bug | 1 min |
| 7 | Logout doesn't navigate (`Navigate` → `useNavigate`) | Critical Bug | 5 min |
| 8 | Chapter edits always crash (`e.trigger` → `e.target`) | Critical Bug | 1 min |
| 9 | Module-level PDF doc breaks all exports after first | Critical Bug | 10 min |
| 10 | Misspelled HTTP response headers on export | Critical Bug | 2 min |
| 11 | Inverted filename sanitization regex | Critical Bug | 1 min |
| 12 | `"applicatio/pdf"` MIME type typo | Critical Bug | 1 min |
| 13 | `"downlaod"` attribute typo breaks file downloads | Critical Bug | 1 min |
| 14 | CORS allows all origins | Security | 5 min |
| 15 | Password hash exposed in every request | Security | 1 min |
| 16 | Unsanitized markdown → XSS via `dangerouslySetInnerHTML` | Security | 15 min |
| 17 | No rate limiting on AI/auth endpoints | Security | 15 min |
| 18 | No env var validation at startup | Security | 10 min |
| 19 | `.env.example` and `.gitignore` for secrets | Security | 5 min |
| 20 | `isLoading` starts false, can flash broken UI | Functional Bug | 1 min |
| 21 | Unused `Children` import in AuthContext | Code Quality | 1 min |
| 22 | Unused `useReducer` import in EditorPage | Code Quality | 1 min |
| 23 | Component named `index` instead of `EditorPage` | Code Quality | 2 min |
| 24 | Profile page fully hardcoded, non-functional | Functional Bug | 2 hrs |
| 25 | Debug `console.log` calls left in production code | Code Quality | 5 min |
| 26 | `toast.error` called with wrong second argument | Functional Bug | 5 min |
| 27 | No TypeScript — no type safety | Architecture | 1–2 days |
| 28 | No React Error Boundaries | Architecture | 1 hr |
| 29 | Inconsistent error handling throughout | Code Quality | 2 hrs |
| 30 | Unstyled loading state (plain text) | UX | 1 hr |
| 31 | No pagination on book list | Performance | 3 hrs |
| 32 | No file type/size validation on cover upload | Functional Bug | 30 min |
| 33 | No global 404 / error handler in Express | Code Quality | 15 min |
| 34 | No memoization → unnecessary re-renders | Performance | 2 hrs |
| 35 | Hardcoded `BASE_URL` not environment-aware | Code Quality | 10 min |
| 36 | No `helmet` security headers | Security | 5 min |
| 37 | No 401 → redirect to login in axios | UX/Security | 15 min |
| 38 | No README / setup documentation | Documentation | 1 hr |
| 39 | No `.env.example` | Documentation | 10 min |
| 40 | Zero tests | Architecture | 1 week+ |
