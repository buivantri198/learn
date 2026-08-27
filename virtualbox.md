# VirtualBox

Oracle VirtualBox is a free, cross-platform type-2 hypervisor for running virtual
machines on Windows, macOS, and Linux. Good for local labs, testing OSes, and
disposable environments.

## Install

- **Windows / macOS**: download from virtualbox.org, run the installer.
- **Debian / Ubuntu**: `sudo apt install virtualbox` (or use Oracle's repo for the
  latest version).
- **Fedora**: `sudo dnf install VirtualBox`.
- **Extension Pack** (USB 2.0/3.0, disk encryption, PXE boot): download separately
  and install with
  `VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-*.vbox-extpack`.
  Same license note: free for personal/educational/evaluation use only.

## Core concepts

| Term | Meaning |
|------|---------|
| VM | A guest machine with its own CPU/RAM/disk config |
| VDI | VirtualBox's native virtual disk format (also supports VMDK, VHD) |
| Snapshot | Saved point-in-time state you can roll back to |
| Guest Additions | Drivers installed in the guest for clipboard sharing, shared folders, better video, auto-resize |
| Host | The physical machine running VirtualBox |

## GUI workflow

1. **New** → name, OS type, RAM, create a dynamically allocated VDI.
2. **Settings** → mount an ISO under Storage → optical drive.
3. **Start** → install the OS.
4. **Devices → Insert Guest Additions CD** → run the installer in the guest.
5. Take a **snapshot** once it is set up clean.

## VBoxManage (CLI)

`VBoxManage` ships with VirtualBox and exposes everything the GUI does.

```sh
# list VMs / running VMs
VBoxManage list vms
VBoxManage list runningvms

# create and register a VM
VBoxManage createvm --name lab01 --ostype Ubuntu_64 --register

# memory, CPUs, boot order
VBoxManage modifyvm lab01 --memory 4096 --cpus 2 --boot1 disk --boot2 dvd

# create a 20 GB disk and attach it via a SATA controller
VBoxManage createhd --filename lab01.vdi --size 20480
VBoxManage storagectl lab01 --name SATA --add sata --controller IntelAhci
VBoxManage storageattach lab01 --storagectl SATA --port 0 --device 0 \
  --type hdd --medium lab01.vdi

# attach an install ISO
VBoxManage storageattach lab01 --storagectl SATA --port 1 --device 0 \
  --type dvddrive --medium ubuntu.iso

# start headless / with a window
VBoxManage startvm lab01 --type headless
VBoxManage startvm lab01 --type gui

# graceful shutdown / hard power off / save state
VBoxManage controlvm lab01 acpipowerbutton
VBoxManage controlvm lab01 poweroff
VBoxManage controlvm lab01 savestate

# snapshots
VBoxManage snapshot lab01 take clean-install --description "fresh OS"
VBoxManage snapshot lab01 list
VBoxManage snapshot lab01 restore clean-install

# clone
VBoxManage clonevm lab01 --name lab01-copy --register
```

## Networking modes

| Mode | Guest can reach host | Guest can reach LAN/internet | Reachable from host | Use for |
|------|:--:|:--:|:--:|------|
| NAT (default) | via forwarding | yes | only via port-forward | simple outbound internet |
| NAT Network | via forwarding | yes | only via port-forward | multiple VMs sharing a NAT, talking to each other |
| Bridged | yes | yes (own IP on LAN) | yes | VM acts like a real host on the network |
| Host-only | yes | no | yes | isolated host↔VM network |
| Internal | no | no | no | VM↔VM only, fully isolated |

NAT port forward example (host 2222 → guest 22):

```sh
VBoxManage modifyvm lab01 --natpf1 "ssh,tcp,,2222,,22"
ssh -p 2222 user@127.0.0.1
```

## Guest Additions extras

```sh
# shared folder mounted at /mnt/share in the guest, auto-mounted
VBoxManage sharedfolder add lab01 --name share \
  --hostpath /home/me/share --automount

# clipboard + drag-and-drop both directions
VBoxManage modifyvm lab01 --clipboard-mode bidirectional --draganddrop bidirectional
```

## Tips

- Enable **VT-x/AMD-V** in the host BIOS; without it 64-bit guests and multi-core
  won't work.
- On Windows, VirtualBox and Hyper-V/WSL2 conflict for the hypervisor. Recent
  versions can run on top of Hyper-V but slower; disabling Hyper-V is faster.
- Prefer **dynamically allocated** disks so the VDI only grows as used.
- Snapshot before risky changes; delete old snapshots you don't need (they cost
  disk and slow disk I/O).
- `VBoxManage list ostypes` shows valid `--ostype` values.
- Headless + `VBoxManage` is enough to script a whole lab without the GUI.

## Note

- Create new vm 
- Stop vm > Edit storage > Control IDE choose iso file
- Edit Port forwarding > Add new rule > Guest port 22 > Host port 2222