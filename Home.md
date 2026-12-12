# gd-tools documentation

Use this wiki to install `gdt`, deploy your first server, and operate an existing
organization. The [project README](https://github.com/gd-tools/gd-tools#readme)
introduces the project and its scope.

## Start here

| Page | What you will do |
| --- | --- |
| [01 Installation & Bootstrap](01-Installation-&-Bootstrap) | Choose, verify, and install the workstation client. |
| [02 Your First Production Server](02-Your-first-production-server) | Create a private workspace, prepare access, and deploy the first mail server. |
| [03 Typical Workflow](03-Typical-Workflow) | Update resources, preview deployments, and work with more than one server. |
| [11 Shell Completion](11-Shell-Completion) | Enable interactive completion for your shell. |

## Administration

| Page | What it covers |
| --- | --- |
| [04 Regular Maintenance](04-Regular-Maintenance) | Updates, backups, restore drills, and resource deletion. |
| [10 Organization Configuration](10-Organization-Configuration) | Workspace files, defaults, branding, and language. |
| [12 Server and Domain Commands](12-Server-and-Domain-Commands) | Register, inspect, and change server and mail domain records. |
| [13 Deployment Commands](13-The-deploy-Command) | Target selection, deployment options, and Caddy activation. |
| [15 Certificate Operations](15-Certificate-Operations) | Where to investigate certificate and mail activation issues. |
| [16 Mail and DNS](16-Mail-and-DNS) | Provider setup, mail domains, accounts, and service checks. |
| [17 Application Deployment](17-Application-Deployment) | Nextcloud, ownCloud, Seafile Professional, WordPress, redirects, and acceptance checks. |
| [93 Reference Environment](93-Reference-Hetzner) | Hetzner infrastructure assumptions and operator responsibilities. |
| [94 Best Practices](94-Best-Practices) | Practical habits for protecting and operating an organization. |

## Architecture and design

| Page | What it explains |
| --- | --- |
| [05 Workstation and Production Agent](05-Communication-between-Development-and-Production) | SSH bootstrap, mutual TLS, and the trust boundary. |
| [06 Certificates & ACME](06-Certificates-&-ACME) | Public HTTPS and mail certificates, separate from agent credentials. |
| [07 Software Choices](07-Software-Choices) | Native services and containerized applications. |
| [08 Machines vs Services](08-Machines-vs-Services) | Server identities and public service names. |
| [09 Filesystem Layout](09-Filesystem-Layout) | Configuration, persistent data, runtime files, and logs. |
| [90 Design Goals](90-Design-Goals) | The principles behind the workflow. |
| [91 Non-Goals](91-Non-Goals) | The boundaries of the tool. |
| [92 Core Concepts](92-Core-Concepts) | Organizations, resources, state, and deployment. |

The installation page distinguishes configured release targets from test
coverage. Test-server checklists describe how to verify
your own environment.
