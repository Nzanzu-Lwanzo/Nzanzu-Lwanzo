# Docker Bind Mount Permissions for NestJS Logs

## 1. The problem

The NestJS application needs to write log files to a directory inside
its Docker container. The application also creates the directory at
startup when it does not exist:

``` typescript
if (!existsSync(this.rootDir)) {
  mkdirSync(this.rootDir, { recursive: true });
}
```

The goal is to persist those logs on the VPS, so they remain available
when the container is recreated or removed.

A Docker **bind mount** is appropriate because it maps a specific host
directory directly into the container.

## 2. Configure the bind mount in Docker Compose

Use the long volume syntax to make the mount type explicit:

``` yaml
services:
  backend:
    image: lwanzo/tex-backend:latest
    volumes:
      - type: bind
        source: /var/log/tex/backend
        target: /app/logs
```

-   `type: bind` means this is a host-directory mount, not a
    Docker-managed named volume.
-   `source` is the directory on the VPS.
-   `target` is the directory visible inside the container.

The NestJS application should write its logs under `/app/logs`.

> Docker mounts the host directory at `/app/logs`. The application does
> not need to create the mount-point directory itself; it needs
> permission to create and modify files inside it.

## 3. Understand the permission issue

A bind mount does not make the host directory writable automatically.
Linux checks the numeric user and group IDs (UID/GID) of the process
inside the container against the ownership and permissions of the host
directory.

For example, the Dockerfile may specify:

``` dockerfile
USER node
```

The `node` account in the image might have UID `1000` and GID `1000`.
Confirm the actual IDs from the built image:

``` bash
docker run --rm lwanzo/tex-backend:latest id
```

Or query a named account explicitly:

``` bash
docker run --rm lwanzo/tex-backend:latest id node
```

Use the IDs returned by your image; do not assume they are always
`1000:1000`.

## 4. Create the host directory and assign ownership

Run these commands on the VPS:

``` bash
sudo mkdir -p /var/log/tex/backend
sudo chown -R 1000:1000 /var/log/tex/backend
sudo chmod -R 775 /var/log/tex/backend
```

Replace `1000:1000` with the UID and GID from the image.

What each command does:

-   `mkdir -p` creates the directory and any missing parent directories.
    If the directory already exists, it succeeds without replacing or
    deleting it.
-   `chown -R` changes the owner and group of the directory and its
    existing contents.
-   `chmod -R 775` gives the owner and group read, write, and execute
    permissions; others receive read and execute permissions.

**Yes, ownership and permissions are updated even when the directory
already exists.** `mkdir -p` does not prevent the following `chown` or
`chmod` commands from running.

The recursive `chown` and `chmod` also affect existing files and
subdirectories. They do not delete file contents.

## 5. Make deployment permissions dynamic

In a deployment workflow, retrieve the UID/GID from the backend image
instead of hardcoding them.

For example, in a GitHub Actions step running on the deployment VPS:

``` yaml
- name: Prepare backend log directory
  run: |
    CONTAINER_UID=$(docker run --rm lwanzo/tex-backend:latest id -u)
    CONTAINER_GID=$(docker run --rm lwanzo/tex-backend:latest id -g)

    sudo mkdir -p /var/log/tex/backend
    sudo chown -R "$CONTAINER_UID:$CONTAINER_GID" /var/log/tex/backend
    sudo chmod -R 775 /var/log/tex/backend
```

Run this after the latest backend image has been built or pulled, and
before starting or recreating the service with Docker Compose. The
commands must run on the machine that owns the bind-mounted directory
(the VPS), not merely on a separate GitHub-hosted runner.

If your deployment workflow runs the commands on a GitHub-hosted runner
while the containers run on a remote VPS, execute the permission
commands over the same SSH deployment session on the VPS.

## 6. Does the Dockerfile user have host privileges?

Not automatically. The `node` username is defined inside the container,
but Linux filesystem permissions for bind mounts are evaluated using
numeric UID/GID values.

For example:

-   The container process runs as UID `1000`, GID `1000`.
-   The host directory is owned by UID `1000`, GID `1000`.
-   The container process can write there if the directory permissions
    allow it.

Running `chown` with `sudo` on the VPS assigns host ownership to those
numeric IDs. It does **not** grant the container user general host
access or host administrator privileges. The container can access only
paths exposed to it (such as the bind mount), subject to the applicable
permissions and container security settings.

One important consequence: a host process that also runs with UID `1000`
may have the same filesystem access to that directory. Choose a
dedicated UID/GID where practical.

## 7. Is `chmod 777` necessary?

No. `chmod 777` grants read, write, and execute permissions to everyone,
which is broader than necessary.

Prefer matching the host directory's owner/group to the container
process and using `775` (or a more restrictive mode where appropriate):

``` bash
sudo chown -R "$CONTAINER_UID:$CONTAINER_GID" /var/log/tex/backend
sudo chmod -R 775 /var/log/tex/backend
```

Use `777` only if you deliberately want every local user and process to
have write access and understand the security implications.

## 8. Final checklist

1.  The NestJS process runs as the expected non-root user in the Docker
    image.
2.  The UID/GID are retrieved from the image used for deployment.
3.  The host directory `/var/log/tex/backend` exists on the VPS.
4.  The host directory is owned by the container process's UID/GID.
5.  The Compose service bind-mounts that directory to `/app/logs`.
6.  The NestJS application writes logs under `/app/logs`.
7.  The workflow prepares permissions on the VPS before starting the
    container.

With this setup, log files are stored on the VPS at
`/var/log/tex/backend` and are accessible inside the container at
`/app/logs`.
