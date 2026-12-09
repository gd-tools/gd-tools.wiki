# Regular Maintenance

## Updates and diagnosis

Keep the organization workspace and its backup current. For a gd-tools upgrade,
follow the instructions for your installation method in
[Installation & Bootstrap](01-Installation-&-Bootstrap). For operating system
updates, review the effects of the deployment option `--upgrade`, which
runs an APT upgrade after updating package lists. Plan that separately from a
routine configuration change.

For a Compose application, review release compatibility before changing the
configured app version. Use `--pull` on the app's deploy command to refresh its
configured images. App-specific upgrade and readiness behavior is described in
[Application Deployment](17-Application-Deployment).

When a deployment fails, check the selected host, the failing stage, and the
appropriate service logs. Correct the cause and repeat the deployment. Inspect
service state separately from successful file transfer. Manage changes made
by hand with the same care you give to the desired configuration.

## Backups and recovery

System deployment installs scheduled Borg backups and the `bb.*` helper scripts
on the production host. The generated job backs up `/var/gd-tools/data` to
`/var/gd-tools/backup`, skips configured cache and temporary paths, and prunes
old archives according to server retention settings. It runs executable pre-
and post-backup hooks found under the data tree. Check service-specific
consistency requirements before relying on a filesystem archive for a live
database.

The repository is local by default. If the backup job needs to initialize it,
it uses Borg's `--encryption=none` setting. Arrange off-host copies and any
encryption requirements separately. Keep an independent secure copy of the
workstation workspace and review state outside the data tree. The scheduled job
does not back up the workstation or provide a complete system image.

Use `bb.info`, `bb.list`, and `bb.check` on the host to inspect and verify
the repository. For a restore drill, use Borg to inspect or extract a selected
archive into a separate location, check the recovered files and permissions,
and then follow the application's restore procedure. `bb.mount <archive>`
uses `/mnt/restore` and first attempts to unmount anything already mounted there.
Check that location before using it. gd-tools provides no complete restore
workflow that coordinates data replacement, service recovery, and DNS.

## Removing resources and archives

`gdt delete` operates on the resource model. For deployed applications,
plan the shutdown and removal of containers, files, public routes, and DNS
records separately. Save the data you need before removing it. Server removal
also has dependency checks for hosted resources and the organization's mail
server.

Automatic backup pruning is separate from application removal. Review Borg's
scope before deleting archives. The installed delete helper requires explicit
force, and invoking it without an archive can pass the whole repository to
Borg for deletion. Use inspection commands for routine checks.
