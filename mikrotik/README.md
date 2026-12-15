# MikroTik RouterOS backup

Backs up hosts in the **`network`** inventory group to a Linux backup server: binary `.backup` plus `show-sensitive` `.rsc`.

How it works:

1. Each router saves `<timestamp>_<host>.backup` and `.rsc` locally.
2. `ansible.netcommon.net_get` downloads both over the existing `network_cli` session to a temporary directory on the controller/EE.
3. Older backups on the router are pruned, keeping the newest `backup_device_keep` pairs (default 3).
4. A second play on `backup_host` copies the files into `backup_dir` (mode `0600`) and removes the temporary directory.

## AAP job template

### Extra variables (YAML)

Keep these in the job template only; they are not stored in the repo.

```yaml
---
backup_host: <inventory_hostname_of_linux_backup_server>
backup_dir: <absolute_path_on_backup_host>
```

- **`backup_host`**: inventory name of the backup server. It must be a host in the job's inventory.
- **`backup_dir`**: directory on that host for `.backup` and `.rsc` files.

### Credentials (job template)

Attach **both** credentials to the job template:

| Credential | Type | Used for |
|------------|------|----------|
| MikroTik / RouterOS | **Network** | Hosts in `network` |
| Linux backup server | **Machine** | Host named in `backup_host` |

`network_cli` does not read `ANSIBLE_NET_USERNAME`, so [`group_vars/network.yml`](group_vars/network.yml) maps that variable to `ansible_user` for routers. Router SSH uses the key ansible-runner loads into the job ssh-agent, which is the Machine credential key, so that key must be accepted by the routers. The Machine credential's user applies to `backup_host`.

### Job settings

- Inventory includes `network` routers and the `backup_host` Linux host.
- **Privilege escalation:** off (`become: false` in playbook).
- Execution environment: `community.routeros`, `ansible.netcommon`, and `ansible-pylibssh` (`libssh`).

## Run locally

```bash
ansible-galaxy collection install -r mikrotik/requirements.yml
ssh-add <path_to_router_key>
export ANSIBLE_NET_USERNAME=<router_user>
ansible-playbook -i <inventory> mikrotik/backup.yml \
  -e backup_host=<backup_host> \
  -e backup_dir=/path/on/backup/host
```

`ssh-add` is required because the playbook does not set `ansible_private_key_file`. Pass `-e ansible_user=...` instead of `ANSIBLE_NET_USERNAME` when you are not using the Network credential environment.

## Defaults

- [`group_vars/network.yml`](group_vars/network.yml): `network_cli`, `libssh`, router credential mapping.
- [`group_vars/all.yml`](group_vars/all.yml): `backup_staging_dir`, `backup_device_keep`.
