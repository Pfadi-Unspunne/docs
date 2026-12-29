# Registration System API

Detailed documentation of
[registration-system-api](https://github.com/Pfadi-Unspunne/registration-system-api).
For an overview of the whole system see [Registration System](registration_system.md),
for the data model see [Database](database.md).

## Contents

- [Architecture](#architecture)
- [Configuration](#configuration)
- [Authentication](#authentication)
- [Signup Token](#signup-token)
- [Registration Token](#registration-token)
- [Activities and Invitations](#activities-and-invitations)
- [Endpoints](#endpoints)
- [Validation and Errors](#validation-and-errors)
- [Emails](#emails)
- [Deleting Data](#deleting-data)
- [Testing](#testing)
- [Build and Deployment](#build-and-deployment)

## Architecture

The API is built with NestJS 11 and Prisma 7. Prisma connects to MariaDB
through the `@prisma/adapter-mariadb` driver adapter.

```
src/
├── main.ts              Bootstrap, CORS, global ValidationPipe
├── app.module.ts
├── api/
│   ├── controller/      HTTP endpoints
│   ├── service/         Business logic
│   ├── guard/           AuthGuard and AdminGuard
│   ├── payload/         Request bodies (class-validator)
│   └── response/        Response types
├── database/
│   ├── database.service.ts   PrismaClient with the MariaDB adapter
│   └── repository/           Database access per entity
├── config/
│   └── config.service.ts     Reads all environment variables
├── utils/mail/
│   ├── mail.service.ts       nodemailer and template rendering
│   └── templates/            HTML email templates
└── generated/prisma/    Generated Prisma Client
```

Every request passes through three layers:

1. **Controller:** Defines the route, the guards and the payload class.
2. **Service:** Contains the business rules, e.g. checks, token handling and
   sending emails.
3. **Repository:** The only layer that talks to the database.

`ControllerModule` imports `ServiceModule` and `RepositoryModule`.
`ServiceModule` registers the `JwtModule` with `JWT_SECRET` as the default
secret and `JWT_EXPIRES_IN_SECONDS` as the default expiry.

On startup `DatabaseService` connects to the database and runs `SELECT 1`, so
the app fails immediately if the database is not reachable.

## Configuration

All configuration is read from environment variables through
`ConfigService`. Locally they are loaded from a `.env` file, see
`.env.example` for a template. Required variables throw an error as soon as
they are read and missing.

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `DATABASE_URL` | Yes | | MariaDB connection string |
| `SHADOW_DATABASE_URL` | Yes | | Shadow database for `prisma migrate dev` |
| `PORT` | No | `3000` | Port of the API |
| `FRONTEND_URL` | No | `https://registration.unspunne.ch` | Only allowed CORS origin |
| `JWT_SECRET` | Yes | | Secret for login tokens, also the base for signup tokens |
| `JWT_EXPIRES_IN_SECONDS` | Yes | | Lifetime of a login token |
| `REGISTRATION_JWT_SECRET` | Yes | | Secret for registration tokens |
| `REGISTRATION_BASE_URL` | Yes | | Base URL of the registration links, e.g. `https://registration.unspunne.ch/register` |
| `SIGNUP_BASE_URL` | Yes | | Base URL of the signup links, e.g. `https://registration.unspunne.ch/signup` |
| `SIGNUP_TOKEN_EXPIRES_IN_SECONDS` | No | `604800` (7 days) | Lifetime of a signup token |
| `SMTP_HOST` | Yes | | SMTP server |
| `SMTP_PORT` | Yes | | SMTP port |
| `SMTP_SECURE` | No | `false` | `true` for implicit TLS |
| `SMTP_USER` | No | | SMTP user, omitted if empty |
| `SMTP_PASSWORD` | No | | SMTP password, omitted if empty |
| `MAIL_FROM` | Yes | | Sender of all emails |
| `MAIL_SUBJECT` | No | `Neue Aktivität` | Subject of the activity invitation |
| `MAIL_TEXT` | No | | Read by `ConfigService` but currently not used |

Number values must be positive integers, otherwise the app throws an error.

## Authentication

The API uses three kinds of JSON Web Tokens. All of them are signed with
HS256 and each uses a different secret, so a token of one kind can never be
used as another.

| Token | Secret | Payload | Lifetime | Used for |
| --- | --- | --- | --- | --- |
| Login token | `JWT_SECRET` | `sub`, `username`, `leaderId` | `JWT_EXPIRES_IN_SECONDS` | Leader area |
| Signup token | `JWT_SECRET` + `:signup` | `sub`, `purpose: 'signup'` | `SIGNUP_TOKEN_EXPIRES_IN_SECONDS` | Setting the password |
| Registration token | `REGISTRATION_JWT_SECRET` | `parentId`, `activityId` | Until the end of the activity | Registration link for parents |

Besides their payload, all tokens contain the standard claims `iat`
(issued at) and `exp` (expires at).

### Login

`POST /login` with:

```json
{ "username": "leader@example.com", "password": "..." }
```

The username is the email address of the leader. `AuthService.login`:

1. Loads the user by `username`.
2. Answers `401 Unauthorized` if the user does not exist or has no password
   yet, i.e. the invitation was not accepted.
3. Compares the password with the stored bcrypt hash and answers `401` if it
   does not match.
4. Answers `401` if the user is not linked to a leader.
5. Signs the login token.

Response:

```json
{
  "sub": "<user id>",
  "leaderId": "<leader id>",
  "token": "<login token>",
  "role": "ADMIN"
}
```

Payload of the login token:

```json
{
  "sub": "<user id>",
  "username": "leader@example.com",
  "leaderId": "<leader id>",
  "iat": 1767000000,
  "exp": 1767003600
}
```

The token does not contain the role. The role in the response is only used
by the frontend to show or hide the admin area.

### AuthGuard

Protected endpoints expect the login token in the header:

```
Authorization: Bearer <login token>
```

`AuthGuard` takes the part after `Bearer `, verifies the signature and the
expiry with `JWT_SECRET` and sets `request.user` to
`{ userId: sub, username }`. A missing, invalid or expired token results in
`401 Unauthorized`.

### AdminGuard

`AdminGuard` always runs after `AuthGuard`. It loads the user by `userId`
from the database and answers `403 Forbidden` unless the role is `ADMIN`.
Because the role is read from the database on every request, a role change
or a deleted account takes effect immediately and not only when the token
expires.

### Roles

| Role | Description |
| --- | --- |
| `USER` | Default role of a new leader. |
| `ADMIN` | Can additionally manage leaders, levels, participants and parents and edit or delete activities. |

See [Endpoints](#endpoints) for the access of each endpoint.

## Signup Token

Leaders have no password when they are created. They set it themselves
through an invitation link.

### Invitation

`POST /leader` (admin):

1. Checks that the level exists.
2. Creates the person and the leader.
3. Creates a user with `username` = email, `role` = the given role or
   `USER`, and no password.
4. Creates a signup token for the user.
5. Sends the `leader-invitation.html` email with the subject
   `Einladung zum Leiterbereich` to the leader.

The signup token payload:

```json
{
  "sub": "<user id>",
  "purpose": "signup",
  "iat": 1767000000,
  "exp": 1767604800
}
```

It is signed with `${JWT_SECRET}:signup`. A login token can therefore not be
used as a signup token and the other way around. The signup link is
`SIGNUP_BASE_URL/<token>`.

### Setting the password

`POST /user` with:

```json
{ "token": "<signup token>", "password": "at least 13 characters" }
```

1. Verifies the signature and expiry with the signup secret.
2. Checks that `purpose` is `signup` and `sub` is set, otherwise `401`.
3. Loads the user, `401` if it does not exist anymore.
4. Answers `409 Conflict` if the user already has a password. A signup link
   can therefore only be used once.
5. Hashes the password with bcrypt and saves it.

The leader can then log in with their email and the new password.

## Registration Token

The registration token is the key of the registration link that parents
receive. Parents have no account; the token is their only authorization.

### Creation

For every parent of an invited participant, a token with this payload is
signed with `REGISTRATION_JWT_SECRET`:

```json
{
  "parentId": "<parent id>",
  "activityId": "<activity id>",
  "iat": 1767000000,
  "exp": 1767873600
}
```

- **Lifetime:** The token expires at the `endDate` of the activity. The
  lifetime is calculated as the seconds until `endDate`, at least 1 second.
- **Link:** `REGISTRATION_BASE_URL/<token>`. The token is URL encoded.
- **Scope:** One token per parent and activity. It grants access to all
  children of this parent that are invited to this activity, but to nothing
  else.

The token is not stored in the database. It can be verified with the secret
alone. Changing `REGISTRATION_JWT_SECRET` invalidates all registration links
that were sent.

### Reading a registration

`GET /registration-link/:token`

1. Validates that the token looks like a JWT, otherwise `400`.
2. Verifies the signature and expiry. Any failure answers
   `404 Not Found` with `Registration Link is invalid`.
3. Loads the activity, the parent and the invited children of this parent.

Response:

```json
{
  "activity": { "id": "...", "name": "...", "description": "...", "startDate": "...", "endDate": "..." },
  "parent": { "id": "...", "name": "...", "lastName": "...", "email": "..." },
  "participands": [
    { "id": "...", "name": "...", "lastName": "...", "scoutsName": "...", "registered": null }
  ],
  "comment": "..."
}
```

`registered` is `null` while the parent has not responded, `true` when the
child is registered and `false` when it is unregistered. `comment` is the
comment of the first child.

### Updating a registration

`PATCH /registration-link` with:

```json
{
  "registrationToken": "<registration token>",
  "activityId": "<activity id>",
  "participandId": "<participant id>",
  "register": true,
  "comment": "Kommt 30 Minuten später"
}
```

| Step | Check | Error |
| --- | --- | --- |
| 1 | Token signature and expiry are valid | `404 Not Found` |
| 2 | `activityId` of the body matches the token | `403 Forbidden` |
| 3 | The activity exists | `404 Not Found` |
| 4 | The activity has not started yet (`startDate > now`) | `410 Gone` |
| 5 | The participant is a child of the parent in the token and invited to the activity | `403 Forbidden` |

If all checks pass, `registerd` and `comment` of the `Activity_Participant`
row are updated. If `comment` is omitted, the stored comment is kept.

Registration closes when the activity starts, the link itself stays readable
until the activity ends.

## Activities and Invitations

### Creating an activity

`POST /activity` (logged in):

```json
{
  "name": "Samstagsübung",
  "description": "Treffpunkt beim Pfadiheim",
  "startDate": "2027-01-16T13:00:00.000Z",
  "endDate": "2027-01-16T16:00:00.000Z",
  "LevelId": "<level id>",
  "leaderId": "<leader id>",
  "participantIds": ["<participant id>"]
}
```

`LevelId` and `participantIds` are optional, but at least one of them must be
set.

1. Checks that the level exists, if given.
2. Checks that the leader exists.
3. If a level is given, checks that the leader belongs to this level,
   otherwise `400`.
4. Determines the invited participants:
   - the given `participantIds`, or
   - all participants of the level if no IDs are given.
5. Creates the activity.
6. Creates an `Activity_Participant` row for every participant with
   `registerd = null`.
7. Loads all parents of these participants. A parent with several invited
   children appears only once.
8. For each parent:
   1. Creates a [registration token](#registration-token).
   2. Renders `activity-invitation.html`.
   3. Sends the email.

The emails are sent one after another during the request, so creating an
activity with many parents takes a moment.

### Other activity endpoints

- `GET /activity` lists all activities whose `endDate` is in the future.
- `GET /activity/:id/participands` lists the invited participants with
  `registered` and `comment`. Answers `404` if the activity does not exist.
- `PATCH /activity/:id` (admin) updates `name`, `description`, `startDate`
  and `endDate`. The start must not be after the end. Already sent
  registration links keep their old expiry.
- `DELETE /activity/:id` (admin) deletes the activity and all its
  registrations.

## Endpoints

| Method | Path | Access | Body / Query | Description |
| --- | --- | --- | --- | --- |
| `POST` | `/login` | Public | `username`, `password` | Log in |
| `POST` | `/user` | Signup token | `token`, `password` (min. 13) | Set the password |
| `GET` | `/registration-link/:token` | Registration token | | Load a registration |
| `PATCH` | `/registration-link` | Registration token | see above | Register or unregister a child |
| `GET` | `/activity` | Logged in | | Upcoming activities |
| `GET` | `/activity/:id/participands` | Logged in | | Participants with status |
| `POST` | `/activity` | Logged in | see above | Create an activity and send the invitations |
| `PATCH` | `/activity/:id` | Admin | `name`, `description`, `startDate`, `endDate` | Update an activity |
| `DELETE` | `/activity/:id` | Admin | | Delete an activity |
| `GET` | `/participant` | Logged in | `?filter=<filter id>` | List participants, optionally of one filter |
| `POST` | `/participant` | Admin | `name`, `lastName`, `scoutsName`, `email`, `LevelId`, `parentIds` (min. 1) | Create a participant |
| `PATCH` | `/participant/:id` | Admin | same fields, all optional | Update a participant, `parentIds` are added |
| `DELETE` | `/participant/:id` | Admin | | Delete a participant |
| `GET` | `/parent` | Logged in | | List parents |
| `POST` | `/parent` | Admin | `name`, `lastName`, `email` | Create a parent |
| `PATCH` | `/parent/:id` | Admin | same fields, all optional | Update a parent |
| `DELETE` | `/parent/:id` | Admin | | Delete a parent |
| `GET` | `/level` | Logged in | | List levels |
| `POST` | `/level` | Admin | `name` | Create a level |
| `PATCH` | `/level/:id` | Admin | `name` | Rename a level |
| `DELETE` | `/level/:id` | Admin | | Delete a level |
| `GET` | `/leader` | Admin | | List leaders with their role |
| `POST` | `/leader` | Admin | `name`, `lastName`, `scoutsName`, `email`, `LevelId`, `role?` | Create a leader and send the invitation |
| `PATCH` | `/leader/:id` | Admin | same fields, all optional | Update a leader, `role` updates the account |
| `DELETE` | `/leader/:id` | Admin | | Delete a leader |
| `GET` | `/filter` | Logged in | | List filters |
| `POST` | `/filter` | Logged in | `name`, `participantIds?` | Create a filter |
| `PATCH` | `/filter/:id` | Logged in | `name`, `participantIds?` | Update a filter, replaces all members |
| `DELETE` | `/filter/:id` | Admin | | Delete a filter |

A [Bruno](https://www.usebruno.com/) collection with example requests is in
the `bruno/` folder of the API repository.

## Validation and Errors

The global `ValidationPipe` is configured with:

- `transform`: Converts the body into the payload class, e.g. date strings
  into `Date`.
- `whitelist` and `forbidNonWhitelisted`: Unknown fields are rejected with
  `400 Bad Request`.

The payload classes use class-validator, e.g. `@IsUUID`, `@IsEmail`,
`@IsJWT` and `@MinLength(13)` for passwords.

| Status | Meaning |
| --- | --- |
| `400` | Invalid body, e.g. missing fields, unknown fields or a wrong format |
| `401` | Not logged in, invalid token or wrong credentials |
| `403` | Logged in but not allowed, or a registration token for another activity or child |
| `404` | Entity not found or registration link invalid |
| `409` | Password already set, or an entity is still in use |
| `410` | Registration is closed because the activity has started |

Errors use the default NestJS format:

```json
{ "statusCode": 409, "message": "Parent is still linked to 2 participant(s)", "error": "Conflict" }
```

## Emails

`MailService` sends the emails with nodemailer over SMTP. Connection and
greeting timeouts are 5 seconds, the socket timeout is 10 seconds.

| Template | Sent when | Placeholders |
| --- | --- | --- |
| `activity-invitation.html` | An activity is created, once per parent | `{{ACTIVITY_DATE}}`, `{{INVITE_TEXT}}`, `{{SIGNED_URL}}` |
| `leader-invitation.html` | A leader is created | `{{NAME}}`, `{{SIGNUP_URL}}` |

- All values are HTML escaped before they are inserted. Line breaks become
  `<br>`.
- `ACTIVITY_DATE` is the start of the activity, formatted in Swiss German
  (`de-CH`), e.g. `Samstag, 16. Januar 2027 um 14:00`.
- `INVITE_TEXT` is the description of the activity.
- Every email also contains a plain text version.

The templates are in `src/utils/mail/templates`. The build copies them to
`dist`.

Locally, Mailpit from the `docker-compose.yml` catches all emails and shows
them on `localhost:8025`.

## Deleting Data

| Entity | Behaviour |
| --- | --- |
| Leader | Soft delete: `deletedAt` is set and the user account is deleted, so the leader cannot log in anymore. Activities of the leader stay. A leader cannot delete their own account. |
| Participant | Deletes the participant, its parent links, registrations, filter assignments and the person. |
| Parent | Only possible if the parent has no children anymore, otherwise `409`. |
| Level | Only possible if no participant, leader or activity uses it, otherwise `409`. |
| Activity | Deletes the activity and all its registrations. |
| Filter | Deletes the filter and its assignments, the participants stay. |

Deletions with several steps run in a database transaction.

## Testing

```sh
npm test          # Unit tests (Jest)
npm run test:e2e  # End to end tests
npx prettier -c src/** test/**
```

The unit tests are in `test/unit/` and cover the services, guards,
repositories, the config and the mail service.

For local data run `npm run prisma:seed`. The seed creates levels, leaders,
parents, participants and activities. All seeded leaders have the password
`password`.

## Build and Deployment

The `Dockerfile` has three stages:

1. **build:** Installs all dependencies and builds the app.
2. **migrate:** Based on `build`, runs
   `prisma migrate deploy --config prisma7.config.ts`.
3. **run:** Contains only the production dependencies and `dist`, runs as
   the `node` user on port 3000.

GitHub Actions:

| Workflow | Trigger | Steps |
| --- | --- | --- |
| `test.yml` | Every push | `npm ci`, Prettier check, `npm test` |
| `deploy.yml` | Successful `test.yml` run on `main` | Builds the `migrate` and app images, pushes them to `ghcr.io/pfadi-unspunne/registration-system-api`, then on the server via SSH: pulls the images, runs the migrations and replaces the `nest-app` container |
| `release.yml` | Tag `vX.Y.Z` | Runs the tests, pushes `:vX.Y.Z` and `:migrate-vX.Y.Z` and creates a GitHub release |

If the migrations fail during a deployment, the deployment stops and the
running app is not touched. The containers use the host network so that the
API reaches MariaDB on `localhost`.
