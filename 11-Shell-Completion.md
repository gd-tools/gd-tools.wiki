# Shell Completion

From the workstation, run `gdt completion --help` to see the shell generators
provided by Cobra. After installing from a release archive, run
`gdt completion bash --help`, `gdt completion zsh --help`, or
`gdt completion fish --help` for the setup steps for your shell. For example,
load completion in your current Bash session with:

```bash
source <(gdt completion bash)
```

Homebrew installs completions for Bash, Zsh, and Fish automatically.

Completion can suggest resource names from the current organization when the
command supports it. For example, from a workspace with servers, type
`gdt show server ` and press Tab. Completion does not deploy anything.

Return to [Typical Workflow](03-Typical-Workflow).
