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
- CLI Args:

- Templaate file:

## Cache

| Data Type | Default Path on Ubuntu | Contents |
| --- | --- | --- |
| Generated VMs | ~/.lima/<instance-name>/ | "VM disk (diffdisk), lima.yaml, cidata.iso, sockets, and logs."|
| Extra Data Disks | ~/.lima/_disk/<disk-name>/ | Standalone qcow2 or raw disks created via limactl disk create. |
| Global Config & Keys | ~/.lima/_config/ | "Shared SSH keys (user, user.pub) and global default.yaml/override.yaml." |
| Image Download Cache | ~/.cache/lima/download/by-url-sha256/ | "Downloaded cloud images (data), source URLs, digests, and converted copies (imgconv/)." |

### Maintenance
```bash
limactl list                  # see VMs and their disk sizes
limactl delete <name>         # removes ~/.lima/<name> (the VM's disk)
limactl prune                 # clears the download cache
du -sh ~/.lima ~/Library/Caches/lima   # macOS; use ~/.cache/lima on Linux
```


## Misc
- Try to match the VM architecture with the host architecture. However, it is not mandatory. Therefore, the corresponding qemu packages can be classified as follows:

```text
Architecture specific x86_64 machines. Not the host, it is for the virtual machine
qemu-system-x86_64: Run a 64-bit Linux or Windows virtual machine. Install the one macthes the host machine.
qemu-system-i386: Run a 32-bit x86 operating system.
qemu-system-arm: Run a 32-bit ARM operating system.
qemu-system-aarch64: Run a 64-bit ARM operatin

```



## AI Prompts
> You are Ubuntu and virtual machine expert. How can I install and setup Lima VM? Do not skip installing and setting up the dependencies. Provide commands to check if the machine compatible. Explain step by step