---
name: aidrop-deploy-check
description: Check an application's code against what aidrop.it needs before service_build, so the build deploys instead of failing. Run it before the first service_build of a Service, and again before a build whose settings, dependencies or start-up code changed.
metadata:
  short-description: Check the code before an aidrop.it deploy
---

# Check the code before an aidrop.it deploy

aidrop.it does not read the code to check it: you do, before you push or write the files.
Go through every check below that fits how the Service builds, and fix what does not hold.
Then push or write the files and call service_build, with the same port, health path and
build settings you checked against.

Each check names the failure it prevents. If a build fails anyway, service_get answers the
cause and its fix, and its related_checks name the checks below that prevent that cause.

## Checks for every Service

### `listen_on_port`

The server listens on 0.0.0.0 — not localhost or 127.0.0.1 — on the port in the PORT environment variable, and the same number is passed to service_build as container_port. Read the port from PORT rather than writing a number into the code.

Fails as `port_not_answering`.

### `health_path`

The path passed as health_path (/ when none is passed) answers below 500 within about a minute of start-up, without signing in and without depending on a call to an outside service. Pass the path of a route that exists, such as /health.

Fails as `health_check_error`.

### `start_command`

Starting the image runs the production server in the foreground and does not return: not a development server with file watching, not a build step, not a script that exits when it is done.

Fails as `container_never_started`.

### `dependencies`

Every package the code imports is declared in the manifest, the lockfile is committed and matches it, and nothing is installed or downloaded when the application starts. A package needed at run time is not only in development dependencies.

Fails as `build_failed`.

### `read_only_filesystem`

The application writes nothing outside /tmp, /run and /var/tmp, and keeps nothing there it needs after a restart: no SQLite file, upload folder or cache directory in the application's own folder. Lasting data goes to an attached database.

Fails as `container_exited`.

### `values_from_environment`

Every value the code reads from the environment — an API key, a token, a connection string — is named in required_secret_names, and none is written into the code or a committed .env file. A database's string comes from the backing service attached to this Service; any other value the user adds on the Project Secrets page.

Fails as `container_exited`.

### `backing_services`

A database, cache or queue the code uses is an attached backing service read from its environment variable, never localhost or a file. Outside databases are not reachable; only Supabase's pooler is (see the outbound network rules).

Fails as `health_check_error`.

### `memory`

The application starts inside the memory of the resource_class passed to service_build: assets are built at build time, not when the server starts.

Fails as `out_of_memory`.

## Checks when the build is inferred, with no Dockerfile

### `runtime_version`

The runtime version is declared where the builder reads it: engines.node or .nvmrc for Node, .python-version or runtime.txt for Python (not requires-python), the go directive in go.mod for Go. Undeclared, the builder picks a default the code may not support.

Fails as `build_failed`.

### `start_is_declared`

The builder can tell how to start the server: a start script in package.json for Node. When that is not obvious for the stack, write a Dockerfile with a CMD and build with build_type dockerfile instead of leaving it to inference.

Fails as `container_never_started`.

## Checks when the Service builds from a Dockerfile

### `dockerfile_path`

build_dockerfile_path names the Dockerfile with its file name, and its COPY paths are written from the repository root, which is the build context wherever the file is.

Fails as `build_failed`.

### `dockerfile_user`

The Dockerfile sets USER and the entrypoint does not switch user at start-up (no gosu, su-exec or stock nginx's root master): there is no capability to do it.

Fails as `container_exited`.

## How a new Service builds

A Service created before Railpack became the default builds with nixpacks, whose defaults differ: service_get answers that Service's own build_rules.

- **You do not have to write a Dockerfile.** This Service builds with Railpack, which infers the build from the repository layout — a repository with none builds and deploys as it is.
- To build your own instead, pass build_type `dockerfile` AND build_dockerfile_path — the path of the file in the repository, with its name: `Dockerfile`, `build/Dockerfile.api`. It may live anywhere; the repository root is the build context either way, so its COPY paths are the ones you would write from the root. Aidrop never reads the code to switch: a Dockerfile nobody named is a file the build does not open.
- Write one when the build needs system packages, a custom step, or a toolchain version you must guarantee — it is the same builder either way, and it removes the guessing below.
- **Declare your runtime version.** With nothing declared, Node is the current LTS (26 when measured) and Python is 3.13. Node reads `engines.node` or `.nvmrc`; a range resolves to the **lowest** version that satisfies it — `">=20"` gives Node 20, not the newest.
- Python reads `.python-version` or `runtime.txt` (`python-3.12`). `requires-python` in `pyproject.toml` is **ignored** — declaring it there and nowhere else gives you 3.13.
- Go uses the `go` directive in `go.mod` as written (1.22 and 1.24 were checked).
- A static site with no build step — an `index.html` at the root — is served by Caddy on the PORT the platform sets.
- The image is built centrally from one immutable commit. Nothing is built or fetched on the node at run time.

## What holds at run time

- The root filesystem is read-only at run time. Writes outside the scratch paths below fail.
- Exactly one replica runs. Do not assume a second process for locks, schedulers or caches.
- No host directory is mounted, the Docker socket is never present, and no port is published on the node — the only inbound path is the platform's gateway.
- All Linux capabilities are dropped except binding a privileged port.
- **A container must start as the user it will run as.** Dropping privileges at start-up needs CAP_SETUID and CAP_SETGID, which are not there — so an image whose entrypoint switches user (stock nginx, and anything using gosu or su-exec) fails. Set `USER` in the Dockerfile instead: the kernel applies that at exec and needs no capability. This is not a build error; the process starts, the workers die, and the container serves nothing.

The application may write only to `/tmp`, `/run`, `/var/tmp`.

## Outbound network

- Outbound HTTP on port 80 and HTTPS on port 443 go through the HTTP proxy. Use a web client that honours HTTP_PROXY and HTTPS_PROXY.
- The only exception is HTTP CONNECT to *.pooler.supabase.com on port 5432 (session mode) or 6543 (transaction mode, without prepared statements).
- Standard PostgreSQL drivers do not use HTTP_PROXY or HTTPS_PROXY. Use a driver that supports HTTP CONNECT or accepts a custom socket connected through the tunnel. Use the Supabase CA to verify TLS to the pooler inside the tunnel.
- Configure the connection pool to reconnect after a dropped connection. The default Squid read_timeout is 15 minutes.
- PostgreSQL connections to db.<ref>.supabase.co and other external databases remain blocked. SMTP and other non-web ports remain blocked outside the pooler exception.
- Traffic inside the Service, including to its own database, is direct and does not use the proxy.
- Every outbound request is logged with its destination.

## Sizes

Pass one of these as resource_class to service_build.

| resource_class | Memory | CPU cores |
|---|---|---|
| `micro` | 512 MB | 0.5 |
| `compact` | 1024 MB | 1 |
| `dual` | 2048 MB | 2 |
| `medium` | 4096 MB | 2 |
| `large` | 8192 MB | 4 |
