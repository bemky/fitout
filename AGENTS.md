# Repository Guidelines

## Project Structure

Fitout provisions macOS and migrates a development environment. The root entry points are `install.sh`, `audit.sh`, `backup.sh`, and `verify.sh`. They load shared shell helpers from `utils.sh` and defaults from `config`. The shell files in `scripts/` implement individual install stages. `scripts/migration.py` handles snapshots, restores, and verification, and `scripts/inventory.py` collects system and repository inventory. Update `Brewfile` for package changes and place reviewed configuration assets in `dotfiles/` using home-relative paths. See `README.md` for the full migration workflow.

## Development Commands

Use macOS, zsh, and Apple Command Line Tools with Python 3.9 or later. Package installation requires Homebrew. Run entry points as your regular user.

- `./install.sh --dry-run` previews provisioning. Run one stage with `./install.sh macos --dry-run`.
- `./audit.sh --report "$report"` inventories the source Mac. Use a private report path.
- `./backup.sh --destination "$destination" --dry-run` previews snapshot contents. `./backup.sh --verify "$snapshot"` checks an existing snapshot against its manifest.
- `./verify.sh --backup "$snapshot"` checks the provisioned Mac and compares restored data with the source snapshot.

## Coding Style

Match the surrounding code. Use two-space indentation in zsh and four spaces in Python. Use lowercase stage filenames and `snake_case` function names. Follow the existing uppercase convention for shared configuration variables such as `PROVISION_CONFIG`. Quote shell path expansions and use `pathlib.Path` for Python paths. The repository has no configured formatter or linter.

## Testing

The repository has no dedicated test suite or coverage target. Run `for file in *.sh scripts/*.sh config; do zsh -n "$file" || break; done` and `python3 -m py_compile scripts/*.py` for syntax checks. Exercise the affected entry point in dry-run mode. For backup or restore changes, verify a test snapshot and trial-restore into a disposable environment.

## Commits and Pull Requests

Use short, imperative commit subjects, as in `Add first version of Fitout`. Describe the affected stages, user-facing behavior, and verification performed in the pull request. Link an issue when applicable. Keep credentials, private overrides, audit reports, and snapshots out of Git and pull request attachments.
