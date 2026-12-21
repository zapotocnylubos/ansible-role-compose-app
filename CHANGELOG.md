# Changelog

## 1.0.3 (2026-12-21)

- A `.env` file in a stack's directory, a compose file naming another project, and a port published on every address
  are refused before anything of the stack is written. Its secrets, files and compose file used to be written first,
  and stayed on the host after the refusal. A compose file that includes or extends another file, which may be in
  the stack's directories, is checked once those are copied, still before the compose file is written.

## 1.0.2 (2026-12-21)

- A compose file whose `name:` is not the stack's name is refused, as the README has always said. It used to be
  deployed under the stack's name, while the dump, run in the stack's directory, looked for the file's own project. A
  running stack whose compose file names another project now fails its deploy: set the compose file's `name:` to the
  stack's name, and the same containers and volumes go on. Renaming the stack instead deploys it afresh on new, empty
  volumes. Every other stack is left as it is.
- The README's way to remove every stack works: the last one is removed by hand, as the role would, before the empty
  list is applied, and the refusal of an empty list says so. Deleting its `.compose-app` file alone, as the README
  and the refusal used to say, left it running.
- The README says what drift check mode reports, a stopped, removed or replaced container among it, and that the next
  apply puts it right. The tests now cover each case, an empty dump, `network_mode: host`, a `.env` file, a misnamed
  compose file, and a stack of a listed stack's name.
- The upgrade itself changes nothing on a running host whose compose files carry their stack's name.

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
