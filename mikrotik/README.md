# MikroTik RouterOS backup (Ansible)

Playbooks to back up MikroTik devices using the `community.routeros` collection: a **binary** `.backup` and a text **export** `.rsc` (with `show-sensitive`).

## Prerequisites

1. Install collections:

   ```bash
   ansible-galaxy collection install -r mikrotik/requirements.yml
   ```

2. On the backup delegate host, install SCP support for `net_get`:

   ```bash
   pip install --user paramiko scp
   ```

3. **Your inventory** (static inventory in another repo or AAP) needs:
   - **`[network]`** — RouterOS devices only (SwOS is not supported by `community.routeros`)
   - A host entry for the backup server (hostname or IP via `ansible_host`) and SSH settings (`ansible_connection: ssh`, credentials)
   - Variables (see [`group_vars/all.yml`](group_vars/all.yml)):
     - **`backup_delegate_host`** — that host’s **inventory name** (not necessarily the DNS name Ansible connects to)
     - **`backup_dest_dir`** — directory on the delegate for `.backup` and `.rsc` files
   - Router login on **`network`** hosts: `ansible_user` / `ansible_password` (or keys) — vault in shared environments
   - Optional `backup_password` — encrypts the binary `.backup`
   - [`group_vars/network.yml`](group_vars/network.yml): `network_cli` / `paramiko` on the `network` group

Example shape (values live in your inventory repo only):

```ini
[network]
router1
router2

[backup]
backuphost

[backup:vars]
ansible_connection=ssh
ansible_user=CHANGEME
```

```yaml
# group_vars/all.yml (inventory repo)
backup_delegate_host: backuphost
backup_dest_dir: CHANGEME
```

## Playbooks

| Playbook | Purpose |
|----------|---------|
| [`backup.yml`](backup.yml) | Binary + `.rsc` export to `backup_dest_dir` on `backup_delegate_host` |
| [`facts.yml`](facts.yml) | Connectivity / facts smoke test only |

## Run backup

```bash
ansible-playbook -i <your-inventory> mikrotik/backup.yml
ansible-playbook -i <your-inventory> mikrotik/backup.yml --limit <router-inventory-name>
```

`--limit` on routers is fine; delegate tasks use `run_once` where appropriate.

### Artifacts

Per device, per run:

- `{backup_dest_dir}/{timestamp}_{inventory_hostname}.backup`
- `{backup_dest_dir}/{timestamp}_{inventory_hostname}.rsc`

Temporary files are removed from the router even if transfer fails (`block`/`always` cleanup).

## Verify

1. Confirm both files exist on the delegate under `backup_dest_dir`.
2. On the router: `/file print` — no leftover timestamped backup files.
3. Smoke test: `ansible-playbook -i <your-inventory> mikrotik/facts.yml`.

## Restore (manual, on device)

- **Text export:** review the `.rsc`, then `/import file-name=...` (merges config).
- **Binary:** `/system backup load name=...` (full restore, **same RouterOS version**, reboot). Use password if the backup was encrypted.

Exports with `show-sensitive` contain many service secrets; binary backups hold additional items (e.g. local user passwords, certificates). Protect `backup_dest_dir` (mode `0700`) and restrict access to the delegate host.

## Do not use

`ansible.builtin.fetch` against RouterOS — use `ansible.netcommon.net_get` after creating files on the device with `community.routeros.command`.