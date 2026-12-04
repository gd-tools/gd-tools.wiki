# Application Deployment

Register the hosting server first. Create an application using the host and
domain arguments, and set its hosting server explicitly with `--server` if
the current server is not the intended host. Use the application FQDN when
deploying it. For Nextcloud and ownCloud, create the organization application
user needed for the app administrator and select that account with `--admin`.

| Application | Create | Apply |
| --- | --- | --- |
| Nextcloud | `gdt create nextcloud <host> <domain>` | `gdt deploy nextcloud <fqdn>` |
| ownCloud Infinite Scale | `gdt create owncloud <host> <domain>` | `gdt deploy owncloud <fqdn>` |
| WordPress | `gdt create wordpress <host> <domain>` | `gdt deploy wordpress <fqdn>` |
| Web redirect | `gdt create redirect <host> <domain>` | `gdt deploy redirect <fqdn>` |

Set the destination with `--target` when creating a redirect. Review provider
settings and public DNS before publishing an application or redirect.
Container deployments pull missing images by default. Use `--pull` on a
container application deploy command to refresh its configured images, and
review the app's upgrade procedure first.

## Nextcloud

Deployment starts the Compose stack and reconciles configured Nextcloud
resources before publishing the route. Nextcloud can serve at the root or
under a prefix selected with `--subdir`. Caddy strips that prefix before
proxying to Apache. The internal rewrite base remains `/`, and Nextcloud's
public URL and webroot describe the external prefix.

Organization users and groups can be used through the LDAP integration.
The CLI also models Nextcloud apps, group folders, and grants through
`gdt create nextcloud:app`, `gdt create nextcloud:folder`, and
`gdt create nextcloud:grant`. Review the command help for their arguments
and apply the configuration with `gdt deploy nextcloud <fqdn>`.

## ownCloud Infinite Scale

The default deployment configures DNS and Compose, starts the stack, and
applies the Caddy route. `--1-files` stops after DNS and file generation.
`--2-stack` stops after starting the stack. Run the normal full deployment
to apply the route. The Compose startup path is shared with other apps.
Verify the ownCloud login and file operations separately.

## WordPress

The deployment checks the database and local HTTP response before activating
the Caddy site. For an empty database, finish setup in the browser. For an
existing installation, the local check looks for the native login page.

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
| Nextcloud | Check root and prefix deployments as applicable. Test the landing page, sign-in, assets, and URLs without `index.php`. Under a prefix, check the trailing-slash redirect and CalDAV and CardDAV discovery. Read and write a representative WebDAV file. |
| ownCloud | Sign in, upload and retrieve a file, and verify that the same data remains available after redeployment. |
| WordPress | Check the first-time installer or existing sign-in, dashboard, assets, permalinks, media, and REST API. Verify unchanged redeployment preserves the site and credentials. Check the native database upgrade prompt when changing images with existing data. |
| All container apps | Verify readiness and persistence after reboot. On a test server, repeat a deployment after an interrupted attempt and verify the resulting route and data. |

See [Regular Maintenance](04-Regular-Maintenance) before upgrades or
[removing resources](04-Regular-Maintenance#removing-resources-and-archives).
