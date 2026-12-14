# php2shell

Deploys the PHP2Shell web challenge: a PHP 8.4.26 / Apache container that serves the
"NOVA Studio" storefront page and contains a flag at `/flag.txt`.

The role copies the trainer's files to the host unchanged and builds and runs the container with Docker.
It does not change the Dockerfile, the Apache or PHP configuration, `index.php`, or `flag.txt`.

- **Version:** 1.1.5
- **Platforms:** Linux (Debian)
- **Minimum Ansible version:** 2.12
- **Requires:** Docker Engine already installed and running on the VM

## What it does

1. Checks that the host runs Linux, the port settings are valid, and `docker info` succeeds.
2. Copies `Dockerfile`, `index.php` and `flag.txt` to `/opt/php2shell`.
3. Builds the `php2shell:8.4.26` image, but only if one of those files changed or the image is missing.
4. Runs the container in the background with `--restart unless-stopped`, publishing
   `0.0.0.0:80` on the host to port 80 in the container.
   The container is recreated only when the image or port settings changed.
5. Checks the deployment:
   - PHP inside the container is exactly `8.4.26`
   - `/flag.txt` exists in the container
   - `http://127.0.0.1:<port>/` returns HTTP 200 and the page contains `NOVA`

### Port conflicts

If a different container already publishes the same host port, the role stops with an error
naming that container. It does not remove it. Stop that container yourself, then run the role again.

## Contents

| File | Purpose |
|---|---|
| `files/Dockerfile` | `php:8.4.26-apache`, copies `index.php` to the web root and `flag.txt` to `/flag.txt`. |
| `files/index.php` | Static NOVA Studio landing page (Hungarian). |
| `files/flag.txt` | Challenge flag. |

## Variables

| Variable | Default | Description |
|---|---|---|
| `php2shell_root` | `/opt/php2shell` | Host directory for the build files. |
| `php2shell_http_port` | `80` | Host port to publish. The container always listens on 80. |
| `php2shell_bind_address` | `0.0.0.0` | Host address to bind. The HTTP check only runs for `0.0.0.0` or `127.0.0.1`. |
| `php2shell_image` | `php2shell:8.4.26` | Image tag to build. |
| `php2shell_container_name` | `php2shell` | Container name. |

## Example

Install Docker first. If the VM should be monitored, run the Elastic agent last:

```yaml
roles:
  - geerlingguy.docker
  - php2shell
role_vars:
  docker_edition: ce
  php2shell_http_port: 80
  php2shell_bind_address: "0.0.0.0"
```

To deploy only this role on a range that is already running:

```bash
ludus range deploy -t user-defined-roles --limit <PHP2SHELL_VM_NAME> --only-roles php2shell
```

## Verifying

On the VM:

```bash
docker ps
docker exec php2shell php -v
docker exec php2shell ls -l /flag.txt
curl -I http://127.0.0.1/
```

From a student machine connected to the range, open `http://<vm_ip>/`.

The role only checks that the challenge is up. It does not check that the intended exploit
works, so confirm that separately.

## License

MIT