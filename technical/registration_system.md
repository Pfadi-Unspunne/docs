# Registration System

The registration system handles the registrations for the activities of the
Pfadi Unspunne. Leaders create an activity and choose who is invited. The
parents of the invited participants receive an email with a personal
registration link. With this link they can register or unregister their
children and leave a remark, e.g. allergies or a late arrival. No account is
required for the parents.

## Repositories

| Repository | Description |
| --- | --- |
| [registration-system-api](https://github.com/Pfadi-Unspunne/registration-system-api) | API built with NestJS, Prisma and MariaDB |
| [registration-system-frontend](https://github.com/Pfadi-Unspunne/registration-system-frontend) | Frontend built with Vue 3 and Vite |

The details are documented in [API](api.md) and [Frontend](frontend.md).

## Workflow

1. A leader creates an activity and invites participants directly or through
   a saved filter.
2. The API creates a registration for every invited participant and sends an
   email with a personal registration link to their parents.
3. The parents open the link, register or unregister each of their children
   and can leave a remark.
4. Leaders see in the activity overview who is registered and who has not
   responded yet.

## Roles

| Role | Description |
| --- | --- |
| Parent | Has no account. Registers their children through the registration link. |
| `USER` | Leader with an account. Can see activities, participants and parents and can create activities and filters. |
| `ADMIN` | Can additionally manage leaders, levels, participants and parents and edit or delete activities. |

New leaders receive an invite link by email to set their password.

## Screenshots

### Activity overview

![Activity overview](assets/activity-overview.png)

### Email notification

![Email notification](assets/email.png)

### Registration

| Desktop | Mobile |
| --- | --- |
| ![Registration desktop](assets/registration-desktop.png) | ![Registration mobile](assets/registratin-mobile.png) |

## API

| Resource | Endpoints | Access |
| --- | --- | --- |
| `/login` | `POST` | Public |
| `/user` | `POST` | Public, requires a valid signup token |
| `/registration-link` | `GET /:token`, `PATCH` | Public, requires a valid registration token |
| `/activity` | `GET`, `GET /:id/participands`, `POST` | Logged in |
| `/activity` | `PATCH /:id`, `DELETE /:id` | Admin |
| `/filter` | `GET`, `POST`, `PATCH /:id` | Logged in |
| `/filter` | `DELETE /:id` | Admin |
| `/level` | `GET` | Logged in |
| `/level` | `POST`, `PATCH /:id`, `DELETE /:id` | Admin |
| `/participant` | `GET` | Logged in |
| `/participant` | `POST`, `PATCH /:id`, `DELETE /:id` | Admin |
| `/parent` | `GET` | Logged in |
| `/parent` | `POST`, `PATCH /:id`, `DELETE /:id` | Admin |
| `/leader` | `GET`, `POST`, `PATCH /:id`, `DELETE /:id` | Admin |

## Deployment

- **API:** On every push the tests and format checks run. After a successful
  run on `main`, a migration image and an app image are built and pushed to
  the GitHub Container Registry. The server then applies the migrations and
  starts the new app container.
- **Frontend:** On every push to `main` the frontend is built and copied to
  the server.

## Local Development

The API repository contains a `docker-compose.yml` with MariaDB and Mailpit.
Mailpit catches all outgoing emails and shows them on `localhost:8025`. See the
READMEs of the repositories for the setup.
