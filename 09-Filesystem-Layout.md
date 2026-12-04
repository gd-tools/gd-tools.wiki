# Filesystem Layout

The workstation workspace and the server filesystem serve different purposes.
See [Organization Configuration](10-Organization-Configuration) for local
configuration and keys.

## Production paths

| Path | Contents |
| --- | --- |
| `/usr/local/lib/gd-tools` | Versioned agent binary and bootstrap archive with agent TLS material and service configuration. |
| `/etc/systemd/system` | gd-tools service units. |
| `/etc/caddy` | Caddyfile and managed site files. Other native services use their own configuration directories under `/etc`. |
| `/var/gd-tools/data` | Application directories and Compose files, mail data under `vmail`, Caddy storage under `caddy`, and backup hooks under `hooks`. |
| `/var/gd-tools/backup` | Default Borg repository. |
| `/var/lib/gd-tools` | Other persistent agent and system deployment state. |
| `/var/gd-downloads` | Downloaded deployment artifacts. |
| `/run/gd-tools` | Runtime state and locks. |
| `/usr/local/bin` | Generated helper commands, including Borg and applicable application helpers. |

The agent service uses the system journal. Borg job logs are under
`/var/log/borg`. Check the logging configuration of the service you are
diagnosing.

Paths tell you where to inspect state. They do not define everything needed for
disaster recovery. Use the actual archive contents and the separate backup of
the workstation workspace when planning a
[restore](04-Regular-Maintenance#backups-and-recovery).
