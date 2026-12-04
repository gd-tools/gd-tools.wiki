# Mail and DNS

An organization has one designated mail server and can serve several mail
domains. Register the server and primary domain as described in
[Your First Production Server](02-Your-first-production-server), then use
`gdt deploy email` with that server selected to apply the mail stack.

## DNS provider or manual records

gd-tools integrates with Cloudflare, Hetzner, and IONOS. Choose a default
provider for the organization and set its credentials before creating servers,
domains, and applications that should inherit the default. Review the
applicable resource help for provider overrides. Existing resources carry
their own provider settings. Protect the credentials as part of the
organization workspace.

Configure PTR records through the hosting provider for both server addresses.
Deployment verifies them before updating forward DNS. When you manage
forward DNS yourself, publish the expected address and alias records for
the server, the mail domain, and the public mail and webmail names. Configure
the applicable MX, SPF, DKIM, DMARC, CAA, and discovery records for your domain
and mail setup. Derive values from the configured resources and the DNS
reconciliation output. There is no single record set that fits all
organizations. `--skip-dns` skips provider updates but leaves the public
route check in place. If no provider is configured, the DNS reconciliation
path reports the intended records without applying them.

SMTP2GO is optional. Review the organization and domain command help before
enabling it. Outbound relay settings and provider API operations are distinct
from DNS configuration. Use
[Deployment Commands](13-The-deploy-Command) for DNS and SMTP2GO switches.

## Accounts and end-user services

Mail accounts belong to a domain. Use `gdt create account <email>` to add one,
inspect it with `gdt show account <email>`, and apply mail configuration with
`gdt deploy email`. Application users and groups are separate organization
resources.

Roundcube provides browser-based mail. Mail Selfcare provides password change
and recovery, profile settings, forwarding, and allowlists where configured.
The public mail, discovery, and webmail names depend on the domain
configuration.

After deployment, verify HTTPS, authenticate to the mailbox, and test
mail in both directions. Check MX and authentication records as seen by
external resolvers. If service startup is pending, check
[Certificates & ACME](06-Certificates-&-ACME). A successful deployment is
not itself a test of external deliverability.
