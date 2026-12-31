# Fitout

Provision a Mac with Homebrew and restore your dotfiles, projects, and local databases. Requires macOS and Apple Command Line Tools.

## Back up the old Mac

Pause apps and jobs that write to your projects, and download any iCloud files you need. Mount the encrypted drive at the `VAULT` path in `config`. Set `VAULT` in your private `PROVISION_CONFIG` if the drive mounts elsewhere.

```sh
./audit.sh
./backup.sh --dry-run
# Add --include "Documents/Local Exports" if you have that folder.
# Add --dump-postgres if migrating a local cluster. See the PostgreSQL setup below.
./backup.sh

# Use the exact snapshot path printed by backup.sh.
snapshot="REPLACE-WITH-PRINTED-SNAPSHOT-PATH"
./backup.sh --verify "$snapshot"
./audit.sh --backup "$snapshot"
```

Backups go to `$VAULT/snapshots`. Each audit writes a unique `audit-before-*.txt` report in `VAULT`, or `audit-after-*.txt` when given `--backup`. Use `--report` to choose a new report path and `--destination` or `BACKUP_DESTINATION` to override the backup directory. Each path supplied with `--include` must exist.

Backup and restore show the current step on an interactive terminal. Every two seconds, long steps show elapsed time. File scans also show entries and MiB read for that pass. Copy time alone does not indicate how much data has transferred. Redirecting stderr suppresses progress.

The snapshot includes `~/code` with Git history, untracked files, and ignored files. Before erasing, resolve `HIGH` findings, review `REVIEW` findings, trial-restore important data, and check your independent Time Machine backup. [Apple Silicon macOS Recovery](https://support.apple.com/guide/mac-help/macos-recovery-a-mac-apple-silicon-mchl82829c17/mac)

## Set up the new Mac

Run as your normal user. Clone outside `~/code` so Fitout can restore that directory in one operation.

```sh
xcode-select --install
# Continue after Command Line Tools finishes installing.
git clone https://github.com/bemky/fitout.git "$HOME/fitout"
cd "$HOME/fitout"
./install.sh --dry-run
./install.sh homebrew
./install.sh applications
./install.sh macos
./install.sh dock
```

Sign in to the Mac App Store before installing App Store apps. Run `./install.sh --help` for all stages and options.

To choose where macOS saves screenshots, run `./install.sh macos --screenshot-dir "$HOME/Pictures/Screenshots"`. The stage creates the directory if needed. Add `--dry-run` to preview the path.

## Restore files

Reconnect the encrypted drive and set `snapshot` to the verified backup path.

```sh
./install.sh dotfiles --backup "$snapshot" --dry-run
./install.sh dotfiles --backup "$snapshot"
# Request only paths present in your snapshot or in dotfiles/.
./install.sh dotfiles --backup "$snapshot" --path .ssh
./install.sh repositories --backup "$snapshot"
./install.sh development
```

Restore reports conflicts and preserves existing files. Review external symlinks and Git worktree or storage dependencies separately. Sign in to 1Password, test each GitHub SSH alias, and finish privacy permissions, license activation, and work enrollment.

### PostgreSQL and PostGIS

Before running the backup on the old Mac, select the source PostgreSQL major's client tools and a local role that can dump the whole cluster. Pause application writes during the dump.

```sh
# Example source cluster. Adjust the binary path, port, and role.
export MIGRATION_PGBIN="/opt/homebrew/opt/postgresql@17/bin"
export MIGRATION_PGHOST=/tmp MIGRATION_PGPORT=5432 PGUSER="$USER"
```

Add `--dump-postgres` to the backup command above to include databases and roles in `payload/postgres/cluster.sql`. Use the snapshot path printed by that run for `backup.sh --verify`, the final audit, and the restore.

Fitout defaults to PostgreSQL 18. Trial-restore into an empty cluster with a distinct bootstrap superuser and compatible extensions, including PostGIS. Match the source major where possible. [PostgreSQL restore documentation](https://www.postgresql.org/docs/current/backup-dump.html)

```sh
# Example target cluster already running on a private socket.
psql -X -v ON_ERROR_STOP=1 -h "$trial_socket" -p 55432 \
  -U provision_restore_admin -d postgres -f "$snapshot/payload/postgres/cluster.sql"
```

Check roles, extensions, and representative queries before using the restored cluster. To start the configured Homebrew services, run `./install.sh development --start-services`.

## Verify the new Mac

```sh
./verify.sh --backup "$snapshot"
```

## Save a change for next time

Edit `Brewfile` for packages and `config` for managed paths and Dock apps. Put portable files in `dotfiles/` under their home-relative paths.

```sh
cp -i "$HOME/.zprofile" dotfiles/.zprofile
git add dotfiles/.zprofile
git commit -m "Update shell profile"
git push

# On the next Mac, from the checkout containing that commit.
./install.sh dotfiles --path .zprofile
```

Keep secrets and machine-specific settings in your private snapshot. Set `PROVISION_CONFIG` to a local zsh file for per-machine overrides.
