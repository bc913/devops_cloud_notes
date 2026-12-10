# Lima VM File Sync

The four approaches handle host-to-guest file access at different points in the VM lifecycle, with different trade-offs around live visibility, isolation, and incremental efficiency:

- Mounts (mounts / --mount): Expose host directories directly inside the guest filesystem in real time (read-only by default, or writable if configured).   
- Bidirectional directory syncing (limactl shell --sync): Temporarily syncs a host working directory into an unmounted VM for a command or shell session, then prompts you to review, accept, or discard guest changes before merging them back to the host.
- limactl cp: A Lima CLI command that copies files or directories between the host and a guest instance (using default:<path> syntax for the guest), picking rsync when available on both sides or falling back to scp.   
- Direct rsync: A standalone command-line transfer/sync tool (typically run over SSH or inside the guest/host) that performs one-way incremental/delta transfers with fine-grained control over flags, deletes, filters, and resumes.


| Dimension | Mounts | limactl shell --sync | limactl cp | Direct rsync|
| --- | --- | --- | --- | --- |
| When it happens | Continuous while VM is running | Per `limactl shell --sync `session/command | On-demand per invocation | On-demand or scripted per invocation |
| Directionality | Host-to-guest (bidirectional if writable) | Bidirectional with review/accept/discard prompt | Host-to-guest or guest-to-host | Typically one-way per run (source to destination) |
| Isolation / Safety | Lower if writable: guest edits hit host immediately | Higher: guest works on a synced copy until you accept | Isolated copy; requires re-running to update | Isolated copy; requires re-running to update |
Requires `rsync` | No | Yes (on both host and guest) | "Optional (auto uses rsync if available |  else scp)" | Yes (on both ends) |
| Key constraints | Configured in VM template/config | "Requires Lima 2.1+ |  unmounted VM (--mount-none) |  non-WSL2 |  and path depth of at least 4 levels" | Uses instance:path format for guest paths | Manual SSH/flag management; single-run direction per command |

When to Choose Each
- Use Mounts when you edit code on the host and want the guest to see changes immediately without copying files back and forth—for example, local app development where live reload or instant file visibility matters.
- Use `--sync` when running untrusted tools or AI coding agents inside a VM (--mount-none) and you want to inspect or reject changes before they touch your host project. You can also pass --sync-exclude or use a .limasyncignore file to skip directories like node_modules or .git.   
- Use `limactl cp` when you want a simple, Lima-aware one-off copy to or from an instance (such as limactl cp ./artifact.tar.gz default:/tmp/) without setting up mounts or writing raw SSH rsync commands.
- Use direct `rsync` when moving large or frequently updated trees where you want explicit control over delta transfers, --delete, exclusions, dry runs, or custom SSH/rsync options.

**Which of them is more suitable and secure for software development using AI Coding agents?**
Bidirectional directory syncing (limactl shell --sync) on an unmounted VM (--mount-none) is the most suitable and secure option for software development with AI coding agents.   Lima explicitly introduced --sync to sandbox agents like Claude Code, Codex, Gemini CLI, and Aider. It balances strong host isolation with a fast developer workflow.   

Why --sync Wins on Security and Workflow
- Protects your host from destructive or malicious edits: With a writable mount, an agent running in auto-approve mode (e.g., claude --dangerously-skip-permissions or codex --yolo) can immediately corrupt, delete, or overwrite your host files. With --sync, the agent operates on an isolated guest copy. When the session ends, Lima shows a diff and prompts you to accept or discard changes before touching your host directory.
- Prevents secret leakage into the VM: Default Lima templates mount your host home directory, exposing ~/.ssh, ~/.aws, and .env files. Combining --mount-none with --sync limits exposure to your current project directory—and you can exclude sensitive files or heavy folders (like .env, .git, or node_modules) via --sync-exclude or a .limasyncignore file.
- Better ergonomics than limactl cp or manual rsync: Manual copies require tracking changed files yourself, writing custom SSH/rsync flags, and manually diffing results. --sync automates the round-trip, diff review, and guest cleanup in a single command.

- Security & Suitability Ranking

| Rank | Method | Security Profile | Developer Ergonomics | Best Use Case |
| --- | --- | --- | --- | --- |
| 1 | limactl shell --sync (with --mount-none) | **Highest** — No persistent host access; mandatory diff/approval gate before host writes; supports .limasyncignore exclusions. | **High** — Single command syncs in, runs the agent , diffs changes and cleans up. | Day-to-day AI coding agents, especially in autonomous/auto-approve modes.| 
| 2 | limactl cp / Direct rsync (with --mount-none) | **High** — No live host link, but lacks built-in diff review unless you script it yourself. | **Low–Medium** — Repetitive manual push/pull cycles during active iteration. | One-off code drop, large dataset transfers or custom CI/scripted pipelines. | 
| 3| Scoped Mount (--mount-only .) | **Moderate** — Isolates the rest of your host OS, but the agent has live write access to the mounted repo and its `.git` history. | **Highest** — Zero sync latency; host IDE and guest agent see changes instantly. | Trusted workflows where you want instant host IDE feedback and rely on Git for rollback. |
| 4 | Default Lima Mounts| **Lowest** — Exposes your host home directory (SSH keys, cloud credentials, browser profiles) to the guest | **High** — Everything is already mounted | Avoid for AI coding agents |
