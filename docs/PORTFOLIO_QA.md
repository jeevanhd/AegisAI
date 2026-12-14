# AegisAI portfolio QA

**Reviewed:** [main at `0633745`](https://github.com/jeevanhd/AegisAI/commit/06337458013d0bc6275a5d01b5e146276042ec85). **Verdict:** Worth keeping as a team-built prototype. Use synthetic records in demos. Do not present it as a dependable emergency or medical service.

## What was checked

| Area | Evidence |
| --- | --- |
| Frontend | Clean lockfile install and production Vite build passed on Node 24.24.0 / npm 11.21.3. The build warned that `/src/styles.css` could not be resolved. `npm run lint` failed because ESLint 9 could not find a config. |
| Mobile UI | Headless Chromium at 390 × 844 with a local build and all non-local network requests stubbed. Landing page rendered. A successful mock login reached the dashboard; opening History then displayed “User not authenticated.” Confirmed the missing stylesheet request returned 404; no page errors were captured in this flow. |
| Backend | Clean lockfile install passed. With the full Express app imported locally and no database or provider credentials, `GET /` returned 200 JSON. Profile and settings save calls returned 404 HTML. |
| Tests | Jest ran one suite: 18/18 Google Speech cases passed with a mocked provider. `--listTests` found only `voice.controller.test.js`; the similarly named `all.tests.js` is excluded. No real Google Speech call was made. |
| Database and deployment | Reviewed Mongoose models, boot order, deployment config and checked-in build output. No live databases, real emergency data, third-party sends, or deployed mutation flows were tested. |

## Fix in this order

### P0 · Make the demo honest about alert delivery

The chat shows a successful-delivery-style message after incident creation. The trigger handler saves the incident and counts contacts, but it does not enqueue a notification. The separate provider adapter can return simulated delivery states. A successful event write, a message accepted by a provider, and a confirmed delivery are different outcomes.

**Evidence:** [trigger persistence and response](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/Backend/src/Controllers/emergency.controller.js#L133-L158), [chat success message](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/frontend/src/pages/EmergencyChat.jsx#L132-L150), [simulation adapter](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/Backend/src/services/notification.service.js#L133-L161).

**Acceptance:** Clearly mark the prototype and its demo mode; no result says that help is on the way. A fake provider can exercise queued, sent, delivered, failed and not configured as distinct states. Repeated clicks or retries do not create duplicate sends. Test actions cannot affect real accounts or notification providers. Keep real integrations off pending a separate privacy, access-control, and safety review.

### P1 · Recover the account-to-history journey

Login and signup persist the returned account object, while the history page expects a different client state shape. History stops before loading data; the chat's activation flow reads a different state key from the dashboard. Treat these as one app-session contract, not isolated page fixes.

**Evidence:** [login](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/frontend/src/pages/Login.jsx#L24-L35), [signup](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/frontend/src/pages/Signup.jsx#L34-L45), [history](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/frontend/src/pages/EmergencyHistory.jsx#L30-L55).

**Acceptance:** One session interface drives every page. Synthetic login → dashboard → history works across refresh; signed-out users get a sign-in path, and history distinguishes no events from loading failure. Add an automated browser smoke test with outbound integrations stubbed. Do not make client storage the source of authorization.

### P1 · Restore settings and profile persistence behind verified sessions

Both screens call profile save operations, but the Express route assembly does not mount their existing router. The resulting HTML 404 also does not match the frontend's JSON error handling. Wire these features through proper session and ownership checks before enabling them, rather than simply exposing the router. Use successful server responses as the source of truth for the next visit.

**Evidence:** [route assembly](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/Backend/src/app.js#L23-L37), [profile save](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/frontend/src/pages/MedicalProfile.jsx#L45-L79), [settings save](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/frontend/src/pages/Settings.jsx#L38-L71).

**Acceptance:** Save/reload the changes for a synthetic account, including after a fresh session. Invalid fields return a stable JSON error; a failed save shows a clear message and does not change the last saved state.

### P1 · Repair deploy readiness and build verification

The server starts listening before the MongoDB connection is ready, and connection errors are logged without failing startup or changing the root response. The backend package offers a development command but no production start script. On the frontend, the build does not have clean asset inputs and the lint command is broken. Generated `dist` and coverage output are tracked; that makes stale generated files easy to confuse with current builds.

**Evidence:** [server startup](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/Backend/src/index.js#L7-L16), [DB connection](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/Backend/src/DB/database.js#L9-L16), [backend scripts](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/Backend/package.json#L1-L7), [frontend HTML](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/frontend/index.html#L1-L13), [deployment routes](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/vercel.json#L1-L14).

**Acceptance:** A clean checkout runs one documented setup on a pinned Node major. Readiness distinguishes a usable Mongo connection from process liveness. CI runs frontend lint/build, backend tests and a preview check for direct route refresh and emitted assets. Generated output is recreated by the deployment process and not committed.

### P2 · Enforce the contact model and test core flows

Contact creation checks for duplicates before writing, but its uniqueness rule is not enforced in the schema, and update follows a separate path. Phone input can be stored in several formats. Soft-deleted contacts are excluded from lists but still count in the create-time duplicate check, with no stated restore/re-add rule. Meanwhile, the only discovered automated test file exercises voice transcription, not contacts, account/profile, or incident state.

**Evidence:** [contact creation](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/Backend/src/Controllers/contacts.controller.js#L25-L47), [contact update/delete](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/Backend/src/Controllers/contacts.controller.js#L118-L167), [contact schema](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/Backend/src/Model/Contact.model.js#L4-L58), [Jest discovery](https://github.com/jeevanhd/AegisAI/blob/06337458013d0bc6275a5d01b5e146276042ec85/Backend/package.json#L26-L34).

**Acceptance:** Choose a canonical phone format and a documented restore/re-add rule. Enforce per-account uniqueness under concurrent writes for both create and edit. Add integration tests against a disposable MongoDB instance and mocked providers for contact CRUD, profile saves, event/history states and notification outcomes. Check that the README's route examples match what Express serves; it currently lists contacts under a different path.

## Portfolio angle

Lead with the concrete contribution: **“Built the emergency-contact API for a team React/Express/MongoDB prototype, including CRUD, validation and soft deletion.”** The [contact implementation](https://github.com/jeevanhd/AegisAI/commit/e7fdf882bc071296b5b4533bdcb263c29fe43aa5) and [profile/settings work](https://github.com/jeevanhd/AegisAI/commit/d3d663a9728b470940eb8f41d4df4c8b72355f37) are attributable to Jeevan. A short, synthetic-data demo of contact management and incident history would show the work better than claiming production alerts, real-world outcomes, or unmeasured performance.
