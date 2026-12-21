# Ansible role: compose_app

[![CI](https://github.com/zapotocnylubos/ansible-role-compose-app/actions/workflows/ci.yml/badge.svg)](https://github.com/zapotocnylubos/ansible-role-compose-app/actions/workflows/ci.yml)

Deploys a host's Docker Compose stacks the same way every time. Each project keeps its `compose.yml` in git; this
role puts it on the host with its secrets and files, takes a dump before changing a running stack, and waits until
every service is healthy. From one server to a fleet, after
[`zapotocnylubos.baseline`](https://github.com/zapotocnylubos/ansible-role-baseline) and
[`zapotocnylubos.docker`](https://github.com/zapotocnylubos/ansible-role-docker).

## What you get

- **The project's own compose file**, rendered as an Ansible template, so a value that differs per host is a
  template variable, not a `.env` file.
- **Secrets as files only root can reach.** A secret in Vault becomes `/etc/compose-app/<stack>/<name>`, which the
  compose file mounts through `secrets:`, never a value in `environment`. A container reads it whatever user it
  runs as. Nobody else on the host can. A rotated secret reaches the containers: the role recreates them.
- **A dump before every change** of a running stack: a new compose file, secret or file. It runs the project's own
  command (`pg_dump`, `mysqldump`, …). A failed or empty dump stops the deploy, and so does one still running after
  an hour, with the stack named. The newest three stay next to the stack, as the way back. A change is remembered
  until a deploy succeeds, so a run stopped by a failed dump or an unhealthy service leaves the next run to dump and
  deploy in full.
- **Health is waited for.** A deploy succeeds only when every service with a healthcheck is healthy. When one is
  not, it fails and shows `docker compose ps` and the last log lines.
- **One port rule checked at deploy.** Only the proxy publishes on every address. A database published as a bare
  `5432:5432`, which Docker opens past the host's firewall, is refused with the service named, before anything of
  the stack is written; for a compose file that includes or extends another file, once the stack's directories are
  copied, before the compose file is.
- **Drift is visible.** Check mode reports a changed compose file, secret or file, and a stopped or removed
  container, or one replaced from another configuration, so a scheduled `--check` finds what was changed by hand. The
  next apply puts each back as the inventory has it.
- **Stacks removed from the list are stopped.** Their volumes and the data in their directories stay. An empty list
  on a host that runs stacks is refused, since that is more likely a lost variable file than a decision.
- Private images from registries that want a password. Three variables. Safe to run again.

## Requirements

- Docker Engine with the Compose plugin, for example from `zapotocnylubos.docker`.
- Debian 12 or 13, or Ubuntu 24.04.
- Projects whose compose files follow the usual rules: a healthcheck on every service that is not a job, a job
  reached through `depends_on: {condition: service_completed_successfully}`, exact image tags, `restart` set. Check
  them in the project's CI with a linter. The role checks only the port rule above.

## Install

```yaml
# requirements.yml
roles:
  - name: zapotocnylubos.compose_app
    src: git+https://github.com/zapotocnylubos/ansible-role-compose-app.git
    version: v1.0.3
collections:
  - name: community.docker
    version: 5.4.2
```

## Quick start

```yaml
# host_vars/shop.yml
compose_app_stacks:
  - name: shop
    compose: projects/shop/compose.yml.j2
    files:
      - projects/shop/caddy
    secrets:
      database_password: "{{ vault_shop_database_password }}"
    dump: docker compose exec -T database pg_dump -U shop shop
compose_app_registries:
  - host: ghcr.io
    username: deploy
    password: "{{ vault_ghcr_token }}"
```

```yaml
# projects/shop/compose.yml.j2, abridged: healthchecks, memory limits and log caps left out
name: shop
services:
  proxy:
    image: caddy:2.11.9
    restart: unless-stopped
    ports:
      - 443:443
    volumes:
      - ./caddy:/etc/caddy
  app:
    image: ghcr.io/example/shop:{{ shop_version }}
    restart: unless-stopped
    secrets:
      - database_password
    environment:
      DATABASE_PASSWORD_FILE: /run/secrets/database_password
  database:
    image: postgres:18.1
    restart: unless-stopped
    ports:
      - 127.0.0.1:5432:5432
secrets:
  database_password:
    file: /etc/compose-app/shop/database_password
```

```yaml
# playbook.yml
- name: Docker hosts
  hosts: docker
  become: true
  roles:
    - zapotocnylubos.docker
    - zapotocnylubos.compose_app
```

Paths in `compose` and `files` are relative to the playbook, or absolute.

## Options

| Variable                 | Default | What it does                                               |
| ------------------------ | ------- | ---------------------------------------------------------- |
| `compose_app_stacks`     | `[]`    | The stacks on this host, with the keys below.              |
| `compose_app_registries` | `[]`    | Registries to log in to: `host`, `username`, `password`.   |
| `compose_app_dir`        | `/srv`  | Each stack lives in `<dir>/<name>`.                        |

| Stack key      | What it does                                                                                     |
| -------------- | ------------------------------------------------------------------------------------------------ |
| `name`         | The project's name and directory. The compose file's `name:` must be the same.                   |
| `compose`      | The project's compose file on the controller, rendered as a template.                            |
| `files`        | Controller directories copied into the stack's directory, for read-only bind mounts. Files deleted there, or written by a container, are deleted on the host. Each needs a name of its own. |
| `secrets`      | `{name: value}`, written to `/etc/compose-app/<stack>/<name>`.                                   |
| `dump`         | A command printing the stack's data, run in the stack's directory before a deploy changes it.    |
| `wait_timeout` | Seconds for every service to become healthy (300).                                               |
| `public`       | Services besides the proxy that publish ports on every address, such as a VPN gateway.           |

**The secrets' path is the contract** between this role and a project's compose file:
`/etc/compose-app/<stack>/<name>`.

## For other roles

A role that deploys a stack of its own, such as `zapotocnylubos.pangolin`, renders its configuration and hands the
deploy to this role. It gets the same secrets, dump, health wait, port rule and drift check:

```yaml
# Resolved first: values handed to another role are evaluated there, where role_path and template lookups are its own.
- name: Render what the stack is deployed with
  ansible.builtin.set_fact:
    my_stack:
      name: pangolin
      compose: "{{ role_path }}/templates/compose.yml.j2"
      dir: /srv/pangolin
      secrets:
        config.yml: "{{ lookup('ansible.builtin.template', 'config.yml.j2') }}"
      public:
        - gerbil
      recreate: "{{ 'always' if my_config_files is changed else 'auto' }}"
  no_log: true

- name: Deploy the stack
  ansible.builtin.include_role:
    name: zapotocnylubos.compose_app
    tasks_from: deploy
  vars:
    compose_app_stack: "{{ my_stack }}"
```

Such a stack has no marker and is never removed by `compose_app_stacks`; a stack of the same name in that list is
refused. A relative path in its `compose` or `files` is relative to the playbook, so a calling role passes absolute
ones. The compose template is rendered here with the calling role's variables, which Ansible shares unless
`private_role_vars` is on.

`recreate` is `auto` unless the calling role says otherwise: every service is recreated when a secret or a file this
role wrote changed, since a running container keeps the file it mounted. `never` only when the compose file's labels
carry a hash of everything each service mounts, the secrets and files handed to this role included, so Compose itself
recreates exactly the services concerned; a secret left out of the labels would then never reach its container.
`always` recreates every service, for files the calling role rendered and mounts itself.

## Upgrading and rolling back

An upgrade is a new image tag in the compose file (or its template variable), applied: the role dumps the running
stack's data first, then recreates the services that changed. The way back is the same. Revert the commit that
changed the image tag and apply. The previous image is still in the registry.

When the new version changed the data too, the way back is the dump the upgrade's first run took, which holds the
data from before it. Copy it aside right away: only the newest three are kept, and every later deploy of the stack,
a retry or the rollback, takes another. The dumps are root's, named by the UTC time they were taken, such as
`20261218T120000.123456789Z.zst`, so the one wanted is the first named after the upgrade's first run started:

```sh
sudo ls -l /var/backups/compose-app/shop/
started=20261218T120000         # when the upgrade's first run started, UTC
dump=$(sudo ls -1 /var/backups/compose-app/shop/ | awk -v t="$started" '$0 >= t' | head -1)
sudo cp "/var/backups/compose-app/shop/$dump" /root/shop-before-upgrade.zst
```

The one picked is surely the upgrade's first only while a dump named before `started` is still listed. When none is,
the first may have been rotated away, and the one picked holds the new version's data: do not restore it.

Restore it before rolling back, so the old version does not start on the new version's data. For PostgreSQL 15 or
later, empty the schema in the same transaction, so a table or column only the new version made goes too and nothing
of it blocks the restore. The schema is made again with its default owner and grants, and the dump, a plain
`pg_dump`, fills it. This covers a database whose objects are all in `public`, restored by a superuser or the owner
of every object, as `POSTGRES_USER` is in the official image. Any other dump fails as a whole and leaves the data as
it was; a schema other than `public` that only the new version made stays.

```sh
sudo docker compose --project-directory /srv/shop stop app
( echo 'DROP SCHEMA public CASCADE; CREATE SCHEMA public AUTHORIZATION pg_database_owner;'
  echo 'GRANT USAGE ON SCHEMA public TO PUBLIC;'
  sudo zstd -dc /root/shop-before-upgrade.zst ) \
  | sudo docker compose --project-directory /srv/shop exec -T database \
      psql -U shop -v ON_ERROR_STOP=1 --single-transaction shop
```

Then revert the image tag and apply: the rollback dumps the restored data and starts `app` on the old image.

When `psql` cannot reach `database` at the restore, because the new version left it broken, roll back first. Stop the
stack (`sudo docker compose --project-directory /srv/shop stop`), since a stack with nothing running is not dumped,
and apply the rollback. Here, and only here, `app` starts on the new version's data for a moment, and the deploy may
fail its health wait; the role then keeps the deploy pending. Stop `app` again, restore as above, and apply once more.

A dump is taken whenever the compose file, a secret or a file changes and the stack runs. That includes a change that
does not touch the data, such as a memory limit. The dump runs against the new compose file and after the new secrets
are written. So a service renamed in the same change breaks it (rename in a deploy of its own), and the dump command
should use the database container's own credentials rather than read a secret file that may have just changed.
Keep passwords out of the command itself: it shows in Ansible's output.

## Recipes

**Back the data up** with [`zapotocnylubos.backup`](https://github.com/zapotocnylubos/ansible-role-backup), reusing
the dump command. The dumps this role keeps sit on the same disk; the backup is the copy that counts:

```yaml
backup_jobs:
  - name: shop-database
    command: cd /srv/shop && docker compose exec -T database pg_dump -U shop shop > "$BACKUP_DIR/shop.sql"
```

**Report the app's own metrics** to [`zapotocnylubos.monitoring`](https://github.com/zapotocnylubos/ansible-role-monitoring):
publish `/metrics` on loopback (`127.0.0.1:9200:9200`) and list it in `monitoring_agent_scrape_targets`. The agent
already collects every container's logs.

**Open the proxy's ports** with the baseline role, which filters what Docker publishes:

```yaml
baseline_firewall_open:
  - port: 443
```

**Remove a stack:** drop it from the list and apply. Its containers and network go, along with its compose file and
secrets. Its volumes, the rest of its directory and its dumps stay, for you to delete.

**Remove every stack:** the role refuses an empty list on a host that runs stacks, since that is more likely a lost
variable file than a decision. Drop all stacks but one from the list and apply, then remove the last by hand, as the
role would, and apply the empty list:

```sh
sudo docker compose --project-directory /srv/shop down
sudo rm /srv/shop/compose.yml /srv/shop/.compose-app
sudo rm -r /etc/compose-app/shop
```

Its volumes, the rest of its directory and its dumps stay, as for any removed stack.

## Good to know

- **Jobs** (`restart: "no"`) must be reached through another service's `depends_on` with
  `service_completed_successfully`. A job nothing depends on fails the health wait when it exits, even with
  status 0.
- **A service without a healthcheck** counts as healthy as soon as it runs, even if it crashes a second later.
- **On a failed deploy** the role stops there and leaves the containers as they are, so their logs can be read.
- **Images are pulled when missing.** A tag pushed again with other content is not pulled. Use a new tag for every
  release.
- **The port rule** treats a service named `proxy`, or one running a Caddy image, as the proxy. Any other service
  binds its ports to an address. `network_mode: host` is refused too. An address of your own, such as a public IP, is
  accepted: Docker publishes it past the host's firewall too, so declare it there.
- **Changing `compose_app_dir`** leaves the stacks deployed under the old one where they are: move or remove them by
  hand.
- **Registry credentials** are stored by Docker in `/root/.docker/config.json`, readable by root only,
  base64-encoded rather than encrypted. Registries dropped from the list are logged out of.
- **A `.env` file** in a stack's directory is refused: Compose would read it into the compose file. Write every
  value in the template.

## Development

```sh
bin/setup                   # the pinned tools in .venv, and the collections
.venv/bin/yamllint .
.venv/bin/ansible-lint
.venv/bin/molecule test     # Debian 13 and Ubuntu 24.04 containers with Docker inside: needs Docker
```

Molecule boots Debian 13 and Ubuntu 24.04 containers with systemd and installs Docker with the docker role. It also
runs a registry that wants a password. Nothing is pulled from Docker Hub but the registry itself. Check mode runs on
the fresh hosts and on the converged ones. The tests cover:
- a stack with a proxy, a job, a database volume, a secret, an env file and a bind-mounted directory with a symlinked
  file;
- the secret read by a container running as another user, and refused to an unprivileged host user;
- a rotated secret and a deleted file reaching the stack;
- the registry's credentials readable by root only;
- a run that fails at the dump, one whose dump prints nothing, and one whose dump hangs past its timeout, named in the
  failure, each leaving no partial dump and the containers as they were, and the next run still dumping and
  recreating;
- four deploys of new and old image tags, each after a dump, keeping three, with the data surviving;
- an upgrade that changes the data and is deployed again, its first dump found and copied aside as above, restored,
  and rolled back;
- a stack stopped as a whole, deployed on a new image without a dump;
- drift checks, clean, and with a stopped, removed and replaced container, an edited compose file, secret and file,
  each reported by check mode and put right by the next apply;
- a refused public port and `network_mode: host`, a compose file naming another project, and a `.env` file, in a new
  stack's directory or a running one's, each refused before the stack's directories or secrets are written, and a
  port published by a file the compose file includes, refused before the compose file is written; a stack
  that never becomes healthy (with its logs in the failure), and a refused empty list;
- a stack another role deploys, which the host-wide list never marks or removes, and one of a listed stack's name,
  refused;
- removing a stack while keeping its data, and logging out of a registry;
- removing the last stack by hand as above, then applying an empty list;
- at the end, past twice the health interval, every container healthy or a job exited with 0, none restarted and
  none killed for memory.

## License

MIT
