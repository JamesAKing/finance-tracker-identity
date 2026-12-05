# Finance Tracker Identity Service

Keycloak and Postgres providing authentication for the Finance Tracker app.

- `docker-compose.yml` runs Keycloak for local development (`start-dev`).
- `Dockerfile` builds the production Keycloak image (see [Production image](#production-image)).

## Setup

1. Create your env file and set the passwords:

   ```
   cp .env.example .env
   ```

2. Start the services:

   ```
   docker compose up -d
   ```

3. Open `http://localhost:8080` and log in as `admin` with `KC_ADMIN_PASSWORD`.

Emails Keycloak sends (e.g. verification) are caught by Mailpit: `http://localhost:8025`.

## Shared network

This stack creates the `finance-tracker` Docker network and puts Keycloak on it, so the
service and client containers can reach it at `http://keycloak:8080`. Start identity
before the other repos' containers; they expect the network to exist.

`KC_HOSTNAME` is pinned to `http://localhost:8080`, so the issuer is always
`http://localhost:8080/realms/finance-tracker`, whether a request arrives from the browser
or from another container. Without it, a container calling `keycloak:8080` would get a
different issuer and token validation would fail.

## Realm

The `finance-tracker` realm is imported from `keycloak/realm.json` on first start.

- Client: `finance-tracker-api` (confidential client used by the service; redirect URI `${WEB_ORIGIN}/api/auth/callback`)
- Back-channel logout: when a Keycloak session ends (logout, an admin signs the user out, the
  user is disabled, or the session times out), Keycloak POSTs a signed logout token to
  `${BACKCHANNEL_LOGOUT_URL}`. The service then ends its own session for that Keycloak session
  (`sid`). Keycloak makes this call itself, not the browser, so the URL must be reachable from
  the Keycloak container:
  - Service on `npm run dev` (the local default): `http://host.docker.internal:3000/...`.
    `docker-compose.yml` maps `host.docker.internal` so this also works on Linux.
  - Service in Docker: `http://finance-tracker-service:3000/api/auth/backchannel-logout`.
  - Production: the service's address on the internal network, not the public URL.

  Front-channel logout is off, because Keycloak only uses the back-channel URL when it is.
  Keycloak does not retry a failed call. If the service is down, its session lasts until its
  own timeout.
- Issuer: `http://localhost:8080/realms/finance-tracker`
- JWKS: `http://localhost:8080/realms/finance-tracker/protocol/openid-connect/certs`

Local docker compose also imports a test user from `keycloak/dev/finance-tracker-users-0.json`:
`test@example.com` with the password `password`. It is kept simple on purpose, for local use
only. The production image only copies `realm.json`, so the test user is never shipped.

The file stores the password as a PBKDF2-SHA512 hash. Keycloak checks the realm's password
policy (at least 12 characters) against plain-text passwords in an import, and would refuse to
start. It does not check a hash. To change the password, generate new values:

```
node -e 'const c=require("crypto"),s=c.randomBytes(16);console.log(JSON.stringify({value:c.pbkdf2Sync(process.argv[1],s,210000,64,"sha512").toString("base64"),salt:s.toString("base64")}))' 'new password'
```

Put `value` and `salt` into `secretData`, then reset the stack.

To apply changes to `realm.json` or the test user, reset the stack (this deletes all Keycloak
data):

```
docker compose down -v && docker compose up -d
```

### Realm settings

- Registration, email login, password reset and email verification are on.
- Password policy: at least 12 characters, at most 128, and not the same as the username or
  email.
- Brute force protection: after 10 failed logins, the account is locked for a short time. The
  wait grows by 60 seconds each time, up to 15 minutes. Locks are never permanent.
- Values in `${...}` come from environment variables when the realm is imported:
  `API_CLIENT_SECRET`, `WEB_ORIGIN`, `BACKCHANNEL_LOGOUT_URL` and the `SMTP_*` settings.
  `docker-compose.yml` sets the
  `SMTP_*` values to Mailpit for local use.

## Production image

`Dockerfile` builds an optimised Keycloak image for production. It is built once in CI and
pushed to GHCR as `ghcr.io/jamesaking/finance-tracker-identity:<commit SHA>`, for amd64 and
arm64.

Built into the image:

- Postgres as the database.
- Health checks on. The management port (9000) serves `/auth/health/ready`. The container's
  `HEALTHCHECK` calls it. The image has no `curl` or `wget`, so the check uses bash.
- Keycloak is served under `/auth`, so it can share one hostname with the app.
- `KC_HTTP_ENABLED=true` and `KC_PROXY_HEADERS=xforwarded`: Keycloak speaks plain HTTP to the
  HTTPS proxy in front of it, and trusts the proxy's `X-Forwarded-*` headers.
- The realm in `keycloak/realm.json`. It is imported on first start. If the realm already
  exists, it is left alone.
- Runs as user 1000, not root.
- The latest Red Hat security patches for the OS packages. The Keycloak image has no package
  manager, so the `os-patches` stage copies its files into a UBI 9 image and runs
  `dnf upgrade --installroot` on them. The final image starts from `scratch` with the patched
  files and the built Keycloak, and sets the two env vars the Keycloak image sets (`LANG` and
  `KC_RUN_IN_CONTAINER`). CI skips the build cache for this stage, so every build gets the
  newest patches. Without it, fixed OS vulnerabilities would wait for Keycloak's next image.

Set at runtime:

| Variable                         | Value                                                        |
| -------------------------------- | ------------------------------------------------------------ |
| `KC_HOSTNAME`                    | The public URL, with `/auth`, for example `https://app.example.com/auth` |
| `KC_DB_URL`                      | `jdbc:postgresql://<host>:5432/<db>`                         |
| `KC_DB_USERNAME`                 | Database user                                                |
| `KC_DB_PASSWORD`                 | Database password (secret)                                   |
| `KC_BOOTSTRAP_ADMIN_USERNAME`    | First admin user, created on first start                     |
| `KC_BOOTSTRAP_ADMIN_PASSWORD`    | Its password (secret)                                        |
| `API_CLIENT_SECRET`              | The service's client secret (secret)                         |
| `WEB_ORIGIN`                     | The app's origin, for example `https://app.example.com`     |
| `BACKCHANNEL_LOGOUT_URL`         | The service's back-channel logout URL on the internal network, for example `http://finance-tracker-service:3000/api/auth/backchannel-logout` |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_FROM`, `SMTP_AUTH`, `SMTP_USER`, `SMTP_PASSWORD` (secret), `SMTP_SSL`, `SMTP_STARTTLS` | Email server settings |

Each secret can also come from a file: set `<NAME>_FILE` to its path, for example
`KC_DB_PASSWORD_FILE=/run/secrets/keycloak_db_password`. This is how Docker secrets reach
Keycloak. `keycloak/entrypoint.sh` reads the files, then starts Keycloak. Set the variable or
the `_FILE` variable, not both.

The issuer always comes from `KC_HOSTNAME`. Request headers can't change it.

### CI

`.github/workflows/ci.yml` runs on every PR and on `master`:

- lints the Dockerfile with hadolint, and both scripts with shellcheck;
- checks that `keycloak/realm.json` is valid JSON;
- builds the image and runs `scripts/smoke-test.sh`. The script starts Postgres and Keycloak,
  waits until Keycloak is healthy, and checks that:
  - the issuer is correct;
  - the realm's password policy, brute force protection and SMTP settings are applied;
  - the redirect URI and client secret came from the environment and the secret file.

`.github/workflows/images.yml` builds the image on every PR and scans it with Trivy. It sends
every high and critical vulnerability to the Security tab, and fails on any that has a fix and
no exception (see below). On `master`, it also pushes the image.

All GitHub Actions are pinned to a commit SHA. Dependabot (`.github/dependabot.yml`) opens weekly
PRs to update the Keycloak, Postgres and Mailpit images, and the actions.

### Known vulnerability exceptions

Every scan uploads all high and critical vulnerabilities to the repo's **Security** tab
(Security → Code scanning). Nothing is left out there. An open alert stays visible until the
image no longer has the problem.

`.trivyignore` only controls which of those may still let the image be pushed. Each entry has
an end date (`exp:`). After that date, the image push fails again, so the exception has to be
checked.

| CVE              | Why it doesn't block the push                                                    | Until      |
| ---------------- | -------------------------------------------------------------------------------- | ---------- |
| CVE-2026-102554  | Denial of service in `guava` 33.6.0, which Keycloak bundles. Keycloak 26.8.1 and 26.8.2 both ship it, so it can't be fixed here. Remove it when Keycloak updates `guava` to 33.7.2 or later. Extended on 2026-12-05: 26.8.2-3 is still the latest image and still ships 33.6.0 | 2026-12-22 |
