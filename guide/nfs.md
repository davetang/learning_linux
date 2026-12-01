# Mount an NFS share on Debian/Ubuntu

Replace these placeholders with your own values:

| Placeholder    | Example          | Meaning                          |
|----------------|------------------|----------------------------------|
| `nas.lan`      | `192.168.1.50`   | NFS server hostname or IP        |
| `/export/data` | `/volume1/data`  | Path the server exports          |
| `/mnt/nas`     |                  | Local directory to mount it on   |

## 1. Install the NFS client

```bash
sudo apt update
sudo apt install nfs-common
```

## 2. See what the server exports

```bash
showmount -e nas.lan
```

`showmount` only works with NFSv3. An NFSv4-only server may time out or say
`Program not registered`. If that happens, get the export path from the NAS
admin page and go to step 3.

The server must also allow your client's IP address. On a NAS, this is the
NFS permission rule on the shared folder.

## 3. Mount it by hand to test

```bash
sudo mkdir -p /mnt/nas
sudo mount -t nfs nas.lan:/export/data /mnt/nas
```

Check that it worked:

```bash
findmnt /mnt/nas     # source, type, options
df -h /mnt/nas       # size and free space
nfsstat -m           # NFS version and options in use
ls /mnt/nas
```

To force an NFS version, add `-o vers=4.2` (or `vers=3`) to the mount command.

To unmount it:

```bash
sudo umount /mnt/nas
```

## 4. Mount automatically on restart

Make a backup of `/etc/fstab` before you edit it. A bad line can stop the
machine from booting.

```bash
sudo cp /etc/fstab /etc/fstab.bak
sudo vi /etc/fstab
```

Add **one** of these lines at the end of the file.

**Option A: mount at boot**

```
nas.lan:/export/data  /mnt/nas  nfs  defaults,_netdev,nofail  0  0
```

**Option B: mount the first time something uses it** (best for laptops,
Wi-Fi, or a NAS that is sometimes off)

```
nas.lan:/export/data  /mnt/nas  nfs  defaults,_netdev,nofail,x-systemd.automount,x-systemd.idle-timeout=600,x-systemd.mount-timeout=30  0  0
```

What the options do:

| Option                       | Effect                                                    |
|------------------------------|-----------------------------------------------------------|
| `_netdev`                    | Network filesystem: wait for the network before mounting  |
| `nofail`                     | Keep booting if the server is down                        |
| `x-systemd.automount`        | Mount when `/mnt/nas` is first accessed, not at boot      |
| `x-systemd.idle-timeout=600` | Unmount after 10 minutes of no use                        |
| `x-systemd.mount-timeout=30` | Give up after 30 seconds instead of hanging               |
| `vers=4.2` (optional)        | Pin the NFS version                                       |

The last two fields (`0  0`) turn off `dump` backups and boot-time `fsck`.
Always use `0 0` for network shares.

### Apply the change without rebooting

Check the file for mistakes, then tell systemd to reread it:

```bash
sudo findmnt --verify          # checks fstab; the mount point must exist
sudo systemctl daemon-reload
```

For **Option A**:

```bash
sudo mount -a
findmnt /mnt/nas
```

For **Option B**:

```bash
sudo systemctl start mnt-nas.automount
ls /mnt/nas                    # first access triggers the mount
findmnt /mnt/nas
```

The unit name is the mount path with `/` changed to `-` (`/mnt/nas` becomes
`mnt-nas.automount`). Before the first access, `findmnt` shows the type as
`autofs`. After it, `findmnt` also shows the `nfs` mount.

### Test with a real reboot

```bash
sudo reboot
# after logging back in
ls /mnt/nas
findmnt /mnt/nas
```

### Remove the auto mount

```bash
sudo umount /mnt/nas                                   # Option A
sudo systemctl stop mnt-nas.mount mnt-nas.automount    # Option B
sudo vi /etc/fstab                                     # delete the line
sudo systemctl daemon-reload
```

## 5. Troubleshooting

| Problem | Likely fix |
|---------|------------|
| `access denied by server while mounting` | The server does not allow your client's IP, or the export path is wrong. Check the NAS NFS rule and the exact path (Synology paths start with `/volume1/`). |
| Can read but `Permission denied` when writing | NFS matches users by number (UID/GID), not name. Your `id -u` must match the owner on the server, or set user mapping/squash on the NAS. `root` on the client becomes `nobody` on the server by default. |
| `Protocol not supported` | NFS version mismatch. Try `-o vers=3` or `-o vers=4.1`. |
| Mount hangs | Usually a firewall. NFSv4 needs TCP port 2049; NFSv3 also needs 111. Test with `timeout 3 bash -c '</dev/tcp/nas.lan/2049' && echo open`. |
| `ls` or `df` freezes when the server is off | NFS keeps retrying by default (`hard` mount). Run `sudo umount -f -l /mnt/nas`. Use Option B for servers that go away. |
| `Stale file handle` | The export changed or the server restarted. Run `sudo umount -f -l /mnt/nas`, then mount again. |
| Boot stops in emergency mode | There's a mistake in `/etc/fstab`. In the emergency shell, run `mount -o remount,rw /` and `cp /etc/fstab.bak /etc/fstab`, then reboot. |

If the NAS only offers SMB (Windows) shares, the steps are the same but use
the `cifs-utils` package and `-t cifs`. NFS is the usual choice between Linux
machines.
