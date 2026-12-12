# Deployment Commands

Run deployment commands from the organization workspace. The first deployment
can bootstrap the agent automatically. See
[Workstation and Production Agent](05-Communication-between-Development-and-Production)
for the prerequisites and trust setup.

| Command | Target and scope |
| --- | --- |
| `gdt deploy` | Prepares the current server by checking the agent and bootstrapping it when needed. This preparation also checks reverse DNS and can reconcile the server's forward DNS. |
| `gdt deploy system` | Applies common infrastructure on the current server, through Borg setup at `gdt deploy 05-backup`. |
| `gdt deploy email` | Applies the system and mail stack through Roundcube on the current server, which must be the organization's mail server. |
| `gdt deploy nextcloud <fqdn>`, `gdt deploy owncloud <fqdn>`, `gdt deploy seafile <fqdn>`, `gdt deploy wordpress <fqdn>`, `gdt deploy redirect <fqdn>` | Applies the named instance on its configured server. |

Use `gdt deploy --help` for the numbered component commands. Those commands
also run their prerequisites. They are useful for diagnosis or deliberately
scoped changes. Use the complete deployment for the intended stack under normal
operation.

## Scope controls

- `--dry` previews deployment steps without sending agent requests. Run the
  actual service checks after applying a deployment.
- `--skip-dns` skips provider record updates. Reverse DNS checks and public
  DNS readiness for new Caddy routes can still apply.
- `--skip-mx` skips MX records, the SPF TXT update, and the MTA-STS alias in DNS
  reconciliation. It is not a switch for skipping the mail stack.
- `--skip-smtp2go` skips contact with the SMTP2GO API.
- `--upgrade` requests an APT upgrade after refreshing package lists. The
  application option `--pull` has a separate purpose.

## Caddy activation

Where a deployment supplies public DNS expectations for a new route, the agent
waits for the expected DNS records before publication. For changed files it
validates a temporary copy of the Caddy tree, including each intermediate
configuration, before applying atomic replacements file by file. Keep custom
imports inside the configuration tree so validation can use the copy.

The agent applies the saved Caddyfile even if the files have not changed. It
reloads a running Caddy without forcing the reload and validates the saved
configuration before starting an inactive service. If activation fails,
review the Caddy and agent logs and retry after correcting the cause.
Coordinate manual edits and reloads separately. See
[Certificates & ACME](06-Certificates-&-ACME) for what happens after local
activation.
