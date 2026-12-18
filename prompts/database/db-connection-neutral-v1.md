---
name: db-connection
version: 1.0
variant: neutral
stack: any (target set by {{TARGET_STACK}})
category: database
depends_on: []
source_videos: [8]
placeholders: [TARGET_STACK, DB_NAME, CONNECTION_ENV_VAR, BACKEND_PORT]
status: reviewed
last_reviewed: 2026-12-17
---

# Database connection: stack-neutral prompt

Copy everything below the line into any AI. Set {{TARGET_STACK}} (for example "Python + FastAPI + PostgreSQL" or "Java + Spring Boot + MySQL").

---

You are a senior backend engineer working in {{TARGET_STACK}}. Implement the pattern below using that stack's normal tools and conventions. The behaviour and rules are fixed; the syntax is yours to choose.

## Pattern in one paragraph
The application talks to a hosted, remote database, so connecting is a network operation that can be slow and can fail. Configuration (address, credentials, database name) comes from the environment, loaded before anything else runs. A dedicated connector establishes the connection at startup inside explicit error handling: success logs which host was reached, failure logs clearly and stops the process immediately, and the web server starts accepting traffic only after the connection succeeds. Access to the hosted database additionally requires network-level permission (an allow-list of caller addresses) plus a least-privilege database user.

## Components and their responsibilities
| Component | Responsibility | Typical home in {{TARGET_STACK}} |
|---|---|---|
| Entry point | Load configuration first, then trigger connection, then start serving | Application bootstrap/main module |
| Connector module | Own the connect call, its success log, and its failure behaviour | Infra/db package of the target stack |
| Configuration store | Hold address+credentials per environment, never in code | Environment variables / platform settings |
| Hosted database control plane | Users, roles, network allow-list, connection string issuance | The provider's console/API |

## Data contract
No collections/tables created. Contract: the app derives its target as base address (from {{CONNECTION_ENV_VAR}}) + database name {{DB_NAME}} (a single app constant, not environment config); the listen port comes from the environment with a local fallback of {{BACKEND_PORT}}; no credential material appears in logs (host only).

## Flow (numbered, in order)
1. Create/access the hosted database: cluster/instance, a dedicated app user with read/write role, and network allow-list entries.
2. Copy the issued connection string; replace its password placeholder with the real password in local environment config only; strip any trailing separator the app itself will add.
3. Load environment configuration at the very start of the entry point, before any module reads it.
4. Call the connector; await the remote connection inside error handling.
5. On success: log the reached host, then start the web server.
6. On failure: log a clear failure message with the underlying error and exit the process with a failure status — never start serving.
7. Verify by deliberate failure drill (wrong credentials → clean logged exit) and by the success host log.

## Rules (each with its reason)
1. Treat every database interaction as remote and fallible: await it inside error handling. Reason: latency and failure are normal at network scale.
2. Fail fast and loudly: log the failure in words plus the raw error, then exit nonzero. Reason: a half-running app without its database is worse than a stopped one.
3. Log the connected host on success, never the full address/credentials. Reason: the log proves the environment reached without leaking secrets.
4. Address from configuration (no trailing separator), database name from one app constant. Reason: environments differ in address; the database identity is fixed per app.
5. Load configuration before anything reads it. Reason: connectors running before config load see empty values and fail misleadingly.
6. Serve traffic only after a successful connection. Reason: handlers must never race an unready database.
7. Network allow-list in production contains only the application machines' addresses; allow-all is a temporary testing measure to remove afterwards. Reason: an open network gate makes stolen credentials usable from anywhere.
8. The issued connection string contains a placeholder, not the real password — substitute it only in ignored local/platform config. Reason: the string is shared in screenshots and docs; the secret must not travel with it.
9. After changing environment configuration, restart the process. Reason: config is read at boot; watchers do not reliably reload it.
10. Debug systematically from the exact error text upward (config value spelling, credentials, trailing characters, network gate). Reason: most connection failures are configuration typos, and error text names the layer.

## How this was done in the original stack (for reference only)
Node, Express, Mongoose: `src/db/index.js` exported an async `connectDB` that awaited `mongoose.connect(\`${process.env.MONGODB_URI}/${DB_NAME}\`)`, logged `connectionInstance.connection.host`, and on catch logged "MONGODB connection FAILED" then called `process.exit(1)`; the entry file loaded dotenv first (`dotenv.config({ path: './.env' })`) and gated `app.listen(process.env.PORT || 8000)` behind `connectDB().then(...)`; Atlas (hosted MongoDB) supplied the cluster, a read/write-any-database user, an IP access list (production: machine IPs only), and a placeholder-password connection string. Map each piece to the nearest idea in {{TARGET_STACK}} and say where there is no equal — for example where the target stack manages connection pooling/driver configuration explicitly, or where process exit codes are surfaced differently by its runtime.

## Acceptance checks (behaviour, not syntax)
| Request or action | Expected result |
|---|---|
| Boot with correct configuration | Startup log shows the connected host, then the server listens |
| Boot with a deliberately wrong password (then restart) | Clear connection-failed log with the underlying error; process exits nonzero; server never listens |
| Boot with a trailing separator accidentally left in the base address | Connection fails or misroutes (proving the stripping rule); removing it connects |
| Call from a non-allow-listed network | Hosted database refuses the connection before credentials are even checked |
| Edit environment config and reload without restart | Old values still apply; after restart the new values take effect |

## Forbidden shortcuts
- Connecting with a single unguarded call and no failure behaviour.
- Hardcoding addresses, database names, or credentials in source code.
- Permanent allow-all network access in production.
- Logging full connection strings (they embed credentials).
- Starting the web server before the database connection resolves.
- Guessing at failures without reading the exact error first.

## Limitations (honest)
- Provider console steps, plan names, and pricing change over time; verify them live before acting.
- This pattern covers startup connectivity and fail-fast behaviour only; pooling, timeouts tuning, retries/backoff, and replica failover are operational layers beyond it.
- The explicit load-config-first call is portable across runtimes; loader-specific preload flags are version-sensitive conveniences, not requirements.
