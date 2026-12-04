# Software Choices and Rationale

gd-tools uses a focused stack for self-hosted infrastructure. System services
use the host's package and service managers. Containerized applications use
Docker Compose.

| Area | Components and responsibilities |
| --- | --- |
| Base system | Ubuntu 24.04 LTS, APT, systemd, OpenSSH, and firewall configuration. |
| Public web traffic | Caddy for reverse proxying, routes, and public TLS. Some application images run Apache internally. |
| Identity and mail | OpenLDAP for application identity where integrated, Postfix and Dovecot for mail, Rspamd for filtering, OpenDKIM and PostSRSd for mail processing, and Roundcube for webmail. |
| Applications | Nextcloud, ownCloud Infinite Scale, and WordPress. The chosen stack determines its own database and runtime. |
| Backups | Borg with an explicit repository, scheduled archives, and retention. See [Regular Maintenance](04-Regular-Maintenance) for its limits. |

Components in the [deployment reference](13-The-deploy-Command) are wired
into the CLI. A package, product catalog entry, or image name alone does not
establish an application integration. See
[Application Deployment](17-Application-Deployment) for the application-specific
workflow.
