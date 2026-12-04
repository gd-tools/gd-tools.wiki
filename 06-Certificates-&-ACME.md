# Certificates & ACME

Caddy manages public TLS certificates on the production server. These
certificates are separate from the per-server certificates used for the
[mutual TLS management channel](05-Communication-between-Development-and-Production).

## Public routes and HTTPS

The deployment prepares Caddy sites. For new public names carrying DNS
expectations, the agent checks public DNS before publishing the proposed
routes. Caddy handles public certificate issuance and renewal using its own
storage on the server. DNS and network reachability must let the selected
challenge succeed. Local Caddy activation does not establish that a public
certificate has already been issued.

## Mail certificates

The agent periodically locates valid certificate and key pairs in the Caddy
storage and copies the applicable material for Postfix and Dovecot. Mail
activation can remain pending while Caddy obtains the required certificates.
The agent retries pending work and requests service restarts as needed.

Investigate the expected public name, the server's IPv4 and IPv6 routing,
Caddy's logs, and the agent's mail activation status in that order. See
[Certificate Operations](15-Certificate-Operations) and
[Deployment Commands](13-The-deploy-Command).
