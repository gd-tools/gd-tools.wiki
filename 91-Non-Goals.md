# Non-Goals

gd-tools focuses on administering an explicitly configured organization on
servers you control. The following remain outside the scope of its current
workflow.

- Cloud provisioning and general-purpose orchestration.
- Importing arbitrary unmanaged installations as a ready-to-deploy model.
- Broad guarantees about application upgrades, live migration, rollback, or
  whole-system recovery.
- Automatic destruction of deployed application state as a side effect of
  updating the local configuration.
- Replacing the operating system, application, or network provider's native
  diagnostic tools.

The deployment model uses native services and containers where appropriate.
The operator is responsible for trust setup, backups, compatibility decisions,
and verification after a change. See [Regular Maintenance](04-Regular-Maintenance)
for recovery and removal boundaries.
