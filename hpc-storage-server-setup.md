# HPC storage server setup on Ubuntu

This guide configures an Ubuntu VM as the storage server for a small HPC lab. The server uses LVM for local storage management and NFSv4 to share directories with login and compute nodes.

The completed design is:

```text
Physical disks / partitions
          │
          ▼
LVM physical volumes (PV)
          │
          ▼
Volume group: nfs-vg
          │
          ├── home-nfs      → /exports/home
          ├── project-data  → /exports/project
          └── opt-nfs       → /exports/opt
                                      │
                                      ▼
                                  NFSv4
                                      │
             ┌────────────────────────┼───────────────────────┐
             │                        │                       │
          head                  compute01                 compute02
       /hpc/home                /home                     /home
       /hpc/projects             /projects                 /projects
       /hpc/software             /software                 /software
```

## Lab values

| Item | Value |
|---|---|
| Storage hostname | `storage.param.com` |
| Storage IP address | `192.168.100.20` |
| Internal network | `192.168.100.0/24` |
| DNS server | `192.168.100.128` |
| Gateway | `192.168.100.128` |
| LVM volume group | `nfs-vg` |
| File-system type | `ext4` |
| NFS version | NFSv4 |

The storage server is connected only to the internal host-only network in this lab. Internet access, if needed for package installation, is routed through the `head` VM.

## Storage roles

The server provides three storage areas:

| Server directory | Purpose | Client access |
|---|---|---|
| `/exports/home` | User home directories | Read/write |
| `/exports/project` | Shared project data | Read/write |
| `/exports/opt` | Shared software stack | Read-only |

The NFS server does not need to be mounted on itself. The directories above are local mount points on the storage server and are exported to other machines.

## Concepts used in this setup

### Physical volume

An LVM physical volume is a disk or partition prepared for LVM. This lab uses three partitions:

```text
/dev/sdb1
/dev/sdb5
/dev/sdb6
```

They are combined into one LVM storage pool.

### Volume group

A volume group combines physical volumes. The volume group in this lab is `nfs-vg`:

```text
/dev/sdb1 ─┐
/dev/sdb5 ─┼──► nfs-vg
/dev/sdb6 ─┘
```

Free space in the volume group can be used later to extend an existing logical volume or create another one.

### Logical volume

A logical volume is a virtual block device created inside the volume group:

```text
/dev/nfs-vg/home-nfs
/dev/nfs-vg/project-data
/dev/nfs-vg/opt-nfs
```

Logical volumes can be resized more easily than fixed disk partitions. They do not contain files until a file system is created on them.

### File system

A file system organizes data inside a logical volume. This lab uses `ext4`:

```text
/dev/nfs-vg/home-nfs
          │
          ▼
       ext4
          │
          ▼
   /exports/home
```

### Mount point

A mount point is a directory where a file system becomes available. After mounting, files written to `/exports/home` are stored in the `home-nfs` logical volume rather than on the root file system.

### NFS

NFS, or Network File System, allows a client to use a directory located on another server. The storage server exports directories, and clients mount them locally:

```text
storage:/home       → /home on a compute node
storage:/project    → /projects on a compute node
storage:/opt        → /software on a compute node
```

### NFSv4 pseudo-root and `fsid=0`

NFSv4 uses one export as its virtual root. This export is configured with `fsid=0`:

```text
/exports  192.168.100.0/24(ro,fsid=0,no_subtree_check)
```

The server's real path is `/exports/home`, but the client mounts it as:

```bash
storage.param.com:/home
```

The mapping is:

```text
Server path                 NFSv4 client path
/exports                    /
/exports/home               /home
/exports/project            /project
/exports/opt                /opt
```

## Prerequisites

The storage VM should have:

- Ubuntu 24.04 or a compatible Ubuntu release
- A static internal IP address
- Working forward and reverse DNS
- Network access to the internal cluster network
- Dedicated disks or partitions for LVM
- `sudo` access

Verify the host before changing storage:

```bash
hostname
hostname -f
ip -br addr
ip route
getent hosts head.param.com
getent hosts storage.param.com
```

Expected storage identity:

```text
Hostname: storage.param.com
Address:  192.168.100.20
```

## Configure the storage network

Use NetworkManager to set the static address. The connection name may differ on another VM.

```bash
nmcli connection show
```

Example configuration:

```bash
sudo nmcli con mod "Ethernet connection 1" \
  ipv4.method manual \
  ipv4.addresses 192.168.100.20/24 \
  ipv4.gateway 192.168.100.128 \
  ipv4.dns 192.168.100.128 \
  ipv4.dns-search param.com

sudo nmcli con up "Ethernet connection 1"
```

Verify the saved configuration:

```bash
ip -br addr
ip route
resolvectl status
ping -c 3 192.168.100.128
ping -c 3 head.param.com
```

The default route should point to `192.168.100.128` through the internal interface.

## Inspect the LVM layout

Use read-only inspection commands before formatting or mounting anything:

```bash
lsblk -f
sudo pvs
sudo vgs
sudo lvs
```

The completed LVM layout is:

```text
Physical volumes:
  /dev/sdb1   approximately 10 GiB
  /dev/sdb5   approximately 10 GiB
  /dev/sdb6   approximately 5 GiB

Volume group:
  nfs-vg      approximately 25 GiB

Logical volumes:
  home-nfs       10 GiB
  project-data   10 GiB
  opt-nfs         4 GiB
```

Expected commands:

```bash
sudo pvs
sudo vgs
sudo lvs
```

Never run `lvremove` or `mkfs` on a volume containing data.

## Create the LVM storage from blank partitions

This section is for a new storage disk or new empty partitions. The commands are included so that the complete storage build can be reproduced from the beginning.

The example uses these existing empty partitions:

```text
/dev/sdb1   approximately 10 GiB
/dev/sdb5   approximately 10 GiB
/dev/sdb6   approximately 5 GiB
```

First inspect the disk and confirm that the partitions do not contain data:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
sudo fdisk -l /dev/sdb
sudo blkid /dev/sdb1 /dev/sdb5 /dev/sdb6
```

Do not continue if the partitions contain a file system or data that must be preserved. `pvcreate` writes LVM metadata, and later `mkfs` commands erase file-system contents.

### Create physical volumes

`pvcreate` initializes partitions for use by LVM:

```bash
sudo pvcreate /dev/sdb1 /dev/sdb5 /dev/sdb6
```

Verify the physical volumes:

```bash
sudo pvs
sudo pvdisplay
```

Expected result:

```text
PV         VG     PSize
/dev/sdb1         about 10 GiB
/dev/sdb5         about 10 GiB
/dev/sdb6         about  5 GiB
```

### Create the volume group

`vgcreate` combines the physical volumes into a storage pool:

```bash
sudo vgcreate nfs-vg /dev/sdb1 /dev/sdb5 /dev/sdb6
```

Verify the volume group:

```bash
sudo vgs
sudo vgdisplay nfs-vg
```

At this point, the structure is:

```text
/dev/sdb1 ─┐
/dev/sdb5 ─┼──► nfs-vg
/dev/sdb6 ─┘
```

### Create logical volumes

`lvcreate` divides the volume group into named logical volumes:

```bash
sudo lvcreate -L 10G -n home-nfs nfs-vg
sudo lvcreate -L 10G -n project-data nfs-vg
sudo lvcreate -L 4G  -n opt-nfs nfs-vg
```

Verify the logical volumes:

```bash
sudo lvs
sudo lvdisplay
```

The resulting device paths are:

```text
/dev/nfs-vg/home-nfs
/dev/nfs-vg/project-data
/dev/nfs-vg/opt-nfs
```

The same devices may also appear under `/dev/mapper`:

```text
/dev/mapper/nfs--vg-home--nfs
/dev/mapper/nfs--vg-project--data
/dev/mapper/nfs--vg-opt--nfs
```

The `-L` option specifies a size. The `-l` option can specify a number of LVM extents instead. For example, if the extent size is 8 MiB:

```bash
sudo lvcreate -l 1280 -n project-data nfs-vg
```

Use either `-L` or `-l`, not both. Leave some free space in the volume group when possible so a volume can be extended later.

### Format the logical volumes

Create an `ext4` file system on each new logical volume:

```bash
sudo mkfs.ext4 /dev/nfs-vg/home-nfs
sudo mkfs.ext4 /dev/nfs-vg/project-data
sudo mkfs.ext4 /dev/nfs-vg/opt-nfs
```

Verify the file systems:

```bash
sudo blkid /dev/nfs-vg/home-nfs
sudo blkid /dev/nfs-vg/project-data
sudo blkid /dev/nfs-vg/opt-nfs
sudo lsblk -f
```

The output should show `TYPE="ext4"` and a UUID for each logical volume.

### Create mount points and mount the new volumes

```bash
sudo mkdir -p /exports/home
sudo mkdir -p /exports/project
sudo mkdir -p /exports/opt
```

Add the volumes to `/etc/fstab`:

```bash
sudo nano /etc/fstab
```

The device-path form is simple and works for this lab:

```text
/dev/nfs-vg/home-nfs      /exports/home     ext4  defaults  0  2
/dev/nfs-vg/project-data  /exports/project  ext4  defaults  0  2
/dev/nfs-vg/opt-nfs       /exports/opt      ext4  defaults  0  2
```

UUID-based entries are preferable when the storage may be reorganized. Get the UUIDs with `blkid`, then use this form:

```text
UUID=<home-nfs-uuid>      /exports/home     ext4  defaults  0  2
UUID=<project-data-uuid>  /exports/project  ext4  defaults  0  2
UUID=<opt-nfs-uuid>      /exports/opt      ext4  defaults  0  2
```

Replace each placeholder with the actual UUID. Reload systemd and mount:

```bash
sudo systemctl daemon-reload
sudo mount -a
```

Verify that the LVM volumes are mounted:

```bash
findmnt /exports/home
findmnt /exports/project
findmnt /exports/opt
df -hT /exports/home /exports/project /exports/opt
```

Only after this verification should the directories be exported through NFS.

### Extending a logical volume later

If the volume group has free space, extend a logical volume and then grow its file system. For example:

```bash
sudo lvextend -L +2G /dev/nfs-vg/project-data
sudo resize2fs /dev/nfs-vg/project-data
```

For `ext4`, `resize2fs` grows the file system after the logical volume grows. Verify the result:

```bash
sudo lvs
df -hT /exports/project
```

Do not reduce a mounted file system with these commands. Reducing a file system requires a separate, carefully ordered procedure and can cause data loss.

## Verify or recover an existing LVM setup

If the physical volumes, volume group, and logical volumes already exist, use these checks before mounting them. This path is useful when continuing an existing installation instead of creating the LVM layout from scratch:

```bash
sudo blkid /dev/nfs-vg/home-nfs
sudo blkid /dev/nfs-vg/project-data
sudo blkid /dev/nfs-vg/opt-nfs

sudo lsblk -f
sudo file -s /dev/nfs-vg/home-nfs
sudo file -s /dev/nfs-vg/project-data
sudo file -s /dev/nfs-vg/opt-nfs
```

If the logical volumes are confirmed new and empty, create `ext4` file systems:

```bash
sudo mkfs.ext4 /dev/nfs-vg/home-nfs
sudo mkfs.ext4 /dev/nfs-vg/project-data
sudo mkfs.ext4 /dev/nfs-vg/opt-nfs
```

`mkfs.ext4` erases the selected volume. Run it only for confirmed empty volumes.

## Create and mount the local storage directories

Create the mount points:

```bash
sudo mkdir -p /exports/home
sudo mkdir -p /exports/project
sudo mkdir -p /exports/opt
```

Add the file systems to `/etc/fstab`:

```bash
sudo nano /etc/fstab
```

Use:

```text
/dev/nfs-vg/home-nfs      /exports/home     ext4  defaults  0  2
/dev/nfs-vg/project-data  /exports/project  ext4  defaults  0  2
/dev/nfs-vg/opt-nfs       /exports/opt      ext4  defaults  0  2
```

Reload systemd and mount the entries:

```bash
sudo systemctl daemon-reload
sudo mount -a
```

Verify that the logical volumes, not the root disk, are mounted:

```bash
findmnt /exports/home
findmnt /exports/project
findmnt /exports/opt

df -hT /exports/home /exports/project /exports/opt
```

The output should identify three `ext4` file systems backed by the LVM logical volumes.

## Test local storage

Create temporary files:

```bash
sudo touch /exports/home/storage-test
sudo touch /exports/project/project-test
sudo touch /exports/opt/software-test
```

Check them:

```bash
ls -l /exports/home
ls -l /exports/project
ls -l /exports/opt
```

At this point the local storage server is ready. NFS should be configured only after these mount checks succeed.

## Install the NFS server

Install the NFS server package:

```bash
sudo apt update
sudo apt install -y nfs-kernel-server
```

Enable the service:

```bash
sudo systemctl enable --now nfs-server
systemctl status nfs-server --no-pager
```

## Configure NFS exports

Edit `/etc/exports`:

```bash
sudo nano /etc/exports
```

Recommended lab configuration:

```text
/exports         192.168.100.0/24(ro,fsid=0,no_subtree_check)
/exports/home    192.168.100.0/24(rw,sync,no_subtree_check,root_squash,fsid=1)
/exports/project 192.168.100.0/24(rw,sync,no_subtree_check,root_squash,fsid=2)
/exports/opt     192.168.100.0/24(ro,sync,no_subtree_check,root_squash,fsid=3)
```

The options mean:

| Option | Meaning |
|---|---|
| `rw` | Clients may read and write |
| `ro` | Clients may read only |
| `sync` | Confirm writes after committing them |
| `async` | Acknowledge writes earlier; faster but less safe during a crash |
| `root_squash` | Map client root to an unprivileged identity |
| `no_root_squash` | Preserve root privileges from clients; avoid unless required |
| `no_subtree_check` | Avoid subtree verification overhead |
| `fsid=0` | NFSv4 pseudo-root |
| `fsid=1`, `2`, `3` | Stable identifiers for child exports |

The project export can use `async` for disposable scratch data, but `sync` is the safer default for project files.

### Why `root_squash` is recommended

With `root_squash`, root on a compute node does not automatically become root inside the storage server's exported directories. This reduces the effect of mistakes or compromised compute nodes.

The original classroom configuration may use `no_root_squash` for convenience. That allows client root to modify exported data as root and should be reserved for controlled lab experiments.

## Apply and verify NFS exports

Reload the exports:

```bash
sudo exportfs -rav
```

Display the active exports:

```bash
sudo exportfs -v
```

Check the NFS service and port:

```bash
systemctl status nfs-server --no-pager
sudo ss -lntp | grep 2049
```

NFSv4 normally uses TCP port `2049`.

If UFW is enabled, allow only the internal cluster network:

```bash
sudo ufw allow from 192.168.100.0/24 to any port 2049 proto tcp
sudo ufw status verbose
```

Do not expose NFS on the Internet-facing interface.

## Test from the `head` server

The `head` server is the DNS and gateway server in this lab. It does not require permanent NFS mounts for its DNS role. It can act as a temporary NFS client for testing.

Install the client package on `head`:

```bash
sudo apt update
sudo apt install -y nfs-common
```

List the server exports:

```bash
showmount -e storage.param.com
```

Create temporary mount points:

```bash
sudo mkdir -p /mnt/nfs-home-test
sudo mkdir -p /mnt/nfs-project-test
sudo mkdir -p /mnt/nfs-opt-test
```

Mount the NFSv4 paths:

```bash
sudo mount -t nfs4 storage.param.com:/home /mnt/nfs-home-test
sudo mount -t nfs4 storage.param.com:/project /mnt/nfs-project-test
sudo mount -t nfs4 storage.param.com:/opt /mnt/nfs-opt-test
```

Verify the mounts:

```bash
findmnt /mnt/nfs-home-test
findmnt /mnt/nfs-project-test
findmnt /mnt/nfs-opt-test
```

Expected mappings:

```text
storage.param.com:/home     → /mnt/nfs-home-test
storage.param.com:/project  → /mnt/nfs-project-test
storage.param.com:/opt      → /mnt/nfs-opt-test
```

### Test write access

Create test directories on the storage server and assign them to the lab user:

```bash
sudo mkdir -p /exports/home/nfs-test
sudo mkdir -p /exports/project/nfs-test
sudo chown satej:satej /exports/home/nfs-test
sudo chown satej:satej /exports/project/nfs-test
```

From `head`, as the normal user:

```bash
touch /mnt/nfs-home-test/nfs-test/home-file-from-head
touch /mnt/nfs-project-test/nfs-test/project-file-from-head
```

Verify on `storage`:

```bash
ls -l /exports/home/nfs-test
ls -l /exports/project/nfs-test
```

### Test the read-only export

From `head`:

```bash
touch /mnt/nfs-opt-test/should-fail
```

This should fail with a read-only file-system error. The client may display `rw` in some mount options, but the server-side export policy determines whether a write is accepted.

### Unmount temporary tests

After testing:

```bash
sudo umount /mnt/nfs-home-test
sudo umount /mnt/nfs-project-test
sudo umount /mnt/nfs-opt-test
```

The `head` server does not need permanent NFS entries in `/etc/fstab` while it is used only for DNS and routing. A future login-node role may require permanent mounts for project data and software.

## Compute-node mount plan

When `compute01` is created, install the NFS client:

```bash
sudo apt install -y nfs-common
```

Create standard HPC mount points:

```bash
sudo mkdir -p /home
sudo mkdir -p /projects
sudo mkdir -p /software
```

Add to `/etc/fstab` on the compute node:

```text
storage.param.com:/home     /home      nfs4  rw,_netdev,hard,timeo=600,retrans=2  0  0
storage.param.com:/project  /projects  nfs4  rw,_netdev,hard,timeo=600,retrans=2  0  0
storage.param.com:/opt      /software  nfs4  ro,_netdev,hard,timeo=600,retrans=2  0  0
```

Mount and verify:

```bash
sudo systemctl daemon-reload
sudo mount -a
findmnt /home
findmnt /projects
findmnt /software
```

The final client mapping is:

```text
storage:/home     → /home
storage:/project  → /projects
storage:/opt      → /software
```

## Permissions and user IDs

NFS permissions use Linux numeric user and group IDs. A user must have the same UID and GID on the storage server and compute nodes.

For example:

```text
alice:
  UID: 10001
  Primary GID: 20001
```

Later, LDAP, Active Directory, FreeIPA, or SSSD can provide consistent identity information across the cluster.

For a project directory:

```bash
sudo groupadd project-a
sudo mkdir -p /exports/project/project-a
sudo chown root:project-a /exports/project/project-a
sudo chmod 2770 /exports/project/project-a
```

The setgid bit in `2770` causes new files to inherit the project group.

## Storage design choices

NFS and LVM serve different purposes:

```text
LVM manages block storage on the storage server.
NFS shares mounted directories over the network.
```

The stack is:

```text
Disk/partition
  → LVM physical volume
  → LVM volume group
  → LVM logical volume
  → ext4 file system
  → local mount point
  → NFS export
  → client mount
```

This design works well for:

- Home directories
- Shared software
- Scripts and configuration
- Moderate project data
- Job input and output

A single NFS server can become a bottleneck for heavy parallel I/O. Use local NVMe scratch on compute nodes, or later evaluate a parallel file system such as Lustre or BeeGFS for large clusters.

## Backups and snapshots

RAID and LVM are not backups. A failure of the storage server can still destroy all logical volumes.

Back up important data to a separate system:

```text
Storage server → backup server → disk, object storage, or tape
```

LVM snapshots can support short backup windows, but a snapshot stored on the same server is lost with that server.

## Verification checklist

Run these checks on `storage`:

```bash
hostname -f
ip -br addr
sudo pvs
sudo vgs
sudo lvs
findmnt /exports/home
findmnt /exports/project
findmnt /exports/opt
df -hT /exports/home /exports/project /exports/opt
sudo exportfs -v
systemctl is-active nfs-server
sudo ss -lntp | grep 2049
```

Expected state:

```text
Hostname:              storage.param.com
Address:               192.168.100.20
LVM volume group:      nfs-vg
Mounted file systems:  /exports/home, /exports/project, /exports/opt
NFS service:           active
NFS port:              TCP 2049 listening
```

Run these checks from a client:

```bash
getent hosts storage.param.com
showmount -e storage.param.com
sudo mount -t nfs4 storage.param.com:/home /mnt/nfs-home-test
findmnt /mnt/nfs-home-test
```

## Troubleshooting

### `mount: wrong fs type` or `bad superblock`

The logical volume probably has no file system, or the file-system type in `/etc/fstab` is wrong.

```bash
sudo blkid /dev/nfs-vg/home-nfs
sudo lsblk -f
```

Format only a confirmed empty volume:

```bash
sudo mkfs.ext4 /dev/nfs-vg/home-nfs
```

### Exported directories are empty after reboot

The LVM file systems may not have mounted before NFS started.

```bash
findmnt /exports/home
sudo mount -a
sudo exportfs -rav
```

Check `/etc/fstab` and systemd mount ordering.

### `showmount` does not list exports

Check:

```bash
systemctl status nfs-server --no-pager
sudo exportfs -rav
sudo exportfs -v
sudo ss -lntp | grep 2049
```

### NFS mount says `access denied`

Check the client IP and export network:

```bash
ip -br addr
sudo exportfs -v
```

The client must be in `192.168.100.0/24` for the lab configuration.

### Write fails on a read/write export

Check ownership and permissions on the server:

```bash
ls -ld /exports/home
ls -ld /exports/project
id
```

NFS uses numeric UID and GID values. Later, use LDAP/AD/SSSD for consistent identity across nodes.

### The client hangs while accessing NFS

Check the storage server, network, and NFS port:

```bash
ping -c 3 storage.param.com
sudo ss -lntp | grep 2049
systemctl status nfs-server --no-pager
```

The `hard` mount option is safer for data integrity, but a disconnected server can cause commands and jobs using the mount to wait.

## Current completion state

The storage server is complete for the current HPC lab stage when:

```text
[✓] Static internal IP configured
[✓] DNS name resolves
[✓] LVM physical volumes created
[✓] nfs-vg volume group created
[✓] Logical volumes created
[✓] ext4 file systems created
[✓] Local mount points configured
[✓] File systems mounted
[✓] Local file creation tested
[✓] NFS server installed
[✓] NFSv4 exports configured
[✓] NFS mounts tested from head
[✓] /home and /project write tests passed
[✓] /opt read-only test passed
```

The next cluster step is to create `compute01.param.com`, configure its DNS records, test SSH, and mount the NFS exports permanently on the compute node.
