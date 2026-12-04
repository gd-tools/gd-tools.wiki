# Design Goals

gd-tools follows KISS. It uses a small set of explicit resource models and
deployment workflows for infrastructure the administrator owns and operates.

- **Make intent visible.** Define the organization, server, domain, and
  application before applying a change.
- **Generate the configuration.** Keep changes in the model where possible so
  they can be reviewed and applied again.
- **Keep execution close to the service.** The workstation prepares the change.
  The agent runs the operations that need access to the target server.
- **Prefer repeatable operations.** Check actual state where needed and apply
  the required changes. Verify the service afterward.
- **Keep recovery practical.** Preserve data and identity across redeployment,
  and document the parts of recovery that still require an operator.

See [Core Concepts](92-Core-Concepts) for how these principles appear in the
current model.
