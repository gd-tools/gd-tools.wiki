# Application Deployment

Register the hosting server first. Create an application using the host and
domain arguments, and set its hosting server explicitly with `--server` if
the current server is not the intended host. Use the application FQDN when
deploying it. Each application instance stores its own accounts and permissions.

| Application | Create | Apply |
| --- | --- | --- |
| Nextcloud | `gdt create nextcloud <host> <domain>` | `gdt deploy nextcloud <fqdn>` |
| Seafile Professional | `gdt create seafile <host> <domain>` | `gdt deploy seafile <fqdn>` |
| ownCloud Infinite Scale | `gdt create owncloud <host> <domain>` | `gdt deploy owncloud <fqdn>` |
| WordPress | `gdt create wordpress <host> <domain>` | `gdt deploy wordpress <fqdn>` |
| Web redirect | `gdt create redirect <host> <domain>` | `gdt deploy redirect <fqdn>` |

Set the destination with `--target` when creating a redirect. Review provider
settings and public DNS before publishing an application or redirect.
Container deployments pull missing images by default. Use `--pull` on a
container application deploy command to refresh its configured images, and
review the app's upgrade procedure first.

## Initial passwords for Nextcloud and Seafile users

Use `gdt create nextcloud:user <fqdn> <login>` or
`gdt create seafile:user <fqdn> <email>` to configure a user. Omit
`--password` to generate a three-word passphrase, or supply a non-empty
value with `--password` to set the initial password explicitly.

Use `gdt update nextcloud:user <fqdn> <login>` or
`gdt update seafile:user <fqdn> <email>` with `--password` to replace
the stored initial password. Use `--password=` to generate a new three-word
passphrase. Omitting the flag keeps the stored value.

Deployment uses this password only when creating a missing account.
Change the password of an existing account in Nextcloud or Seafile.

## Nextcloud

Deployment starts the Compose stack and reconciles configured Nextcloud
resources before publishing the route. Nextcloud can serve at the root or
under a prefix selected with `--subdir`. Caddy strips that prefix before
proxying to Apache. The internal rewrite base remains `/`, and Nextcloud's
public URL and webroot describe the external prefix.

Use `gdt show nextcloud <fqdn> --visible` in a private terminal to
retrieve the generated initial password. The default initial login is
`admin`. Set `--admin` when creating an instance to choose another login.

### Configure resources in the workspace

**Deployment only adds missing resources. Nextcloud remains responsible for its operational state.**

Use `gdt create`, `gdt show`, `gdt update`, and `gdt delete` with the
resource names below. Each command takes the instance FQDN and works with
the instance's entries in the workspace's `organization.json`. Use the GUI
to inspect and administer the live instance.

| Resource | Arguments after `<fqdn>` | Update |
| --- | --- | --- |
| `nextcloud:user` | `<login>` | `--display-name`, `--email`, or `--password` |
| `nextcloud:group` | `<group>` | `--add-user <login>` or `--remove-user <login>` |
| `nextcloud:app` | `<app-id>` | Append the replacement app ID |
| `nextcloud:folder` | `<folder>` | Append the replacement folder name |
| `nextcloud:grant` | `<folder> <group>` | Set `--write`, `--share`, or `--allow-delete` with a Boolean value |

Use `show` with just the FQDN to list configured entries. For example,
`gdt show nextcloud:user cloud.example.test alice --visible` displays the
configured initial password in a private terminal. Nextcloud uses that
password only when creating the account. Reset the live password in
Nextcloud. Users can request an email reset if their account has an email
address and the instance can send mail.

Configure the `groupfolders` app to provision Team folders. Configure
the folder and group before adding a grant. A new grant starts with
read access. The same permission flags are available on `create`.
Run `gdt deploy nextcloud <fqdn>` to add missing accounts, groups, apps,
folders, memberships, and grants. An app disabled in Nextcloud stays
disabled. When Team folders is disabled, deployment skips folder and grant
additions. Existing profiles, passwords, account status, and grant
permissions are preserved. Replacing an app ID or folder name changes the
entry for future provisioning. Existing apps and folders remain in place.

To permanently remove a resource, delete its entry before removing it
in the GUI. Remove dependent entries first, such as a folder's configured
grants. For example, run
`gdt delete nextcloud:grant cloud.example.test "Project Files" staff`
and then revoke the group's access in the GUI. A grant that remains in
the JSON will be added again when deployment finds it missing. The same
rule applies to a deleted account, folder, or group membership.

## ownCloud Infinite Scale

The default deployment configures DNS and Compose, starts the stack, and
applies the Caddy route after the container health check passes.
`--1-files` stops after DNS and file generation.
`--2-stack` stops after starting the stack. Run the normal full deployment
to apply the route. The Compose startup path is shared with other apps.
Sign in as `admin` with the initial password shown by
`gdt show owncloud <fqdn> --visible` in a private terminal. Manage accounts
and groups in ownCloud Web. For administrative password recovery, run the
following from the instance’s Compose directory on the hosting server.

```sh
docker compose stop ocis
docker compose run --rm --entrypoint ocis ocis idm resetpassword
docker compose up -d ocis
```

## Seafile Professional

Deployment starts the Compose stack and checks that the local login page
and an active administrator are ready. After publishing the Caddy route,
it checks HTTPS and adds missing configured users, groups, memberships,
libraries, and shares.

Use `gdt show seafile <fqdn> --visible` in a private terminal to retrieve the
initial administrator password and the administrator's email address.
Seafile uses the email address to sign in. Deployment with configured
resources requires the administrator's current password. Manage live
accounts and permissions in Seafile.

## WordPress

The deployment checks the database and local HTTP response before activating
the Caddy site. For an empty database, finish setup in the browser. For an
existing installation, the local check looks for the native login page.
Manage users and roles in the dashboard. Email reset requires working mail
delivery. For direct recovery, run the WP-CLI service from the instance’s
Compose directory.

```sh
docker compose run --rm --entrypoint wp cli user update LOGIN --prompt=user_pass
```

The image seeds a persistent web directory on first startup. Pulling an image
can change the container runtime while the stored WordPress core remains at
its prior version. Use WordPress's native core and database upgrade workflow.
A pending or incompatible schema stops deployment before replacing the
WordPress route. Manage themes and plugins through WordPress.

## Acceptance checks

These are test-server procedures. Run the checks that apply to your
deployment and record the results for that environment.

| Application | Checks |
| --- | --- |
| Nextcloud | Check root and prefix deployments as applicable. Test the landing page, sign-in, assets, and URLs without `index.php`. Under a prefix, check the trailing-slash redirect and CalDAV and CardDAV discovery. Read and write a representative WebDAV file. Exercise user and group CRUD and check that native account changes survive deployment. |
| ownCloud | Sign in, upload and retrieve a file, and verify that the same data and the changed administrator password remain available after redeployment. |
| Seafile Professional | Sign in over HTTPS, upload and retrieve a file, and check that configured users and group shares are added. Redeploy and verify that existing files and share permissions are preserved. |
| WordPress | Check the first-time installer or existing sign-in, dashboard, assets, permalinks, media, and REST API. Verify unchanged redeployment preserves the site and credentials. Check the native database upgrade prompt when changing images with existing data. |
| All container apps | Verify readiness and persistence after reboot. On a test server, repeat a deployment after an interrupted attempt and verify the resulting route and data. |

See [Regular Maintenance](04-Regular-Maintenance) before upgrades or
[removing resources](04-Regular-Maintenance#removing-resources-and-archives).
