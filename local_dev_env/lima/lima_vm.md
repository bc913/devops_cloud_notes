# Lima Virtual Machine Setup and Usage


## Check compatibility

```bash
# 1. Check CPU architecture (x86_64 or aarch64)
uname -m

# 2. Check for Intel VT-x (vmx) or AMD-V (svm) CPU flags
lscpu | grep -iE 'virtualization|vmx|svm'

# Should be greater than zero
grep -Eoc '(vmx|svm)' /proc/cpuinfo

# 3. Check if KVM kernel modules are loaded
lsmod | grep -i kvm

# 4. Check that /dev/kvm exists and verify group/permissions
ls -l /dev/kvm

# 5. If available, run kvm-ok (from cpu-checker) for a quick KVM check
command -v kvm-ok && kvm-ok || true
# Ideally you should see
#INFO: /dev/kvm exists
#KVM acceleration can be used


#If lscpu shows no vmx/svm and /dev/kvm is missing: Enable Intel VT-x or AMD-V in your UEFI/BIOS (or nested #virtualization if running inside a hypervisor). Lima can still run in TCG software mode, but performance will #be much slower.

#If /dev/kvm exists but isn't group-owned by kvm or root: Ensure kvm kernel modules are loaded (sudo modprobe #kvm_intel or sudo modprobe kvm_amd).
```


## Install dependencies

- Install dependencies
```bash

sudo apt update
sudo apt install -y \
  qemu-system \
  qemu-system-x86 \
  qemu-system-arm \
  qemu-utils \
  cpu-checker \
  sshfs \
  uidmap \
  openssh-client \
  curl \
  jq
```
> Verification: Log out and back in (or run newgrp kvm), then confirm ls -l /dev/kvm shows group kvm and kvm-ok (from cpu-checker, if installed) reports KVM acceleration is available.

- Verify deps
```bash
qemu-system-x86_64 --version
```
- Add the current user to the `kvm` group
```bash
sudo usermod -aG kvm "$USER"
```
Log-out , log-in or reboot to make sure the user is added. or run `newgrp kvm` to apply the group change

```bash
# List only user names 
getent group kvm | cut -d: -f4

#Confirm the read/write access to `/dev/kvm`:
test -r /dev/kvm -a -w /dev/kvm && echo "KVM ready" || echo "Check permissions"


#Check whether KVM modules are loaded.
lsmod | grep kvm
#possible output
#kvm_intel or kvm_amd
#kvm
```

- Check hardware 
```bash
# RAM
free -h
# Disk space
df -h

# Check the filesystem
findmnt -T "$HOME"

```
- Script for compatibility summary
```bash
echo "==== OPERATING SYSTEM ===="
cat /etc/os-release | grep PRETTY_NAME

echo "==== CPU ARCH ===="
uname -m

echo "===== CPU INFORMATION ====="
lscpu | grep -E 'Architecture|CPU\(s\)|Virtualization'

echo "===== VIRTUALIZATION FLAGS ====="
egrep -c '(vmx|svm)' /proc/cpuinfo

echo "===== VIRTUALIZATION FLAGS ====="
egrep -c '(vmx|svm)' /proc/cpuinfo

echo "===== KVM DEVICE ====="
if [ -e /dev/kvm ]; then
    echo "KVM device exists"
else
    echo "KVM device missing"
fi

echo "===== MEMORY ====="
free -h

echo "===== DISK ====="
df -h "$HOME"

echo "===== NETWORK ====="
curl -Is --max-time 10 https://github.com | head -1

```


- Install Lima
```bash
VERSION=$(curl -fsSL https://api.github.com/repos/lima-vm/lima/releases/latest | jq -r .tag_name)
curl -fsSL "https://github.com/lima-vm/lima/releases/download/${VERSION}/lima-${VERSION:1}-$(uname -s)-$(uname -m).tar.gz" -o /tmp/lima.tar.gz

sudo tar -C /usr/local -xzvmf /tmp/lima.tar.gz
rm -f /tmp/lima.tar.gz
```


## Configure
There are two main ways to create and/or configure VMs
### CLI Args:

```bash
# Create and start
limactl start --name=my-ubuntu --cpus=4 --memory=4 --disk=40 template:ubuntu-26.04

# Create only
limactl create --name=my-ubuntu --cpus=4 --memory=4 --disk=40 template:ubuntu-26.04
# Then, start
limactl start my-ubuntu
```

How to access to VM:
1. Use shell

```bash
limactl shell my-ubuntu
```
2. ssh

- Using direct ssh connection
```bash
ssh -F ~/.lima/my-ubuntu/ssh.config lima-my-ubuntu
```
- Use `~/.ssh/config` file: 

Enable short ssh lima-<INSTANCE> commands. Add Include ~/.lima/*/ssh.config to the top of your host's ~/.ssh/config file. Once added, you can connect anywhere—including VS Code Remote-SSH, scp, or rsync—simply by referencing lima-my-ubuntu.

- Connect manually:

Connect manually without a config file. Retrieve the forwarded local port with limactl list --format '{{.SSHLocalPort}}' <INSTANCE> and connect via localhost:

```bash
ssh -p <PORT> -i ~/.lima/_config/user 127.0.0.1
```

### Template file based: Check the [docs](lima_templates.md)

## Dependency management: Check the [docs](lima_dep_setup.md)


## Usage
```bash
# Create
# Using default templates
limactl create --name=<instance_name> template:ubuntu-26.04
# Using template file
limactl create --name=<instance_name> ./path_to_template.yaml

# Start
limactl start <instance_name>

# Access
limactl shell <instance_name>
# run exit command to exit

# Stop
limactl stop <instance_name> 
```


## Cache

| Data Type | Default Path on Ubuntu | Contents |
| --- | --- | --- |
| Generated VMs | ~/.lima/instance-name | "VM disk (diffdisk), lima.yaml, cidata.iso, sockets, and logs."|
| Extra Data Disks | ~/.lima/_disk/<disk-name> | Standalone qcow2 or raw disks created via limactl disk create. |
| Global Config & Keys | ~/.lima/_config/ | "Shared SSH keys (user, user.pub) and global default.yaml/override.yaml." |
| Image Download Cache | ~/.cache/lima/download/by-url-sha256/ | "Downloaded cloud images (data), source URLs, digests, and converted copies (imgconv/)." |

## Persistence

1. Default Root Virtual Disk(Survives Restarts)
• How it works. Every Lima instance uses a dedicated virtual disk image (disk or diffdisk) stored inside your instance directory (~/.lima/<INSTANCE>/).
• Persistence behavior. Anything written to standard guest directories (like /home/<user>.linux, /var, or /opt) stays intact across VM stops and restarts (limactl stop and limactl start).
• Limitation. If you run limactl delete <INSTANCE>, this root disk is erased along with the instance.

2. Standalone Lima Disks (Survives VM Deletion)
• Create a standalone disk. Run limactl disk create data --size 20GiB to create a persistent raw or qcow2 block device stored independently in ~/.lima/_disk/data.
• Attach it to a VM. Stop your instance and run limactl edit <INSTANCE> --set '.additionalDisks += [{"name":"data"}]', or declare additionalDisks directly in your lima.yaml.
• Automatic formatting and mounting. When the VM boots, Lima automatically formats the virtual block device (if unformatted) and mounts it inside the guest at /mnt/lima-data. Because this is a virtual block device rather than a host folder mount, it avoids sshfs or virtiofs overhead and supports Linux file permissions cleanly.


3. Disabling Host Mounts Entirely

If your goal is to prevent Lima from mounting your host folders at all while still keeping the persistence options above, you can disable mounts:
• Clear mounts in YAML. Set mounts: [] in your lima.yaml configuration file to turn off the default read-only home directory mount.
• Use Plain Mode. Start your VM with limactl start --plain (or set plain: true in YAML). Check the Lima Plain Mode Documentation to see how this disables all host mounts, port forwarding, and guest agents while still letting you transfer files manually via scp or rsync.


## Security recommendations
- Keep --mount-none enabled.
- Do not forward your host SSH agent unless necessary.
- Do not mount host credential directories.
- Use separate Git worktrees for concurrent agents.
- Keep API credentials inside the guest.
- Review agent-generated commands and file changes.
- Avoid granting unrestricted permissions to agents.

## Misc

- Try to match the VM architecture with the host architecture. However, it is not mandatory. Therefore, try to match qemu dependencies:

```text
Architecture specific x86_64 machines. Not the host, it is for the virtual machine
qemu-system-x86_64: Run a 64-bit Linux or Windows virtual machine. Install the one macthes the host machine.
qemu-system-i386: Run a 32-bit x86 operating system.
qemu-system-arm: Run a 32-bit ARM operating system.
qemu-system-aarch64: Run a 64-bit ARM operatin

```

- How to define a user:

```yaml
user:
  name: developer
  comment: "AI Development User"
  home: /home/developer
  shell: /bin/bash
  passwordlessSudo: true

# You can now install AI agents under the custom user's account:
provision:
  - mode: user
    script: |
      #!/bin/bash
      set -euxo pipefail

      mkdir -p "$HOME/projects"

      curl -fsSL https://claude.ai/install.sh | bash
      curl -fsSL https://chatgpt.com/codex/install.sh | sh
      curl -fsSL https://antigravity.google/cli/install.sh | bash

```

- List created VMs and available templates

```bash
limactl list
# Directory of the created vm
limactl list --format '{{.Dir}}' <INSTANCE_NAME>
```

- Delete VMs and all related files

```bash
# Stop the container first
limactl stop <instance_name>
# Delete
limactl delete <instance_name>
# The operations above do NOT delete the related files

# Delete cached images that are no longer used by any remaining VMs
limactl prune --keep-referred
# Clear the entire cache (.cache/lima)
limactl prune

# Delete standalone disks
limactl disk list # List first
limactl disk delete <disk_name>

# Delete other files manually
rm -rf ~/.lima/_config

```

- How to pass username using cli
```bash
limactl create --name=<instance_name> --set='.user.name="myuser"'
```

- Parameters in yaml
```text
{{.Name}} -> instance name
{{.Hostname}} ->

{{.User}} -> username

```

- Copy files from/to host to/from VM
```bash
# One file
limactl cp ./config.yaml <instance_name>:/tmp/
# Several files
limactl cp ./a.txt ./b.txt <instance_name>:/tmp/
# A whole dir
limactl cp -r ./project <instance_name>:/tmp/
# VM to host
limactl cp <instance_name>:/tmp/result.log ./
```