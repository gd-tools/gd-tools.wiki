# Your First Production Server

This walkthrough ends with an operational mail server for one domain. You need
an Ubuntu 24.04 LTS amd64 server you control, an administered domain, and a
workstation with [gdt installed](01-Installation-&-Bootstrap). The server must
already exist. The examples use reserved names and addresses. Substitute your
own domain, hostname, and server addresses throughout.

## Create the organization

Create and enter a dedicated private directory on your workstation. Run:

```sh
gdt create organization --name "Example Organization" --origin example.test
gdt show organization
```

The workspace contains credentials and deployment keys. Protect it and keep a
secure backup. See [Organization Configuration](10-Organization-Configuration).

## Prepare the server and DNS

The first server must use the organization's mail hostname, typically
`mail.example.test`. Arrange working public IPv4 and IPv6 addresses. Set both
PTR records through your hosting provider to the server FQDN. The bootstrap
checks both PTR records, including when DNS updates are skipped.

Authorize the workspace's `organization.pub` key for root SSH access on the
server. Verify the server's SSH host key through a trusted channel, then record
it in your workstation's OpenSSH `known_hosts` for the configured IPv4 address
and SSH port. If you use `gdt login`, record the verified identity for the server
FQDN as well. Keep the configured SSH and mTLS ports reachable from your
workstation. Check upstream firewalls for public HTTP and HTTPS (TCP 80 and
443) and the mail ports used by the baseline (TCP 25, 465, 587, 143, and 993).

Choose how to manage forward DNS before registering the resources. For a managed
provider, set its credentials and your organization's default provider using
`gdt update organization --help` as a reference. For manual DNS, prepare the
records described in [Mail and DNS](16-Mail-and-DNS). Public names must resolve
to the expected destinations before new Caddy routes can be activated.

## Register the server and primary mail domain

```sh
gdt create server mail example.test --ipv4 192.0.2.10 --ipv6 2001:db8::10
gdt create domain example.test
gdt show server mail.example.test
```

If SSH or the agent uses a non-default port, set it at server registration.
See [Server and Domain Commands](12-Server-and-Domain-Commands) for options. These
commands change the local model. They do not provision a VM or apply mail or
DNS settings.

## Deploy and verify

```sh
gdt deploy email --dry
gdt deploy email
```

Use `gdt deploy email --skip-dns` if you manage the DNS records yourself. You
can also preview that invocation by adding `--dry`. The real deployment can
install the agent and system packages, change service configuration, and
publish DNS records when a provider is configured.

Check the final command output. Open the domain's webmail URL over HTTPS
(`https://webmail.example.test` with the default webmail hostname) and verify
that an intended mailbox can authenticate, receive mail, and send mail.
The agent waits for public certificates before activating Postfix and Dovecot,
so successful transfer of configuration can precede working mail. If checks
fail, use [Mail and DNS](16-Mail-and-DNS) and
[Certificate Operations](15-Certificate-Operations) to locate the pending step.

Continue with [Typical Workflow](03-Typical-Workflow) to add resources or
another host.
