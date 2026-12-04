# Core Concepts

## Organization and resources

An organization is the unit of configuration. The workspace holds its desired
configuration and credentials. From that directory, administrators manage the
organization's servers, mail domains, mail accounts, application users, groups,
and application instances.

One server is designated for the organization's mail. Mail accounts belong
to domains. Application users and groups belong to the organization. An
application instance stores its own public name and a reference to its
hosting server. See [Machines vs Services](08-Machines-vs-Services).

## Model, deployment, and actual state

Use local resource commands to describe what should exist. Deployment resolves
a target, prepares configuration, and sends requests to the production agent.
The agent reads relevant server state where needed for the operation. For
example, it compares generated Caddy configuration with installed files and
checks the running service before publication or reload.

The workspace is authoritative for desired configuration. Runtime state,
application data, and issued certificates live on production systems and
require their own operational checks. A successful deployment of one component
does not establish the health of the whole system.

The current server selection is a workstation convenience. It provides the
target for server-level operations. App deployments use the instance's
configured hosting server instead.

See [Typical Workflow](03-Typical-Workflow),
[Organization Configuration](10-Organization-Configuration), and
[Filesystem Layout](09-Filesystem-Layout).
