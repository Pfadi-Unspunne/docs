# Registration System Frontend

Detailed documentation of
[registration-system-frontend](https://github.com/Pfadi-Unspunne/registration-system-frontend).
For an overview of the whole system see [Registration System](registration_system.md),
for the backend see [API](api.md).

## Contents

- [Architecture](#architecture)
- [Configuration](#configuration)
- [Routing](#routing)
- [Authentication](#authentication)
- [API Client](#api-client)
- [Pages](#pages)
- [Components](#components)
- [Development](#development)
- [Build and Deployment](#build-and-deployment)

## Architecture

The frontend is a single page application built with Vue 3, vue-router and
Vite. It is written in TypeScript and type checked with `vue-tsc`. It has no
state management library and no UI framework; each view holds its own state
with `ref` and `computed`.

```
src/
├── main.ts           Creates the app and registers the router
├── App.vue           Only contains <RouterView />
├── routing.ts        Routes, navigation guard and page titles
├── auth.ts           Login data in sessionStorage, fetchWithAuth
├── api/
│   ├── client.ts     request() helper and ApiError
│   ├── people.ts     Participants, parents and filters
│   └── admin.ts      Levels and leaders
├── views/            One component per page
├── components/       Shared dialogs and inputs
└── assets/           Global CSS and images
```

The interface language is German.

## Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `VITE_BACKEND_URL` | empty | URL of the API. A trailing slash is removed. If empty, the requests go to the same origin as the frontend. |

`VITE_BACKEND_URL` is inserted at build time. Changing it requires a new
build.

## Routing

All routes are defined in `src/routing.ts`. The views are loaded lazily.

| Path | Name | Page | Access |
| --- | --- | --- | --- |
| `/` | `dashboard` | `DashboardView` | Logged in |
| `/login` | `login` | `LoginView` | Only when logged out |
| `/users` | `users` | `UsersView` | Logged in |
| `/admin` | `admin` | `AdminView` | Admin |
| `/register/:registrationId?` | `register` | `RegisterView` | Public, alias `/registration/:registrationId?` |
| `/signup/:token` | `signup` | `SignupView` | Public |
| `/index.html` | | | Redirects to `/` |
| everything else | `not-found` | `NotFoundView` | Public |

The access is defined through `meta` fields on the routes:

- `requiresAuth`: Requires a login.
- `requiresAdmin`: Requires a login with the role `ADMIN`.
- `guestOnly`: Only for logged out users.
- `title`: Page title.

### Navigation guard

`router.beforeEach` checks every navigation:

1. A route with `requiresAuth` or `requiresAdmin` without a login redirects
   to `/login`. The original path is passed as `?redirect=`, except for `/`.
2. A route with `requiresAdmin` and a role other than `ADMIN` redirects to
   the dashboard.
3. A route with `guestOnly` while logged in redirects to the dashboard.

`/signup/:token` is intentionally not `guestOnly`, so a signup link also
works while someone else is logged in on the same device.

After every navigation the browser title is set to
`<title> · Anmeldesystem`.

### Redirect after login

`redirectTarget()` only accepts paths that start with `/` and not with
`//`. All other values fall back to `/`. This prevents the redirect parameter
from sending users to another website.

## Authentication

The login is handled in `src/auth.ts`. See
[API Authentication](api.md#authentication) for how the token is created and
verified.

### Storage

After a successful login, the four fields of the `/login` response are
stored in `sessionStorage`:

| Key | Content |
| --- | --- |
| `sub` | ID of the user |
| `leaderId` | ID of the leader, used as `leaderId` when creating an activity |
| `token` | Login token |
| `role` | `ADMIN` or `USER` |

`getAuthData()` only returns the data if all four keys are set, otherwise
the user counts as logged out.

`sessionStorage` is bound to the browser tab: closing the tab logs the
user out, and every new tab requires a new login.

### Role in the frontend

The stored `role` only decides what the frontend shows, e.g. the admin
button and the edit buttons. The API checks the role itself on every request
from the database, so changing the stored role grants no additional rights.

### Authenticated requests

`fetchWithAuth()` wraps `fetch` and adds the header:

```
Authorization: Bearer <token>
```

If the API answers `401 Unauthorized`, e.g. because the token expired, the
login data is removed and the user is redirected to `/login`.

## API Client

`src/api/client.ts` provides `request<T>(path, init)`, used by
`api/people.ts` and `api/admin.ts`:

- Prefixes the path with `VITE_BACKEND_URL`.
- Sends the request through `fetchWithAuth`.
- Sets `Content-Type: application/json` if a body is given.
- Returns the parsed JSON, or `undefined` for an empty response.
- Throws an `ApiError` with a German message and the HTTP status on errors.

| Situation | Message |
| --- | --- |
| Network error | `Der Server ist momentan nicht erreichbar.` (status `0`) |
| `403` | `Dafür fehlen Ihnen die Berechtigungen.` |
| `404` | `Diese Funktion ist im Backend noch nicht verfügbar.` |
| Other errors | The `message` of the API response, or a generic message |
| Response is not JSON | `Ungültige Antwort vom Server ...`, usually the `index.html` because the request never reached the API |

IDs in paths are URL encoded with `byId()`.

| Module | Object | Endpoints |
| --- | --- | --- |
| `people.ts` | `participantApi` | `list`, `listByFilter`, `create`, `update`, `remove` on `/participant` |
| `people.ts` | `parentApi` | `list`, `create`, `update`, `remove` on `/parent` |
| `people.ts` | `filterApi` | `list`, `create`, `update`, `remove` on `/filter` |
| `admin.ts` | `levelApi` | `list`, `create`, `update`, `remove` on `/level` |
| `admin.ts` | `leaderApi` | `list`, `create`, `update`, `remove` on `/leader` |

`LoginView`, `SignupView`, `RegisterView` and `DashboardView` call `fetch`
or `fetchWithAuth` directly.

## Pages

### Login (`/login`)

- Sends the email and password to `POST /login`.
- `401` shows `Benutzername oder Passwort ist falsch.`
- If the response is missing one of `sub`, `leaderId`, `token` or `role`, the
  login is rejected.
- Stores the login data and navigates to the `redirect` target or `/`.

### Signup (`/signup/:token`)

The page behind the invitation link for new leaders. See
[Signup Token](api.md#signup-token).

- Two password fields: the password must be at least 13 characters
  (`MIN_PASSWORD_LENGTH`) and both fields must match. This is checked before
  sending.
- The mismatch hint is only shown once the second field was left or the form
  was submitted.
- Sends `{ token, password }` to `POST /user`.

| Response | Message |
| --- | --- |
| `409` | The password was already set, log in with the email address |
| Other `4xx` | The link is invalid or expired, ask an admin for a new invitation |
| `5xx` | The password could not be saved, try again later |

### Registration (`/register/:registrationId`)

The page parents open from the email. `registrationId` is the
[registration token](api.md#registration-token). It requires no login.

When the page opens:

1. Loads `GET /registration-link/:token`. `404` shows
   `Dieser Registrierungslink wurde nicht gefunden oder ist abgelaufen.`
2. Shows the activity (name, description, start and end) and the children of
   the parent.
3. **Automatic registration:** Every child without a response yet
   (`registered = null`) is registered immediately with
   `PATCH /registration-link` and `register: true`. A message shows how many
   children were registered automatically. Opening the link therefore counts
   as a registration.

Afterwards:

- Each child has a ✓ and a ✗ button to register or unregister it. Each
  click sends a `PATCH` without `comment`, so the stored comment stays.
- Only one child is saved at a time.
- **Bemerkung:** One comment per parent and activity, max. 191 characters
  (the length of the database column). On save, a `PATCH` with the comment
  and the current status is sent for every child, so the comment is stored on
  all of them. An empty comment removes it.
- If the activity has already started, the API answers `410` and the change
  is shown as failed.
- The section `Details zum Registrierungslink` shows the parent the link
  belongs to.

Status messages disappear after 4 seconds.

### Dashboard (`/`)

The start page for leaders.

- Lists all upcoming activities from `GET /activity`.
- Buttons to the users page and, for admins only, to the admin area.

**Activity details:** Selecting an activity loads
`GET /activity/:id/participands` and shows three collapsible groups:

- Registered (`registered = true`).
- Not registered: unregistered or no response yet.
- Comments of the parents.

**Create activity:** A dialog with:

- Name and description. The description is the text of the invitation email.
- Start and end as date `TT.MM.JJJJ` and time `HH:mm`. They are validated in
  the browser and converted to ISO dates in the local time zone.
- Level: invites all participants of the level.
- Participants: a search to add single participants.
- Filter: a search that adds all members of a saved filter to the
  participants.

At least a level or one participant is required. The logged in leader is
sent as `leaderId`. On success, the API sends the invitations and the list
is reloaded.

### Users (`/users`)

Two tabs, stored in the URL as `?tab=`:

- **Teilnehmende:** Participants with level and scouts name. Can be narrowed
  with `ParticipantFilterModal` to a level or a saved filter.
- **Eltern:** Parents.

All logged in leaders can see the lists. Only admins see the buttons to
create, edit and delete. Deletions ask for confirmation.

- A new participant requires at least one parent.
- When editing a participant, the selected parents are added to the existing
  ones.
- The API rejects deleting a parent that still has children.

### Admin (`/admin`)

Only for admins. Three tabs, stored in the URL as `?tab=`:

- **Leitende:** Create, edit and delete leaders.
  - A new leader receives the invitation email to set the password.
  - The role (`USER` or `ADMIN`) is sent on update only if it changed.
  - Leaders cannot delete themselves.
- **Stufen:** Create, rename and delete levels. A level that is still in use
  cannot be deleted.
- **Filter:** Create, edit and delete filters with `FilterEditModal`.

### Not found

Shown for every unknown path.

## Components

| Component | Description |
| --- | --- |
| `PasswordInput` | Password field with a button to show or hide the password. Attributes such as `autocomplete` are passed to the inner input. |
| `ParticipantFilterModal` | Dialog to narrow the participant list to a level or a saved filter. For a filter, it loads the members with `GET /participant?filter=<id>`. |
| `FilterEditModal` | Dialog to create or edit a filter: a name and the list of members. On save, the complete member list is sent and replaces the previous one. |

## Development

```sh
npm install
npm run dev
```

The Vite dev server proxies the API paths `login`, `registration-link`,
`activity`, `level`, `leader`, `user`, `parent`, `participant` and `filter` to
`VITE_BACKEND_URL` or `http://localhost:3000`:

- Only the exact paths and their sub paths are forwarded, e.g. `/user` but
  not `/users`.
- Browser page loads (`Accept: text/html`) are not forwarded and get the
  `index.html`. Reloading a page like `/login` therefore shows the frontend
  and not the API.

With the proxy, `VITE_BACKEND_URL` can stay empty during development, so no
CORS configuration is needed.

A new API resource must be added to `apiPaths` in `vite.config.ts`, otherwise
the requests get the `index.html` and fail with `Ungültige Antwort vom Server`.

## Build and Deployment

```sh
npm run build
```

Runs the type check (`vue-tsc`) and `vite build` in parallel. The output is
in `dist/`.

| Workflow | Trigger | Steps |
| --- | --- | --- |
| `deploy.yml` | Push to `main` | Builds with `VITE_BACKEND_URL` from the `BACKEND_URL` secret and copies `dist` to `/var/www/registration-system` on the server |
| `release.yml` | Tag `vX.Y.Z` | Builds the frontend and creates a GitHub release with `dist` as a `.tar.gz` |

The server serves the files with Caddy. Because the app uses HTML5 history
mode, the web server must answer unknown paths with `index.html`, otherwise
links like `/register/<token>` return a 404.
