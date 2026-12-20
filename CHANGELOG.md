# Changelog

## 1.0.1 (2026-12-20)

- A dump still running after an hour is stopped and fails the deploy, naming the stack; a hung dump used to hold the
  deploy for good. A stack whose dump rightly takes longer now fails its deploy. Only the command on the host is
  stopped: a dump it ran in a container, such as `docker compose exec`, may still run there.
- The README's restore works on a database the new version migrated: it picks the upgrade's first dump by its time
  and copies it aside, runs with `sudo`, and empties the schema in the same transaction before the dump fills it.
  Dumps already on disk restore this way, a plain `pg_dump` included.
- The upgrade itself changes nothing on a running host.

## 1.0.0 (2026-12-18)

- `tasks_from: deploy` for another role's own stack, with `dir` and `recreate`; `public` for services besides the
  proxy that publish on every address.
- Deploys a host's Compose stacks from the projects' own compose files, rendered as templates, with secrets as
  root-only files, copied directories that follow deletions, and a wait until every service is healthy.
- A dump through the project's own command before every change of a running stack, the newest three kept.
- Refuses a non-proxy service published on every address, a `.env` file, and an empty list on a host with stacks.
- Recreates a stack whose secrets or files changed; stops stacks dropped from the list, keeping their data; logs in
  to and out of registries.
- Molecule tests on Debian 13 and Ubuntu 24.04 with Docker from the docker role and a registry that wants a password.
