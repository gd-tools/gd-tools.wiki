# Workstation and Production Agent

`gdt` reads the organization workspace, reconciles DNS through configured
providers, and sends deployment requests. The production agent applies those
requests locally and runs service-specific operations. The two sides have
different credentials and responsibilities.

## Bootstrap and version check

`gdt` checks the target agent over mTLS. If a compatible agent does not respond,
`gdt` connects over SSH using the organization's deployment key, uploads the
embedded agent and bootstrap files over SFTP, and starts the systemd service.
It then retries the mTLS handshake. The bootstrap uses the server IPv4 address
and configured SSH port. `gdt login` uses the selected server's FQDN. Unknown or
changed SSH host keys fail verification against the workstation's
`~/.ssh/known_hosts`. Establish trust for the actual connection address
through a trusted channel before deploying.

## Mutual TLS

Server registration generates a CA and a client and agent certificate pair for
that server. The agent receives its own key and certificate and the public CA
certificate. The CA private key and client private key stay in the organization
workspace. The agent verifies client certificates against that CA. The client
verifies the server certificate against the expected CA and FQDN.

The agent is a privileged systemd service. mTLS authenticates the management
channel. It does not sandbox requested operations or protect secrets on a host
after compromise. Protect the workstation workspace, the root SSH deployment
key, and the production host separately. DNS provider credentials are used by
the workstation. The production host holds credentials necessary for its local
services, including public TLS material obtained by Caddy.

See [Certificates & ACME](06-Certificates-&-ACME) for public certificates and
[Filesystem Layout](09-Filesystem-Layout) for on-disk locations.
