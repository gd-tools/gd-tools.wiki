# Best Practices

- Use a separate private workspace for each organization. Restrict access to
  it and protect its backups. Private version control is optional.
- Verify host keys through a trusted channel. Use the organization deployment
  key on the server and review the expected connection address before
  diagnosing a new SSH failure.
- Select the target explicitly. For a server operation, inspect the current
  selection. For an application operation, verify the instance's hosting server.
- Make small changes and read the output. Use deployment dry runs to preview
  intent and check real service behavior after applying changes.
- Keep an off-host backup and rehearse a restore. Include the workstation
  workspace in the recovery plan.
- Document external DNS, storage, and service responsibilities alongside the
  organization. Record the platform and versions used in test-server checks.

See [Typical Workflow](03-Typical-Workflow) for a normal change and
[Regular Maintenance](04-Regular-Maintenance) for recovery or removal.
