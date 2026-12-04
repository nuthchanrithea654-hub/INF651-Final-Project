# Planora | Event Planning Portal

## Project Overview

Planora is a React event planner for hosts and their guests. A host can design an invitation, publish an event, collect RSVPs, and track preparation tasks. Guests open a shared link and reply without creating an account.

[Open Planora](https://demo-planora.vercel.app) · [GitHub repository](https://github.com/nuthchanrithea654-hub/INF651-Final-Project.git)

## Features

1. Open Templates and choose one of four invitation designs. In connected mode, sign in to use the organizer workspace.
2. In the builder, enter the event details and time zone, customize the cover and RSVP settings, and check the live preview. A new-event draft is saved in the browser as you type.
3. Publish the event and copy its invitation link. In connected mode, open that link in a separate browser to try the guest experience.
4. Reply **Going**, **Maybe**, or **Not Going** and open the RSVP confirmation. Return to Studio to see the response and organizer notification.
5. Open Calendar to find events by date. In Tasks, add a task to an event, mark it complete, or remove it.

## Prerequisites

- Git, Node.js **22.12 or later**, and npm.
- Connected mode requires MongoDB Atlas or a local replica set; browser demo does not.

## Technology Stack

React 19, React Router 7, Vite 6, Express 5, Mongoose/MongoDB, JWT authentication, Cloudinary, Gmail API/Nodemailer, CSS themes, ESLint, Node test runner, Supertest, and Playwright. Dependencies and commands are defined in [package.json](package.json).

## Installation and Setup

Install Node.js **22.12 or later** and npm. From a fresh checkout:

```bash
git clone https://github.com/nuthchanrithea654-hub/INF651-Final-Project.git
cd INF651-Final-Project
npm ci
npm run dev
```

Open [localhost:5173](http://localhost:5173). If you already have the project, run the last two commands in its root directory.

Alternatively, clone over SSH (with GitHub SSH access configured):

```bash
git clone git@github.com:nuthchanrithea654-hub/INF651-Final-Project.git
cd INF651-Final-Project
npm ci
npm run dev
```

**Browser demo.** Leave `VITE_API_BASE_URL` unset or empty. Demo events, tasks, and RSVPs persist in local storage for that browser and origin. To demonstrate an RSVP, open the invitation in another tab in the same browser profile. Use connected mode for guests on other devices.

## Environment Variable Configuration

Private `.env` files are intentionally excluded from GitHub. The committed example files contain placeholders, not usable credentials. Never commit local environment files or place backend secrets in `VITE_` variables (which are public browser configuration).

**Connected mode.** Use MongoDB Atlas or a local MongoDB replica set for transaction support. On first setup, copy the configuration templates. If the destination files already exist, edit them in place.

```bash
cp -n .env.example .env.local
cp -n server/.env.example server/.env
```

Set `VITE_API_BASE_URL=/api` in `.env.local`. In `server/.env`, supply `MONGODB_URI` and two different random secrets of at least 32 characters for `JWT_ACCESS_SECRET` and `JWT_REFRESH_SECRET`. Set `CLIENT_URL` and `PUBLIC_APP_URL` to `http://localhost:5173`. Keep database and provider credentials in the backend environment.

The backend template selects `EMAIL_PROVIDER=smtp`; copying it unchanged will not start the backend because sender credentials are blank. Either configure SMTP, or select `EMAIL_PROVIDER=resend` and leave both `EMAIL_PROVIDER_API_KEY` and `EMAIL_FROM` empty to run without email. In that mode password recovery is unavailable and RSVP email is not sent.

| Variables | Requirement and purpose |
| --- | --- |
| `VITE_API_BASE_URL` | Frontend: empty/unset selects local demo; `/api` selects connected mode through the Vite proxy. Restart Vite after changes. |
| `DEV_HOST`, `DEV_API_TARGET` | Optional Vite settings; defaults are `127.0.0.1` and `http://127.0.0.1:5050`. |
| `MONGODB_URI` | Required backend database connection; use Atlas or a replica set for transactions. |
| `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET` | Required, distinct random secrets, each at least 32 characters. Replace example placeholders. |
| `CLIENT_URL` | Required exact frontend origin for CORS, without path or trailing slash. |
| `PUBLIC_APP_URL` | Public frontend origin for email links; defaults to CLIENT_URL, explicitly required for SMTP, HTTPS in production. |
| `PORT`, `NODE_ENV` | Optional; port defaults to 5050. Set NODE_ENV=production on the backend host. |
| `DEV_CLIENT_ORIGINS` | Optional comma-separated exact additional development origins; must be empty in production. |
| `TRUSTED_PROXY_CIDRS` | Optional verified ingress IPs/CIDRs; leave blank locally. See proxy guidance below. |
| `EMAIL_PROVIDER` | Select smtp, gmail-api, or resend (code default); requirements depend on selection. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_APP_PASSWORD`, `EMAIL_FROM` | Required for SMTP: smtp.gmail.com, 465, true, your Gmail address, a 16-letter Google App Password, and a matching sender address. Not a normal Gmail password. |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REFRESH_TOKEN`, `EMAIL_FROM` | Required when gmail-api is selected; server-only OAuth configuration. See Gmail instructions below. |
| `EMAIL_PROVIDER_API_KEY`, `EMAIL_FROM` | For resend, configure both together or leave both blank to disable email. |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Optional for server startup, required together for cover uploads. Without them uploads return 503. |

## Running Frontend and Backend

Run `npm run server:dev` in one terminal and `npm run dev` in another. Vite forwards requests under `/api` to Express on port 5050. Restart Vite after changing the frontend environment. Browser-demo events stay in their original browser profile. Create an event in connected mode to share it across devices.

## Pages and navigation

| Area | Routes | What happens here |
| --- | --- | --- |
| Discovery | `/`, `/templates`, `/features`, `/contact` | Explore the planner, browse invitation designs, and contact the team. |
| Accounts | `/register`, `/login`, `/forgot-password`, `/reset-password` | Create an organizer account, sign in, or recover access. |
| Event builder | `/create`, `/studio/events/:id/edit` | Create or edit an event and preview its invitation. |
| Organizer dashboard | `/studio`, `/studio/events/:id` | Manage events, inspect replies, and review notifications. |
| Calendar and tasks | `/calendar`, `/tasks` | Browse the schedule and track each event’s checklist. |
| Guest invitation and receipt | `/invite/:slug`, `/rsvp/confirmation` | View a published invitation, respond, and see the confirmation. |

## How the React app works

- **Routing and components.** React Router maps URLs to feature pages. The app lazy-loads pages and displays a loading indicator during navigation. The builder, dashboard, calendar, tasks, and guest views have their own components. [Route definitions](src/App.jsx) · [Feature directories](src/features)
- **Shared state.** Event Context gives the dashboard, calendar, and tasks access to the same events and actions. DataProvider selects browser storage or the API. Authentication and appearance each have a separate provider. [Provider composition](src/main.jsx) · [Data provider](src/context/DataProvider.jsx)
- **Component state and effects.** The builder uses `useState` for form fields, the selected tab, and validation feedback. A `useEffect` saves new-event drafts when the form changes. In connected mode, another effect refreshes organizer data about every 20 seconds and cancels pending work when the user changes or the component unmounts. [Builder hook](src/features/events/hooks/useEventBuilder.js) · [Data provider](src/context/DataProvider.jsx)
- **Persistence.** Browser-demo data and appearance preferences survive reloads through local storage. Connected mode uses Express and MongoDB for shared event records. RSVP creation, capacity reservation, and organizer notification are recorded together in a transaction. [Local event storage](src/context/EventContext.jsx) · [Appearance preferences](src/hooks/useLocalStorage.js) · [Event API](server/src/routes/events.js)

## Running Tests

| Command | Purpose |
| --- | --- |
| `npm run lint` | Check code with ESLint. |
| `npm run check` | Check syntax in selected Express modules. |
| `npm test` | Run server tests, including integration tests using an isolated MongoDB replica set. The first run may download a MongoDB binary. |
| `npm run test:browser` | Run Playwright checks against running development services. See the [development guide](docs/development.md) for browser installation and setup. |
| `npm run build` | Build the frontend into `dist/`. |
| `npm run preview` | Serve the production frontend locally on port 4173. |

### Browser test modes and prerequisites

Playwright discovers `tests/browser/` and does not start Vite or Express. Install Chromium once with `npx playwright install chromium` (or set `PLAYWRIGHT_CHANNEL=chrome` for installed Chrome).

For mocked API workflows, start Vite in connected mode in one terminal, then run tests in another:

```bash
# Terminal 1: no backend credentials needed for intercepted requests
VITE_API_BASE_URL=/api npm run dev
# Terminal 2
npm run test:browser -- tests/browser/builder-workflow.spec.js tests/browser/password-recovery.spec.js
npm run test:browser
```

The fixed event ID `507f191e810c19729de860ea` comes from the builder test's mocked POST response, not MongoDB. With VITE_API_BASE_URL unset, DataProvider selects local storage and generates local IDs; no event POST reaches the mock. This explains UUID redirects and a missing mocked publishing-error alert in demo mode. A missing private environment file alone is not the diagnosis: the effective Vite mode matters. Start/restart Vite with the setting above. These assertions are intentional API-mode expectations and have not been weakened.

The full suite also includes a real API health/proxy check: start the configured backend for that check. LAN comparisons require `PLANORA_LAN_URL` and a reachable Vite LAN host (`npm run dev:lan`); without the URL they explicitly skip. `PLANORA_LOCAL_URL` can override the normal local test origin. Mocked workflows do not prove live Gmail delivery or Cloudinary uploads; those require separately configured providers and manual acceptance. An interrupted run does not establish results for remaining tests. Backend/logic tests use isolated configuration and mocked providers, with temporary MongoDB replica sets; no production credentials are required, but a MongoDB binary may need downloading.

## Deployment Information

The repository configures Vercel to serve the frontend and proxy `/api` to the Render backend. Build the frontend with `VITE_API_BASE_URL=/api`, use `npm run build` as the build command, and publish `dist/`. The SPA fallback supports direct links to invitation and organizer routes. [Vercel configuration](vercel.json)

For a backend host that injects environment variables, start Express with `node server/src/server.js`. Set `NODE_ENV=production`, the database and JWT values, and both origin variables to the public frontend origin. Cover uploads require Cloudinary. Password recovery and RSVP email require a configured mail provider. An RSVP can be recorded even if its email confirmation fails. [Backend configuration template](server/.env.example)

For more detail, see the [API contract](docs/api.md), [architecture notes](docs/architecture.md), [development guide](docs/development.md), and [testing checklist](docs/testing-checklist.md).

## Cloudinary cover photos

Cover uploads use the existing authenticated Express API and MongoDB event data.
The backend uses the official Cloudinary Node SDK for signed, public image uploads;
no unsigned upload preset or browser-side storage credentials are needed. See
[Cloudinary's Node upload documentation](https://cloudinary.com/documentation/node_image_and_video_upload).

Set **all three** values from the same Cloudinary product environment in the
ignored `server/.env` locally:

```dotenv
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
```

For Render, open the **existing backend service → Environment**, add these exact
three variables, save, and manually restart/redeploy that backend when ready.
Use a key authorized for signed image uploads and deletion. Do not replace existing
MongoDB/JWT/email settings. Keep the existing Vercel `/api` rewrite and
`VITE_API_BASE_URL` configuration; never add the Cloudinary secret to Vercel's
frontend environment or any `VITE_` variable. No credentials are committed here.
Cloudinary uses outbound HTTPS, and no permanent files are stored on Render.

Choose a JPG, PNG or WebP up to 5 MiB in Customize design. The photo appears
immediately while the backend validates, strips metadata, resizes to a maximum of
2400 × 2400 and encodes WebP. The SDK streams those bytes to Cloudinary. The returned
public HTTPS URL and owned upload identifier are saved with the event when you
save a draft or publish. The public invitation API returns the URL to guests
without requiring organizer authentication, cookies or local storage. Uploading
and switching steps never publish an event; publishing never uploads a second time.

Replacement creates a new asset. Removal clears the event reference when saved;
neither operation deletes a photo still used by another saved draft or event.
The existing cleanup job waits 24 hours and checks references by both identifier
and URL before deleting unused assets. Schedule
`node server/scripts/cleanup-images.js` as a Render cron job with the same server
configuration (locally use `node --env-file=server/.env server/scripts/cleanup-images.js`).
Unsaved browser drafts older than the grace period may need their image reselected
if cleanup has removed an unused asset. Save a server draft to keep it referenced.

With missing credentials, upload returns HTTP 503 with a configuration explanation.
Credential/permission rejection, provider throttling, corrupt files, oversized
files and unsupported formats have safe, helpful responses. Server logs include
request IDs and failure categories, never Cloudinary credentials or provider bodies.

Acceptance after configuring Render: sign in, upload a real photo, confirm HTTP
201 and a `https://res.cloudinary.com/` URL, save/publish, then open the invitation
in a private browser and on a second device. Refresh, replace and remove the photo,
and confirm RSVP still works. Automated tests mock Cloudinary; they cannot prove
real cloud delivery or second-device image retrieval. Live upload remains
unverified until credentials are configured and this acceptance pass is performed.

### Render: Gmail over HTTPS

Use this instead of SMTP on Render Free. No purchased sending domain is required when sending as your own Gmail mailbox. Leave local SMTP settings unchanged.

1. In Google Cloud Console select a project, open **APIs & Services → Library → Gmail API → Enable**. Under **Google Auth Platform**, configure Branding (app name, support and contact emails), Audience (External for personal Gmail), and Data Access. Add only `https://www.googleapis.com/auth/gmail.send`. In Testing, add the sending Google account as a test user. Planora guests do not authorize Google.
2. Under Clients create a **Web application** OAuth client. Add exactly `https://developers.google.com/oauthplayground` as an authorized redirect URI. In the official [OAuth Playground](https://developers.google.com/oauthplayground/), open settings, select **Use your own OAuth credentials**, enter that client's ID and secret, choose **Offline** access and force **Consent**. Authorize only the send scope, signing in as the sender; exchange the authorization code for tokens. Copy the **refresh token**, not the access token. Never paste credentials into chat, screenshots, source control or frontend settings. Remove the Playground redirect URI after bootstrap; restore it temporarily for future reauthorization.
3. In **Render → backend web service → Environment**, set `EMAIL_PROVIDER=gmail-api`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REFRESH_TOKEN`, and `EMAIL_FROM` (e.g. a display name and the consenting Gmail address). Keep `PUBLIC_APP_URL` and `CLIENT_URL` set to the exact frontend origin. Apply changes when ready to restart. SMTP variables are ignored in this mode. No fallback or resend on ambiguous timeout.
4. External **Testing** refresh tokens with Gmail scopes expire after seven days. For ongoing use move the consent project to **In production** and authorize again. Publishing is not verification: gmail.send is sensitive; external unverified apps can encounter consent warnings and user caps, and wider distribution can require Google verification. Revocation or a mailbox password change can invalidate the grant; reauthorize and replace the Render secret. See [scope classifications](https://developers.google.com/workspace/gmail/api/auth/scopes) and [token expiration](https://developers.google.com/identity/protocols/oauth2#expiration).
5. After deployment request a reset and submit an RSVP with a mailbox you control. Verify both inbox messages and their links. Provider acceptance means Gmail returned a message ID, not guaranteed inbox delivery. A saved RSVP still returns 201 if email fails.

### Render: verify the proxy boundary

The configured browser path is Vercel's /api rewrite → public Render ingress → Express. Clients can also connect to the Render URL without Vercel. Render describes [Cloudflare and its load balancer](https://render.com/articles/how-render-handles-ddos-attacks); neither the repository nor a hop count proves which addresses are trusted in a particular deployment.

Leave `TRUSTED_PROXY_CIDRS` blank locally. Before setting it on Render, compare a controlled request via each public path from two known client IPs against ingress telemetry (socket peer and ordered X-Forwarded-For hops only; never log tokens, bodies or full headers). Confirm with the hosting provider which peer IPs/ranges are exclusive to trusted ingress, and that every trusted hop appends its observed peer or overwrites untrusted forwarding data. Configure only those verified addresses/ranges, comma separated. Never use all private networks, shared customer egress ranges or a fixed hop count simply to reach the leftmost entry. If Vercel cannot be reliably distinguished from other tenants, leave its egress untrusted: visitors may share a limiter bucket. Without verified ranges limits still apply by socket peer, potentially grouping many users. Do not rely on per-visitor limits until verified on both paths.

Express ignores Forwarded and discards X-Forwarded-For from untrusted socket peers; otherwise it walks XFF from the nearest proxy to the first untrusted address. Verify the resulting req.ip against the known addresses in private staging telemetry, then remove that telemetry. Recheck if routing changes. Existing per-process limiter quotas remain unchanged.

## Team Contributions

This university group project combines the three teammates’ merged work. Git history records contributions under sophea, Bang-Ze, nuthchanrithea654-hub, and TheaDevOps1 (author identities may include alternate accounts). Consult the repository commit history for attribution; role assignments are not inferred from author names.
