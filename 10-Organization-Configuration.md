# Organization Configuration

Run `gdt create organization --name "Example Organization" --origin example.test`
from a dedicated private directory. Use `gdt show organization` to review the
saved model and `gdt update organization --help` for the settings available
after creation.

| Workspace file | Purpose |
| --- | --- |
| `organization.json` | Organization settings, resources, credentials, and deployment trust material. |
| `organization.priv` and `organization.pub` | Deployment key files written when the organization is created. Authorize the public key for root SSH on managed servers. |
| `.current-server` | Local server selection used by server-oriented commands. |

Keep credentials out of the public project repository. A private Git
repository is optional. Back up the entire workspace securely and protect
every copy that contains credentials.

The primary domain and the mail hostname, which defaults to `mail`, identify
the one designated mail server. Choose them when creating the organization.
The mail hostname, primary domain, and deployment keys are part of the trust
and resource model, so do not treat them as ordinary renameable settings.

## Defaults, branding, and language

Use the organization settings for shared defaults such as time zone, language,
region, display name, and default DNS provider. Resources can have their own
settings where their command help exposes them.

Set `--favicon` to a PNG, JPEG, or GIF image. The apps overview uses the
organization icon. Mail Selfcare uses it unless the domain supplies its own
icon. Deployment publishes a PNG of up to 64 pixels on each side. Clear the
setting with `--favicon=` and redeploy the relevant service.

The administrative CLI and diagnostics use English. The apps overview and Mail
Selfcare choose an end-user language using browser preferences, the organization
setting, and a German fallback. Mail Selfcare password reset email uses the request language.
Password letters use the organization language. The supported organization
language choices are `de` and `en`, set with `--language`. Region is a separate
setting.
