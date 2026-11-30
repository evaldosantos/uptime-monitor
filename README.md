# Uptime Monitor

A RESTful API that watches URLs and sends an SMS when one goes down or comes back up. It is written in plain Node.js with **no npm dependencies**: no Express, no database driver, no test framework. Everything a framework normally gives you is built by hand from Node's core modules (`http`, `https`, `url`, `fs`, `crypto`, `zlib`, `string_decoder`).

## What it does

- **HTTP and HTTPS servers** sharing one request handler: parses the path, method, query string, headers and JSON payload.
- **Router** that maps paths to handlers and returns JSON with proper status codes; a `/ping` health check and server-rendered HTML pages (`templates/`) sit beside the JSON API.
- **Users** (`/api/users`): create, read, update and delete, with hashed passwords (HMAC-SHA256).
- **Auth tokens** (`/api/tokens`): sign in, extend, sign out; protected routes check the token header.
- **Checks** (`/api/checks`): a signed-in user registers URLs to monitor (protocol, method, expected status codes, timeout), limited per user.
- **Background workers**: every minute they run each check, compare it to the last known state, and on a change send an SMS through the Twilio REST API (called with the raw `https` module).
- **File storage**: JSON documents under `.data/` as a tiny document store; logs appended under `.logs/` and rotated daily and compressed with zlib.

## Run it

Requires Node.js 12 or newer.

```bash
node index.js                      # staging: HTTP on 3000
NODE_ENV=production node index.js  # production: HTTP on 5000
```

HTTPS starts only if a certificate exists in `https/`. To create a local one:

```bash
openssl req -newkey rsa:2048 -new -nodes -x509 -days 365 -keyout https/key.pem -out https/cert.pem
```

SMS alerts need Twilio credentials in the environment:

```bash
export TWILIO_ACCOUNT_SID=... TWILIO_AUTH_TOKEN=... TWILIO_FROM_PHONE=+1...
export HASHING_SECRET=...   # required in production
```

## Try it

```bash
# create a user
curl -X POST localhost:3000/api/users -d '{"firstName":"Ada","lastName":"Lovelace","phone":"5551234567","password":"secret","tosAgreement":true}'
# sign in and get a token
curl -X POST localhost:3000/api/tokens -d '{"phone":"5551234567","password":"secret"}'
# monitor a URL
curl -X POST localhost:3000/api/checks -H 'token: <id>' -d '{"protocol":"https","url":"example.com","method":"get","successCodes":[200],"timeoutSeconds":3}'
```
