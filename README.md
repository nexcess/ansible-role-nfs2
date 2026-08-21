# ansible-role-nfs2

This role installs and configures an NFS kernel server, handling the package, service, and
config-path differences between RedHat- and Debian-family hosts so a playbook only needs to
declare which directories to export and to whom.

## Requirements

Ansible 1.4 or higher.

## Role variables

```yaml
nfs_exported_directories: []
nfs_ports:
  - {name: LOCKD_TCPPORT,       value: 32803}
  - {name: LOCKD_UDPPORT,       value: 32769}
  - {name: MOUNTD_PORT,         value: 892}
  - {name: RQUOTAD_PORT,        value: 875}
  - {name: STATD_PORT,          value: 662}
  - {name: STATD_OUTGOING_PORT, value: 2020}

rpc_nfsd_args:  ""
rpc_statd_args: ""
rpc_bind_args:  ""
rpc_nfsd_count: 32
```

`rpc_nfsd_args`, `rpc_statd_args`, `rpc_bind_args`, and `rpc_nfsd_count` are only written to the
config file when `backnet_addr` is defined — see [AGENTS.md](AGENTS.md#conventions).

## Dependencies

None (`meta/main.yml` declares no role dependencies).

## Example playbook

```yaml
- role: nexcess.nfs
  nfs_exported_directories:
    - path: /export/test1
      hosts:
        - {name: 192.168.0.0/16, options: ["ro", "sync"]}
        - {name: 10.0.0.5, options: ["rw", "sync", "no_root_squash"]}
    - path: /export/test2
      hosts:
        - {name: "*", options: []}
```

`nexcess.nfs` is the name this role is installed under in `ansible-playbook-nocworx`'s
`requirements.yml` (`src: ansible-role-nfs2`, `name: nexcess.nfs`) — not `atsaki.nfs` (the
upstream role's original Galaxy name) and not `nfs2` (this repo's own name).

## Development

See [AGENTS.md](AGENTS.md) for the file map, task flow, and available commands (no CI, lint, or
test suite is configured in this repo).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

BSD

## Author information

This role was created in 2014 by Atsushi Sasaki (@atsaki).
