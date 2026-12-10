# Agentic coding workflow for Lima VM

1. Create an isolated VM(--mount-none)
```bash
# Start a fresh Ubuntu VM with zero host mounts
limactl start --name=agent-box --mount-none template:ubuntu-24.04

# Install rsync (required for --sync) and your runtime/agent tools
limactl shell agent-box -- sudo apt-get update && sudo apt-get install -y rsync nodejs npm
limactl shell agent-box -- sudo npm install -g @anthropic-ai/claude-code
```

> Verification: Run limactl shell agent-box -- df -h and confirm there are no virtiofs or 9p mounts pointing to your host /Users or /home directory.

2. Add a `.limasyncignore` File to your project

From your host project directory (which must be at least 4 path levels deep, e.g., /Users/alice/projects/myapp), create .limasyncignore to keep secrets, Git credentials, and heavy build artifacts out of the sync:

```bash
# Keep secrets and git config out of the sandbox
.env*
*.pem
*.key
.git/

# Skip heavy folders to keep sync fast
node_modules/
.venv/
dist/
build/

```

3. Run the agent  with `limactl shell --sync`
Navigate into your project directory on the host and launch your agent using --sync. Only forward the specific API key the agent requires.

```bash
cd /Users/alice/projects/myapp

# Option A: Interactive session inside the synced directory
ANTHROPIC_API_KEY="$ANTHROPIC_API_KEY" limactl shell --sync agent-box

# Option B: Single-command autonomous run
ANTHROPIC_API_KEY="$ANTHROPIC_API_KEY" limactl shell --sync agent-box -- \
  claude --dangerously-skip-permissions "Refactor the auth middleware and add unit tests"

```

What happens under the hood:
1. Lima copies your current host directory (respecting .limasyncignore) into an isolated path inside agent-box.
2. Your shell or agent runs inside that guest copy. Any edits, package installs, or destructive commands happen strictly inside the VM.

4. Review and Merge Changes on Exit

When you `exit` the shell (or when the single command finishes), Lima compares the guest directory against your host directory and prompts you before writing anything back:

```text
? Sync changes back to /Users/alice/projects/myapp?
  [a] Accept all changes
  [d] Show diff
  [r] Reject (discard guest changes)

```

- Choose d (Show diff) to inspect every modified, added, or deleted file.
- Choose a (Accept) to apply the changes to your host repo, or r (Reject) if the agent went off the rails—leaving your host directory completely untouched.
- Run git diff and git status on your host to double-check the merged changes before committing.

5. Optional: Shell Function for Daily Use
Add a helper to your `~/.zshrc` or `~/.bashrc` so you can launch a sandboxed agent in any deep project folder with one command:

```bash
agent-sandbox() {
  ANTHROPIC_API_KEY="$ANTHROPIC_API_KEY" limactl shell --sync agent-box -- "$@"
}

# Usage:
# agent-sandbox claude
```
