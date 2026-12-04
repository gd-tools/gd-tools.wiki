# Certificate Operations

Use [Certificates & ACME](06-Certificates-&-ACME) for the public certificate
lifecycle and [Workstation and Production Agent](05-Communication-between-Development-and-Production)
for management-channel trust.

When a site or mailbox remains unavailable after deployment, check the
following in order.

1. Confirm that the public name resolves to the intended server and reaches
   Caddy.
2. Check Caddy's service and certificate issuance logs.
3. For mail, inspect the agent's certificate synchronization and activation
   logs, then check Postfix and Dovecot separately.

The CLI leaves public renewal to Caddy and mail certificate synchronization
to the agent. Use the services' native inspection tools to diagnose
certificate expiry, ownership, or trust problems.
