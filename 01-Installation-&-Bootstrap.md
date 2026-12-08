# Installation & Bootstrap

Install `gdt` on your administration workstation. It is the only executable
distributed in each platform archive. When a deployment needs an agent,
`gdt` installs or updates its embedded `gd-tools` agent over SSH.

## Platforms and verification

| Component | Configured target |
| --- | --- |
| Workstation client | Linux and macOS, each on amd64 and arm64 |
| Embedded production agent | Linux/amd64, built with CGO disabled |
| Production baseline | Ubuntu 24.04 LTS on amd64 |

The release configuration builds all four client targets. The project has
automated tests for CLI behavior, SSH host verification, mTLS, and selected
deployment paths. The embedded-agent test checks the Linux/amd64 payload and,
on a matching host, runs its version command. That coverage does not establish
end-to-end operation on every workstation, Ubuntu installation, or provider.
Windows workstations are supported through WSL2. Use the Linux archive matching
the architecture of your WSL2 distribution and run `gdt` inside that distribution.
The configured release targets remain Linux and macOS. The production baseline
applies to the server.

## Install or update

### Release archives

1. Download the matching platform archive and `checksums.txt` from the same
   [GitHub release](https://github.com/gd-tools/gd-tools/releases).
2. Compare the archive's SHA-256 digest with its entry in `checksums.txt` before
   extracting it. Use `sha256sum` on Linux or `shasum -a 256` on macOS. If you
   downloaded every listed artifact, you can check the entire manifest with
   `sha256sum -c checksums.txt` on a system with that utility.
3. Put the extracted `gdt` on your `PATH` and run `gdt --version` and `gdt --help`.
   The version output includes the build date.

For an update, replace the workstation binary with the new release. Your next
deployment checks the target agent and bootstraps the matching version if
needed. See [Workstation and Production Agent](05-Communication-between-Development-and-Production)
for the connection details.

### Homebrew

Install `gdt` from the [gd-tools/gdt Homebrew tap](https://github.com/gd-tools/homebrew-gdt)
on macOS or Linux, on amd64 or arm64. Homebrew checks the release archive's
SHA-256 digest and installs `gdt` with its embedded agent and completions
for Bash, Zsh, and Fish.

```sh
brew install gd-tools/gdt/gdt
```

The fully qualified formula name tells Homebrew to add and trust the tap
as part of the installation. Verify the installation with `gdt --version`.

To upgrade later, run:

```sh
brew update
brew upgrade gdt
```

To uninstall, run `brew uninstall gd-tools/gdt/gdt`.

## Corresponding source

The same GitHub release provides the corresponding source archive with the
project sources, vendored Go dependencies, and build scripts. The
[repository build and release guide](https://github.com/gd-tools/gd-tools/blob/main/docs/releases.md)
covers local builds and release materials.

Continue with [Your First Production Server](02-Your-first-production-server).
