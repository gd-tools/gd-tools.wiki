# Server and Domain Commands

Run these commands from the organization workspace. The
[first-server walkthrough](02-Your-first-production-server) explains the
prerequisites, DNS, and SSH trust setup.

| Command | Effect |
| --- | --- |
| `gdt create server <host> <domain>` | Registers an existing server. Supply the actual `--ipv4` and `--ipv6` addresses for deployment. Use `--ssh-port` and `--tls-port` for non-default ports. |
| `gdt show server` | Lists registered servers. |
| `gdt show server <fqdn>` | Shows the server and makes it current for server-oriented commands. |
| `gdt update server <fqdn>` | Updates the server fields named by its flags. Inspect the help for the fields supported on update. |
| `gdt login` | Opens a root SSH session on the current server using the organization's deployment key and OpenSSH host verification. |
| `gdt create domain <domain>` | Registers a mail domain on the organization's designated mail server. Create the primary domain before deploying mail. |
| `gdt show domain` | Lists the configured domains. |
| `gdt update domain <domain>` | Updates supported mail domain settings locally. |

The default SSH and management ports are 22 and 5320. The CLI may select the
most recently changed server when no valid selection is stored. Select the
intended host explicitly before using server-oriented commands. Application
deployments resolve their own hosting server.

Save configuration changes before deploying. Registration does not create cloud
VMs, attach storage through a cloud API, or change public DNS. Before removing
resources, review [the deletion and backup limits](04-Regular-Maintenance).
