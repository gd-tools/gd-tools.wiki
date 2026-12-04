# Machines vs Services

A server name identifies a machine that gd-tools manages. A service name
identifies something users reach. For example, `apps.example.test` can host
`cloud.example.test` and `blog.example.test` without receiving a separate
machine for each site.

The organization records the hosting server for each application. Application
deployment selects that server from the application's fully qualified name.
DNS and Caddy connect the public name to the application. The designated
mail server also has a specific relationship to the organization's primary
domain.

Stable service names help when infrastructure changes. Moving a service still
requires a plan for data, credentials, DNS, certificates, and old routes.
Changing the model is only one part of that work.

See [Core Concepts](92-Core-Concepts) for the resource model and
[Application Deployment](17-Application-Deployment) for app-specific behavior.
