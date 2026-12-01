# MikroTik RouterOS backup (Ansible)

Playbooks to back up MikroTik devices using the `community.routeros` collection: a **binary** `.backup` and a text **export** `.rsc` (with `show-sensitive`).

## Prerequisites

1. Install collections:

   ```bash
   ansible-galaxy collection install -r mikrotik/requirements.yml
   ```

2. On the backup delegate host (primary DNS name or fallback), install SCP support for `net_get`:

   ```bash
   pip install --user paramiko scp
   ```

3. **Your inventory** (not shipped in this folder) needs at least:
   - **`[network]`** — RouterOS devices only (SwOS switches are not supported by `community.routeros`)
   - **`[backup_delegate]`** — the host(s) used for `delegate_to` when copying backups (primary and fallback entries as separate hosts, same SSH settings)

4. **Required variables** (define in your inventory `group_vars`, e.g. `all.yml` or vault — see [`group_vars/all.yml`](group_vars/all.yml) for the list):
   - `backup_delegate_host_name` — DNS name tried first for backup storage
   - `backup_delegate_host_fallback` — used when `getent` cannot resolve the DNS name
   - `backup_dest_dir` — directory on the delegate where `.backup` and `.rsc` files are written
   - Router login: `ansible_user` / `ansible_password` (or keys) on **`network`** hosts — vault in shared environments
   - Optional `backup_password` — encrypts the binary `.backup` (set via vault)
   - **`[backup_delegate]:vars`**: `ansible_connection: ssh`, `ansible_user`, etc. ([`group_vars/backup_delegate.yml`](group_vars/backup_delegate.yml) is a template)

5. [`group_vars/network.yml`](group_vars/network.yml): `network_cli` / `paramiko` (required for reliable `net_get` over SCP)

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

Delegate resolution runs at the start of the backup play (`run_once` via `localhost`): if DNS resolution fails for `backup_delegate_host_name`, `backup_delegate_host_fallback` is used. **`--limit` on routers is fine** — resolution still runs in that play.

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