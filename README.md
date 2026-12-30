# trim-branches

CLI that finds and deletes remote Git branches already merged into your base branch.

[![npm](https://img.shields.io/npm/v/trim-branches)](https://www.npmjs.com/package/trim-branches)
[![License: MIT](https://img.shields.io/npm/l/trim-branches)](https://github.com/amir-valizadeh/trim-branches/blob/main/LICENSE)

## Quick start

```bash
npx trim-branches --dry-run   # preview merged remote branches
npx trim-branches             # prompt before deleting from origin
```

Global install (`package.json` exposes the `git-trim` binary):

```bash
npm install -g trim-branches
git-trim --dry-run
```

## Examples

```bash
# Use a different base branch
trim-branches --main master --dry-run

# Also delete develop if it has been merged
trim-branches --no-keep-develop

# Skip confirmation prompt
trim-branches --force
```

## Options

| Flag | Description | Default |
| :--- | :--- | :--- |
| `-m, --main <branch>` | Base branch to check merges against | `main` |
| `-d, --dry-run` | Print matching branches without deleting | `false` |
| `-f, --force` | Delete without asking for confirmation | `false` |
| `--no-keep-develop` | Allow deleting `develop` if merged | Keeps `develop` |
| `-V, --version` | Output version number | |
| `-h, --help` | Display help for command | |

## Safety & requirements

- Protects your `--main` branch, `HEAD`/symbolic refs, and `develop` (unless `--no-keep-develop` is passed).
- Displays each branch's last commit, author, and relative date before prompting.
- Requires Node.js >= 14 and `git` configured with an `origin` remote.

## License

[MIT](https://github.com/amir-valizadeh/trim-branches/blob/main/LICENSE)
