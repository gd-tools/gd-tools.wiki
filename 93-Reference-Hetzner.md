# Reference Environment

Hetzner Cloud is the reference hosting environment. It gives the project a
concrete set of networking and storage assumptions without defining all of its
supported integrations.

## What to prepare

- Create the Ubuntu server through the provider and arrange root SSH access.
- Configure IPv4 and IPv6 and set both reverse DNS names to the server FQDN.
- Choose firewall rules that let the workstation reach the configured agent
  and SSH ports, and expose the public services the server provides.
- If using an attached Hetzner volume, prepare it at the provider. The optional
  server volume configuration refers to an existing volume identifier.
- Choose Hetzner DNS if it manages your zones. Cloudflare, IONOS, and manual DNS
  are described in [Mail and DNS](16-Mail-and-DNS).

A Hetzner Storage Box can be part of an operator-managed off-host backup plan.
The generated Borg job uses its local backup path by default. Plan the remote
copy or storage separately and verify a recovery from that copy.

For another hosting environment, compare the network, storage, and operating
system prerequisites with [Your First Production Server](02-Your-first-production-server).
Provider API support for DNS does not imply server or storage provisioning.
