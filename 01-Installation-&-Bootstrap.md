# Installation & Bootstrap

Install `gdt` from the official
[GitHub releases page](https://github.com/gd-tools/gd-tools/releases).
Each workstation archive contains one executable, `gdt`, with the production
`gd-tools` agent embedded. No package manager, separate agent download, or
agent installation is required on the workstation. During deployment, `gdt`
installs or updates the embedded agent on the target server over SSH.

## Install from a GitHub release

### Select the workstation archive

| Administration workstation | Release archive |
| --- | --- |
| Linux amd64 | `gd-tools_<version>_linux_amd64.tar.gz` |
| Linux arm64 | `gd-tools_<version>_linux_arm64.tar.gz` |
| macOS amd64 (Intel) | `gd-tools_<version>_darwin_amd64.tar.gz` |
| macOS arm64 (Apple silicon) | `gd-tools_<version>_darwin_arm64.tar.gz` |

The archive name uses the version without the leading `v` from the release
tag. If unsure, run `uname -m`. The name `x86_64` corresponds to `amd64`, and
`aarch64` or `arm64` corresponds to `arm64`. On Windows with WSL2, follow the
Linux steps inside WSL2 and select the archive for that Linux environment.

The production server baseline is Ubuntu 24.04 LTS on amd64. All four
workstation archives carry the same Linux/amd64 production agent.

### Verify, extract, and install

1. Download the selected archive and `checksums.txt` from the same
   [GitHub release](https://github.com/gd-tools/gd-tools/releases). In the
   download directory, set `archive` to the exact downloaded filename:

   ```sh
   archive='gd-tools_<version>_<os>_<arch>.tar.gz'
   ```

2. Print the published checksum entry and calculate the archive's SHA-256
   digest. Run the checksum command for your workstation:

   ```sh
   grep -F "$archive" checksums.txt
   sha256sum "$archive"       # Linux
   shasum -a 256 "$archive"   # macOS
   ```

   Continue only if the manifest has an entry for the exact filename and the
   two SHA-256 digests match.

3. Extract the archive in the download directory and install the top-level
   `gdt` executable in a directory on your `PATH`. This example uses a
   user-owned directory:

   ```sh
   tar -xzf "$archive"
   mkdir -p "$HOME/.local/bin"
   install -m 755 gdt "$HOME/.local/bin/gdt"
   ```

   If `$HOME/.local/bin` is missing from your `PATH`, add it in your shell's
   startup configuration and open a new terminal. For Bash or Zsh, use
   `export PATH="$HOME/.local/bin:$PATH"`. For Fish, run
   `fish_add_path "$HOME/.local/bin"`.

4. Run `gdt --version` and check that it reports the release you installed.
   See [Shell Completion](11-Shell-Completion) to enable completion for your
   shell.

### Upgrade a manual installation

Download, verify, and extract the archive from a newer release. Replace the
existing `gdt` in the same directory and check `gdt --version` again. Use
`command -v gdt` if you need to locate the executable your shell is using.
The next deployment updates the agent on the target server if needed. See
[Workstation and Production Agent](05-Communication-between-Development-and-Production)
for the connection details.

## Optional Homebrew installation

If you use Homebrew, install `gdt` from the
[gd-tools/gdt tap](https://github.com/gd-tools/homebrew-gdt).
Homebrew checks the release archive's
SHA-256 digest and installs `gdt` with its embedded agent and completions
for Bash, Zsh, and Fish.

```sh
brew install gd-tools/gdt/gdt
```

Verify the installation with `gdt --version`.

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
