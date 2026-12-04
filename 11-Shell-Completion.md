# Shell Completion

Homebrew installs the Bash, Zsh, and Fish completions automatically.

From the workstation, run `gdt completion --help` to see the shell generators
provided by Cobra. For Bash, `gdt completion bash` writes the script to standard
output. Load it in the current shell or save it and configure Bash to load it.

```bash
source <(gdt completion bash)
```

Completion can suggest resource names from the current organization when the
command supports it. For example, from a workspace with servers, type
`gdt show server ` and press Tab. Completion does not deploy anything.

Return to [Typical Workflow](03-Typical-Workflow).
