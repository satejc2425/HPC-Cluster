# HPC storage server: LVM and NFSv4 (param.com lab)

Satej Rajendra Chougule

Build a server that shares home directories, project data and software with the cluster. Do the steps in order and check each one before moving on.

Related guides: [DNS](dns-server-setup.md), [internet access](internet-access-host-only.md), [NTP](ntp-server-setup.md).

## What you will learn

- **LVM** pools disks into one space and cuts it into resizable volumes.
- A **file system** (ext4) organises files inside a volume.
- **Mounting** attaches a file system to a directory.
- **NFS** lets other machines use that directory over the network.

```text
partitions (sdb1, sdb5, sdb6)
  → physical volumes (PV)
  → volume group nfs-vg
  → logical volumes
  → ext4
  → /exports/...
  → NFSv4 → clients
```

## Lab values

| Item | Value |
|---|---|
| Hostname | storage.param.com |
| IP | 192.168.100.20/24 (interface ens33) |
| Gateway and DNS | 192.168.100.128 |
| Volume group | nfs-vg |

| Volume | Size | Server path | Client path | Access |
|---|---|---|---|---|
| home-nfs | 10 GiB | /exports/home | /home | Read/write |
| project-data | 10 GiB | /exports/project | /projects | Read/write |
| opt-nfs | 4 GiB | /exports/opt | /software | Read-only |

You need Ubuntu 24.04 or compatible, `sudo`, and empty partitions.

## Step 1: set the network

**Why:** clients find the server by a fixed address and name.

```bash
sudo hostnamectl set-hostname storage.param.com
nmcli connection show
sudo nmcli con mod "Ethernet connection 1" ipv4.method manual ipv4.addresses 192.168.100.20/24 ipv4.gateway 192.168.100.128 ipv4.dns 192.168.100.128 ipv4.dns-search param.com
sudo nmcli con up "Ethernet connection 1"
```

Use your own connection name. Check:

```bash
ip -br addr
ip route                      # default via 192.168.100.128
getent hosts storage.param.com
ping -c 3 head.param.com
```

## Step 2: inspect the disks

**Why:** the next commands destroy data if you pick the wrong partition.

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
sudo fdisk -l /dev/sdb
sudo blkid /dev/sdb1 /dev/sdb5 /dev/sdb6
sudo apt install -y lvm2
```

Stop if a partition holds data. If `nfs-vg` already exists (`sudo vgs`, `sudo lvs`), skip to step 5 and do **not** format volumes that have a file system.

## Step 3: create the LVM layers

A **physical volume** is a partition prepared for LVM. A **volume group** pools them. A **logical volume** is a slice of the pool.

```bash
sudo pvcreate /dev/sdb1 /dev/sdb5 /dev/sdb6
sudo pvs

sudo vgcreate -s 8M nfs-vg /dev/sdb1 /dev/sdb5 /dev/sdb6
sudo vgs

sudo lvcreate -L 10G -n home-nfs nfs-vg
sudo lvcreate -L 10G -n project-data nfs-vg
sudo lvcreate -L 4G -n opt-nfs nfs-vg
sudo lvs
```

`-s 8M` sets the extent size, the unit LVM allocates in. `-L` gives a size.

## Step 4: format the volumes

**Why:** a new volume has no file system, so it can't hold files. **This erases the volume.**

```bash
sudo mkfs.ext4 /dev/nfs-vg/home-nfs
sudo mkfs.ext4 /dev/nfs-vg/project-data
sudo mkfs.ext4 /dev/nfs-vg/opt-nfs
sudo blkid /dev/nfs-vg/*
```

Each should show `TYPE="ext4"`.

## Step 5: mount the volumes

```bash
sudo mkdir -p /exports/{home,project,opt}
sudo nano /etc/fstab
```

Add:

```text
/dev/nfs-vg/home-nfs      /exports/home     ext4  defaults  0  2
/dev/nfs-vg/project-data  /exports/project  ext4  defaults  0  2
/dev/nfs-vg/opt-nfs       /exports/opt      ext4  defaults  0  2
```

```bash
sudo systemctl daemon-reload
sudo mount -a
df -hT /exports/home /exports/project /exports/opt
```

**Why fstab:** it remounts the volumes after a reboot. Check that all three show their LVM device, not the root disk.

## Step 6: install NFS

```bash
sudo apt update
sudo apt install -y nfs-kernel-server
sudo systemctl enable --now nfs-server
```

In `/etc/idmapd.conf`, set this under `[General]`, here and on every client:

```text
Domain = param.com
```

**Why:** NFSv4 names file owners as `user@domain`. A mismatch shows files as `nobody:nogroup`.

## Step 7: export the directories

`sudo nano /etc/exports`

```text
/exports          192.168.100.0/24(ro,fsid=0,no_subtree_check)
/exports/home     192.168.100.0/24(rw,sync,no_subtree_check,root_squash,fsid=1)
/exports/project  192.168.100.0/24(rw,sync,no_subtree_check,root_squash,fsid=2)
/exports/opt      192.168.100.0/24(ro,sync,no_subtree_check,root_squash,fsid=3)
```

| Option | Meaning |
|---|---|
| rw / ro | Read-write / read-only |
| sync | Data is saved before the server replies |
| root_squash | Root on a client is not root on the server |
| no_subtree_check | Skips an extra check that causes problems with renames |
| fsid=0 | The NFSv4 top folder, so clients mount `/home`, not `/exports/home` |

```bash
sudo exportfs -rav
sudo systemctl restart nfs-idmapd nfs-server
sudo exportfs -v
```

## Step 8: firewall

```bash
sudo ufw allow from 192.168.100.0/24 to any port 22 proto tcp
sudo ufw allow from 192.168.100.0/24 to any port 2049 proto tcp
sudo ufw enable
sudo ufw status
```

Allow SSH before enabling. NFSv4 needs only TCP 2049.

## Step 9: test from head

```bash
sudo apt install -y nfs-common
sudo mkdir -p /mnt/nfs-home-test /mnt/nfs-project-test /mnt/nfs-opt-test
sudo mount -t nfs4 storage.param.com:/home /mnt/nfs-home-test
sudo mount -t nfs4 storage.param.com:/project /mnt/nfs-project-test
sudo mount -t nfs4 storage.param.com:/opt /mnt/nfs-opt-test
findmnt -t nfs4
```

`showmount -e` may fail with this firewall, because it uses extra NFSv3 ports. The mounts above are the real test.

**Write test.** NFS checks numeric IDs, so `id satej` must give the same numbers on both machines. On storage:

```bash
sudo install -d -o satej -g satej /exports/home/nfs-test /exports/project/nfs-test
```

On head, as satej:

```bash
touch /mnt/nfs-home-test/nfs-test/file-from-head
touch /mnt/nfs-project-test/nfs-test/file-from-head
touch /mnt/nfs-opt-test/should-fail      # must fail: read-only
```

Then unmount:

```bash
sudo umount /mnt/nfs-home-test /mnt/nfs-project-test /mnt/nfs-opt-test
```

## Step 10: mount on compute nodes (planned)

Mounting over `/home` **hides the node's local home directories**. Keep a local admin account outside `/home`, or console access, and first copy each user's home to `/exports/home`.

```bash
sudo apt install -y nfs-common
sudo mkdir -p /projects /software
```

`/etc/fstab`:

```text
storage.param.com:/home     /home      nfs4  rw,_netdev,hard  0  0
storage.param.com:/project  /projects  nfs4  rw,_netdev,hard  0  0
storage.param.com:/opt      /software  nfs4  ro,_netdev,hard  0  0
```

```bash
sudo systemctl daemon-reload
sudo mount -a
```

`_netdev` waits for the network. `hard` keeps retrying if the server is down, which protects data but can make programs wait.

## Shared project folders

```bash
sudo groupadd -g 3000 project-a
sudo install -d -o root -g project-a -m 2770 /exports/project/project-a
```

The `2` (setgid) makes new files take the project group. Use the same GID on every machine, or get users and groups from [LDAP](ldap-server-setup.md).

## Growing a volume

The group has only about 1 GiB free, so check `sudo vgs` first.

```bash
sudo lvextend -r -L +500M /dev/nfs-vg/project-data
```

`-r` grows the file system too. To add space, create a new partition, run `pvcreate` on it, then `vgextend nfs-vg`.

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| wrong fs type, bad superblock | No file system on the volume | `sudo blkid`; format only if empty |
| Export is empty after reboot | Volume not mounted | `findmnt /exports/home`, `sudo mount -a` |
| access denied | Client outside the allowed network | `sudo exportfs -v` |
| Permission denied on write | UID or GID mismatch, or folder permissions | `id`, `ls -ld` |
| Files owned by nobody | idmapd domain differs | Match `Domain`, run `sudo nfsidmap -c` on the client |
| Client hangs | Server or port unreachable | `ping storage.param.com`, check UFW and `nfs-server` |

## Backups

LVM is not a backup. If the server or its disk fails, all volumes can be lost. Copy important data to a separate machine.

## Checklist

- [ ] Static IP and DNS name work
- [ ] PVs, nfs-vg and logical volumes exist
- [ ] All three volumes mounted, and still mounted after a reboot
- [ ] NFS active and exports listed
- [ ] Mounts from head succeed
- [ ] Write tests pass and `/opt` refuses writes
- [ ] Compute node mounts
