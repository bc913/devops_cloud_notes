# Lima templates

## Template based configurations
### **No mounting to host** 

```bash
limactl start --name=dev --mount-none template:ubuntu-26.04
```

```yaml

# Ubuntu 26.04 - Fully isolated development VM

vmType: qemu
arch: host

cpus: 6
memory: 12GiB
disk: 100GiB

images:
  - location: "https://cloud-images.ubuntu.com/releases/26.04/release/"
    arch: "aarch64"
    digest: ""

mounts: []

ssh:
  forwardAgent: false

```
| Pros | Cons |
| --- | --- |
| Strong separation from host files | Projects must be cloned into the VM |
| AI agents cannot directly modify host directories | Host applications cannot directly access guest files |
| Native Linux filesystem performance. | Requires guest-side dependency and credential management |
| Suitable for Claude Code, Codex and Antigravity CLI | |
| Easy to maintain separate Git workspaces. | |


### **Writable mount project directory on host**

```bash
limactl start --name=dev-shared --mount-only ~/projects:w template:ubuntu-26.04
```

```yaml

# Ubuntu 26.04 - Shared project development VM

vmType: qemu
arch: host

cpus: 6
memory: 12GiB
disk: 100GiB

mounts:
  - location: "~/projects"
    mountPoint: "/workspace"
    writable: true

ssh:
  forwardAgent: false

```
| Pros | Cons |
| --- | --- |
| Host and guest share the same source files | AI agents can modify host files directly |
| Convenient for VS Code and other host applications | Filesystem performance may be slower for large projects |
| No synchronization or copying required | Host and guest permission semantics can differ |
| Easy to access project files from both environments | Less suitable for untrusted agent operations |


### **Read-only mount project dir on host**

```bash
limactl start --name=dev-readonly --mount-only ~/projects:ro template:ubuntu-26.04
```

```yaml

# Ubuntu 26.04 - Read-only project VM

vmType: qemu
arch: host

cpus: 4
memory: 8GiB
disk: 80GiB

mounts:
  - location: "~/projects"
    mountPoint: "/workspace"
    writable: false

ssh:
  forwardAgent: false


```

| Pros | Cons |
| --- | --- |
| Agents cannot modify the mounted host project through that mount | Agents cannot edit the source repository |
| Useful for code review and repository analysis | Build tools may need writable temporary directories |
| No synchronization required | Some development workflows require copying files into a writable guest workspace |
| Host source files remain unchanged ||



### **Isolated VM with controlled synchronization**
This combines host-side project ownership with isolated agent execution.

The project remains on the Ubuntu host. Lima creates a temporary working copy inside the VM, and you explicitly accept or reject changes.

Requirement:
```bash
# Install rsync to both host and VM
sudo apt install rsync
limactl shell agent -- sudo apt install -y rsync

limactl start --name=agent \
  --mount-none \
  template:ubuntu-26.04
```

```yaml

# Ubuntu 26.04 - Isolated AI agent VM

vmType: qemu
arch: host

cpus: 6
memory: 12GiB
disk: 100GiB

mounts: []

ssh:
  forwardAgent: false

```


