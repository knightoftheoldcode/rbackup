# Host mode

rbackup's default mode backs up a user's home directory. Host mode backs up a server's own configuration as root: built first for a Proxmox VE node, where the config that matters lives in `/etc` and the cluster database rather than in anyone's home.

It covers `/etc` (including `/etc/pve` as plain files), a consistency-checked SQLite dump of `/var/lib/pve-cluster/config.db`, rebuild inventory (`pveversion -v`, package lists, `qm list`, `pct list`, disks, addresses), and `/root`. Guests (VMs and containers) are out of scope: use `vzdump` or Proxmox Backup Server for those.

Same storage design as home mode: one restic repo per install under its own prefix in a B2 bucket, through the S3 API, with a key scoped to that prefix that can't delete.

## Install (as root)

1. The bucket needs the lifecycle rule "keep prior versions for 30 days". With a no-delete key, restic's deletes (prune, lock files) only hide files, and the rule is what removes them later; without it, pruned data is billed forever. The shared `rbackup` bucket has it already; set it on any new bucket.

   Create a no-delete key scoped to the install's prefix:

   ```bash
   b2 key create --bucket <bucket> --name-prefix <install-id>/ <install-id> listBuckets,listFiles,readFiles,writeFiles
   ```

2. Install the script and config:

   ```bash
   apt install restic sqlite3 curl
   install -m 755 rbackup-host /usr/local/sbin/rbackup-host
   install -d -m 700 /etc/rbackup-host /var/cache/restic
   install -m 600 env.example /etc/rbackup-host/env    # then fill it in
   (umask 077; openssl rand -base64 32 > /etc/rbackup-host/password)
   ```

   Store the password in your password manager straight away. Without it the backups can't be restored.

   Optional: leave out large files you can download again (cloud images, ISOs), one pattern per line:

   ```bash
   printf '%s\n' /root/images > /etc/rbackup-host/excludes
   ```

3. First run:

   ```bash
   rbackup-host init
   rbackup-host backup
   rbackup-host restore-test
   rbackup-host snapshots
   ```

4. Schedule:

   ```bash
   cp rbackup-host*.service rbackup-host*.timer /etc/systemd/system/
   systemctl daemon-reload
   systemctl enable --now rbackup-host.timer rbackup-host-maint.timer
   systemctl list-timers 'rbackup-host*'
   ```

## Schedules

| Job | When | Notes |
|---|---|---|
| backup | daily 02:30 | up to 20 minutes' jitter; catches up after downtime; exit 3 (unreadable files) counts as success; stays on one filesystem (`/etc/pve` included by name) |
| forget + prune, check, restore test | Sunday 03:30 | keeps 7 daily, 4 weekly, 12 monthly, 100 yearly; `check --read-data-subset=1G`; restores the `config.db` dump and runs `PRAGMA integrity_check`; every step runs even if one before it fails, and the job exits with the first failure |

Jobs take a lock (`/run/rbackup-host.lock`), so when both timers catch up at boot, or a manual run overlaps a timer, the second waits up to 2 hours instead of failing on restic's repo lock. With `HEALTHCHECK_URL` set, each job pings start, then success or its exit code (75 if it gave up waiting for the lock).

## Restore

```bash
set -a; . /etc/rbackup-host/env; set +a
restic restore latest --host <install-id> --target /tmp/restore
```

To rebuild a node: reinstall Proxmox and restore `/etc` files as needed. Then put the cluster database back:

```bash
systemctl stop pve-cluster
# pmxcfs runs config.db in WAL mode: stale -wal/-shm files from the fresh
# install would be replayed onto the restored database.
rm -f /var/lib/pve-cluster/config.db-wal /var/lib/pve-cluster/config.db-shm
install -o root -g root -m 600 /tmp/restore/var/backups/rbackup-host/config.db /var/lib/pve-cluster/config.db
systemctl start pve-cluster
```

## Status

- Running on a Proxmox VE node against B2 since 2026-12-18: daily backups, and weekly forget and prune on the no-delete key, check and restore test all passing.
- Plain restic and systemd for now. A later step could fold it into resticprofile as a second profile (a `run-before` hook for the dump, system-level schedules) to match home mode.
