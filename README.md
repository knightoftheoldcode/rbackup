<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/kotoc-mark.svg">
    <img src=".github/assets/kotoc-mark-light.svg" alt="Knight of the Old Code: a heater shield holding a terminal prompt" width="64">
  </picture>
</p>

<h1 align="center">rbackup</h1>

<p align="center">Hourly home directory backups to Backblaze B2, with restic and resticprofile.</p>

<p align="center">A <a href="https://github.com/knightoftheoldcode">Knight of the Old Code</a> project · <a href="https://knightoftheoldcode.dev">knightoftheoldcode.dev</a></p>

---

Hourly home directory backups to Backblaze B2 with [restic](https://restic.net), scheduled and managed by [resticprofile](https://creativeprojects.github.io/resticprofile/). Works on macOS (launchd) and Linux (systemd); Windows is planned.

Part of the DevLab. Read more at [Knight of the Old Code](https://knightoftheoldcode.dev/projects/rbackup).

## How it works

- **One restic repo per install.** Each machine (or each OS on a dual-boot machine) backs up to its own prefix in one B2 bucket, with its own repo password and its own B2 application key scoped to that prefix. A leak on one machine never exposes another.
- **A fixed install ID**, not the live hostname, is restic's `--host`, the B2 prefix and the 1Password item name, so renaming a machine never orphans its snapshots.
- **Secrets live in 1Password.** Setup reads them once and writes `~/.config/rbackup/` (mode 700, files 600). Scheduled runs only read those files.
- **Schedules:** backup hourly (skipped on battery under 20%), forget + prune weekly, and a weekly check that reads back 1 GiB of data and then restores a canary file and compares it. The weekly slots default to Sunday 03:00 (forget) and 05:00 (check); `rbackup-setup --forget-at "Wed 03:30" --check-at "Wed 05:00"` gives an install its own, so installs sharing one B2 account can be staggered and kept away from midnight UTC, when B2's daily caps reset.
- **Alerting:** optional healthchecks.io pings on every backup (exit code only, never file paths), plus `rbackup doctor`.

## Layout

```
bin/rbackup             wrapper: doctor, restore-test, rotate-logs, summary, or any resticprofile command
bin/rbackup-setup       one-time / idempotent setup for an install (macOS and Linux)
completions/            tab completion: rbackup.bash (bash), _rbackup (zsh), installed by rbackup-setup
config/*.toml.tmpl      resticprofile config, rendered per machine by rbackup-setup
excludes/*.txt          restic exclude files: common.txt plus one per OS
host/                   host mode: root backups of a server's own config (Proxmox VE first); see host/README.md
```

## Setting up an install

Usually run by the OS setup repo (`setup-backup`), which installs the tools first.

1. **B2:** create a private bucket (encryption on), and an application key restricted to that bucket and the prefix `<install-id>/`.
2. **1Password:** create a Password item named `rbackup <install-id>` with fields:
   - `repository`: `s3:https://s3.<region>.backblazeb2.com/<bucket>/<install-id>`
   - `key-id`, `app-key`: the B2 application key
   - `password`: leave empty; setup generates it inside 1Password
   - `healthcheck-url` (optional): a healthchecks.io ping URL, period 1 day, grace 1 day

   The 1Password desktop app needs Settings > Developer > "Integrate with 1Password CLI" turned on.
3. **Run setup**, then take the first snapshot by hand, then run setup again to schedule:

   ```bash
   bin/rbackup-setup --id <install-id> --op-vault <vault>
   rbackup backup
   bin/rbackup-setup --id <install-id> --op-vault <vault>
   rbackup doctor
   ```

Setup links `rbackup` into `~/.local/bin`. If that directory isn't on your login shell's PATH (stock macOS), it adds one marked line to `~/.zprofile` (zsh) or `~/.bash_profile` / `~/.profile` (bash).

On macOS, give `/opt/homebrew/bin/resticprofile` (and `restic`) Full Disk Access in System Settings > Privacy & Security, or the scheduled jobs silently skip protected folders. `rbackup doctor` catches it through the canary restore.

On macOS the scheduled jobs are LaunchAgents in the login session, so they run while you're logged in and launchd loads them again after a restart. Setups from before this ran them in the background session, which macOS doesn't reload after a restart: re-run setup once to move them. `rbackup doctor` reports any job launchd hasn't loaded.

## Everyday use

```bash
rbackup snapshots                  # list this install's snapshots
rbackup doctor                     # schedules, latest snapshot age, canary restore
rbackup summary                    # last 5 scheduled runs per job (backup/check/forget)
rbackup summary backup --count 20  # more history, one job only
rbackup status                     # one line: ok, running, failed, stale or none
rbackup status --json              # the same for status bars and scripts
rbackup restore latest --target /tmp/restore --include /Users/me/Documents/file.txt
rbackup mount ~/mnt                # browse snapshots (needs macFUSE / FUSE)
```

Tab completion covers rbackup's commands, `--color=`, `summary`'s jobs and `--count`, and the common resticprofile commands; setup installs it for bash (`completions/rbackup.bash`, loaded by bash-completion) and zsh (`completions/_rbackup`, plus a small `~/.zshrc` block). Open a new shell after setup.

rbackup's own reports (`doctor`, `summary`, `restore-test`) are colored on a terminal: green for healthy, red for failures, yellow for lock waits and other details. Pipes, logs and scheduled runs stay plain. `NO_COLOR` or `TERM=dumb` turns color off; `--color=always|never` as the first argument (or `RBACKUP_COLOR`) overrides, for example `rbackup --color=always summary | less -R`.

`rbackup summary` reads the `schedule-log` files under `$RBACKUP_LOGS` (each job's own `backup.log`/`check.log`/`forget.log`, plus the rotated `.1` from `rotate-logs`), not the repository itself, so it only ever sees *scheduled* runs (the ones launchd/systemd triggered) — a manual `rbackup backup` from a terminal doesn't go through `schedule-log` and won't show up. Each row is a start time, status, duration, and job-specific stats (files new/changed and data added for backups; snapshots removed and repo size remaining for forget; the restore-test result for check). When a job's wall-clock time runs far longer than restic's own reported duration, the row calls that out: the restic process itself finished quickly, but resticprofile didn't log that the job was done until much later, which points at a stall in between (asleep, no network, something else holding the lock) rather than a slow backup.

Never run `resticprofile --dry-run schedule`: it creates the real scheduled jobs.

`rbackup status` answers "are backups healthy right now?" from local files only (the schedule logs and the scheduler; no network, no repository), so a status bar can run it every minute. The first state that applies wins: `running` (a scheduled job is in progress), `none` (no scheduled backup logged yet), `failed` (the last backup errored or was cut short, or the last restore-test failed), `stale` (no successful backup in 26 hours, the same window as `doctor`), otherwise `ok`. It exits 0 for `ok` and `running` and 1 otherwise. `--json` prints one object with `state`, `reason`, `last_backup`, `age_seconds`, `restore_test`, `restore_test_at`, `running` and `install`, plus `text`, `tooltip` and `class` in the shape Waybar's custom modules read, so it drops into Waybar as is.

Schema 2 (`"schema": 2`) adds, still from local state only:

- `jobs`: for `backup`, `forget` and `check`, `last_run` (`start`, `end`, `status`, `duration_seconds`, `detail`; backups add `files_new`, `files_changed`, `added`, `stored` and `snapshot`; forget adds `snapshots_removed`, `snapshots_kept` and `repository_size`; check adds `restore_test`) and `next_run`. Times are ISO 8601 with the local offset. `next_run` comes from the systemd timer and is `null` on macOS, where launchd has no next-run query.
- `repository`: `snapshots`, `size` and `as_of`, from the last successful forget (its kept snapshots and prune's remaining size), so they lag new backups until the next forget.

Missing values are `null`; the earlier keys are unchanged.

## License

rbackup is released under the [MIT License](https://opensource.org/licenses/MIT).
