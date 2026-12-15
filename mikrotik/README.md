# MikroTik RouterOS backup

Backs up hosts in the **`network`** inventory group to a Linux backup server: binary `.backup` plus `show-sensitive` `.rsc`.

## AAP job template

### Extra variables (YAML)

Usernames only — **not** passwords or keys (those come from credentials).

```yaml
---
backup_host: <inventory_hostname_of_linux_backup_server>
backup_dir: <absolute_path_on_backup_host>
network_backup_user: aludwar
linux_backup_user: aludwar
```

- **`backup_host`**: inventory name of the backup server (must be a host in the same inventory so the **Machine** credential injects `ansible_password` / SSH key into `hostvars[backup_host]`).
- **`backup_dir`**: directory on that host for `.backup` and `.rsc` files. Set only in extra vars.
- **`network_backup_user`**: SSH user for RouterOS / `network_cli` (must match the **Network** credential username).
- **`linux_backup_user`**: SSH user when `delegate_to` the backup server (must match the **Machine** credential username on that host).

### Credentials (job template)

Attach **both** credentials to the job template (order does not matter; AAP applies per host):

| Credential | Type | Used for |
|------------|------|----------|
| MikroTik / RouterOS | **Network** | Hosts in `network` |
| Linux backup server | **Machine** | Host named in `backup_host` |

Passwords and private keys stay in the credentials. RouterOS tasks use the Network credential through `network_cli`. The copy to the backup host runs `scp -O -i` with that same private key, staged on the backup host for the task and removed afterward. The backup host ssh-agent is not used.

### Job settings

- Inventory includes `network` routers and the `backup_host` Linux host.
- **Privilege escalation:** off (`become: false` in playbook).
- Execution environment: `community.routeros`, `ansible.netcommon`, and `ansible-pylibssh` (`libssh`). The backup host copies the files off the router with `scp -O -i` and the Network credential key.

## Run locally

```bash
ansible-galaxy collection install -r mikrotik/requirements.yml
ansible-playbook -i <inventory> mikrotik/backup.yml \
  -e backup_host=backuphost \
  -e backup_dir=/path/on/backup/host \
  -e network_backup_user=aludwar \
  -e linux_backup_user=aludwar
```

## Connection defaults

[`group_vars/network.yml`](group_vars/network.yml): `network_cli`, `libssh`.