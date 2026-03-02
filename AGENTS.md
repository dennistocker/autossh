## Cursor Cloud specific instructions

### Overview

AutoSSH is a single-file bash script (`autossh`) that automates SSH login using `expect`. There is no build system, package manager, or test framework.

### System Dependencies

- `expect` (required) — generates and runs expect scripts for automated SSH login
- `ssh`, `awk`, `bash` — standard Unix tools (pre-installed on most systems)

### Running / Testing

- Install: `sudo cp autossh /usr/local/bin/autossh`
- Usage: `autossh` (interactive menu) or `autossh <number>` (direct connect)
- Config: `~/.autosshrc` — pipe-delimited format: `name|ip|user|password|port|is_bastion`
- Lint: `shellcheck autossh` (reports style suggestions; existing warnings are known)
- Syntax check: `bash -n autossh`

### Local E2E Testing

To test locally without a remote server, start a local SSH server:
```
sudo /usr/sbin/sshd -p 22
echo 'test-server|127.0.0.1|root|<password>|22|0' > ~/.autosshrc
autossh 1
```

### Gotchas

- The script writes a temporary expect file to `/tmp/.login.sh` — do not run multiple autossh instances concurrently.
- Default port is `10022` if the port field is left empty in `~/.autosshrc`.
- `autossh` requires a real TTY (terminal) to work; it cannot be tested via piped stdin in non-interactive mode — use `autossh <number>` for non-interactive server selection.
