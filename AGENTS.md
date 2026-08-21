# ansible-role-nfs2

Ansible role that installs and configures an NFS kernel server on RedHat- and Debian-family hosts.

## Architecture in a paragraph

The role exists to give playbooks a single, OS-agnostic way to stand up an NFS server: callers
declare which directories to export and to whom, and the role handles package names, service
names, and config file paths that otherwise differ between RedHat and Debian. `tasks/main.yml` is
the only task file — it loads the matching `vars/<ansible_os_family>.yml` (with a further
`vars/RedHat-7.yml` override layered on for RHEL 7, whose NFS service is named differently from
RHEL 6/8), writes NFS/rpcbind config values with `lineinfile`, renders `/etc/exports` from
`templates/exports.j2`, and flushes handlers mid-run so the config changes apply before exports
are evaluated. The role has no dependencies (`meta/main.yml`) and no test suite, CI, or lint
config — nothing here confirms this role installs cleanly beyond manual verification.

## File map

```
defaults/
  main.yml          # exported dirs, NFS port map, rpc.nfsd/rpc.statd/rpcbind arg strings
handlers/
  main.yml          # refresh exports (exportfs -ra), restart nfs services
meta/main.yml        # Galaxy metadata; no role dependencies
tasks/main.yml        # only task file: install packages, write config, render exports, manage services
templates/
  exports.j2        # renders /etc/exports from nfs_exported_directories
vars/
  Debian.yml         # nfs-kernel-server package/service names, default owner/group, config path
  RedHat.yml         # nfs-utils/rpcbind package/service names, default owner/group, config paths
  RedHat-7.yml       # overrides nfs_services for RHEL 7 (nfs-server replaces nfs)
```

## Commands

No build, test, or lint tooling is configured in this repo — no CI workflow, `.ansible-lint`,
`.yamllint`, or `molecule/` scenario exists. The closest available check is a manual syntax
check against a playbook that includes the role:

```bash
ansible-playbook --syntax-check path/to/playbook.yml
```

## Conventions

- OS-specific values (package names, service names, config file paths, default owner/group) live
  in `vars/<ansible_os_family>.yml`, never in `tasks/main.yml` — add a new OS by adding a vars
  file, not a task-level conditional.
- `backnet_addr` gates whether `RPCNFSDARGS`, `RPCNFSDCOUNT`, `STATDARG`, and `RPCBIND_ARGS` get
  written at all; it's referenced only in `when` conditions and is never defined in `defaults/`,
  so callers must set it themselves to opt into those config lines.
- The NFS service is stopped and disabled when `nfs_exported_directories` is empty, and
  (re)started/enabled otherwise — both driven off whether `/etc/exports` or the port config
  actually changed in the same run (`exports.changed`, `ports.changed`).

## See also

- [README.md](README.md) — usage and example playbook
