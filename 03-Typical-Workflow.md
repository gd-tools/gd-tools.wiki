# Typical Workflow

Work from the organization's private workspace. Local resource commands describe
the desired configuration. Deployment applies it to a server and may change
DNS. Check the target before applying changes.

| Task | Workflow |
| --- | --- |
| Add a server | Register it with `gdt create server`, select it with `gdt show server <fqdn>`, then deploy the relevant stack. |
| Change common infrastructure | Select the server and use `gdt deploy system`. |
| Change mail configuration | Update the relevant domain or account, select the mail server, and use `gdt deploy email`. |
| Change an application | Update the instance and deploy it using its FQDN. The configured hosting server determines the target. |

## Review, apply, verify

1. Inspect the resource with the corresponding `gdt show` command.
2. Use `gdt create` or `gdt update` with the resource type. Read the
   subcommand's help to see the accepted arguments and flags.
3. Preview the intended deployment with `--dry`. It is available on
   deployment commands and previews actions, rather than proving that remote
   prerequisites will pass.
4. Apply the deployment and verify the resulting service from a client.
   Successful configuration transfer, public DNS, certificate issuance,
   and application readiness are distinct checks.

Deployment commands run their prerequisites. They are designed to be repeated
after you diagnose a failure, subject to the limits of the service involved.
See [Deployment Commands](13-The-deploy-Command) for target selection and
[Regular Maintenance](04-Regular-Maintenance) for updates, recovery, and
deletion.
