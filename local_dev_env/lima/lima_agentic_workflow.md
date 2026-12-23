# Agentic coding workflow for Lima VM


## 1. Full sandbox using git and no-mount
```bash
# Create
limactl create --name=dev --mount-none template:ubuntu-26.04
# Start
limactl start dev
# Install git
```

## 2. Sandbox using vm sync with no git
```bash
# rsync must be installed to both host and vm

# Create
limactl create --name=dev --mount-none template:ubuntu-26.04
# Start
limactl start dev
# No need to install git at this point

# Sync
# Sync the current directory
limactl shell --sync . <instance_name>

```

### 2.1 Add a `.limasyncignore` File to your project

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


#### What happens under the hood:
1. Lima copies your current host directory (respecting .limasyncignore) into an isolated path inside agent-box.
2. Your shell or agent runs inside that guest copy. Any edits, package installs, or destructive commands happen strictly inside the VM.

3. Review and Merge Changes on Exit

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


## 3. Host mounting

```
