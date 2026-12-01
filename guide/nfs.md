# Mount an NFS share on Debian/Ubuntu

Replace these placeholders with your own values:

| Placeholder    | Example          | Meaning                          |
|----------------|------------------|----------------------------------|
| `nas.lan`      | `192.168.1.50`   | NFS server hostname or IP        |
| `/export/data` | `/volume1/data`  | Path the server exports          |
| `/mnt/nas`     |                  | Local directory to mount it on   |
| `192.168.1.60` |                  | This client's IP address         |

## 1. Install the NFS client

```bash
sudo apt update
sudo apt install nfs-common
```

## 2. See what the server exports

```bash
showmount -e nas.lan
```

Each line shows an export path and the clients allowed to mount it.

`showmount` only works with NFSv3. An NFSv4-only server may time out or say
`Program not registered`. If that happens, get the export path from
`/etc/exports` on the server or from the NAS admin page.

### Allow this client on the server

The server only lets in the clients it lists for each export. Get this
client's IP address (run on the client):

```bash
ip -br addr
```

Give the client a fixed address (see [static_ip.md](static_ip.md)).
Otherwise the rule stops matching when DHCP gives it a new one.

**Linux server (Debian/Ubuntu).** Run these on the server:

```bash
sudo cp /etc/exports /etc/exports.bak
sudo vi /etc/exports
```

Each line is an export path followed by the clients that may mount it, each
with its own options in brackets. Add the new client to the end of the line
for the export, copying the options the other clients have. Here
`192.168.1.20` is an existing client:

```
/export/data  192.168.1.20(rw,sync,no_subtree_check)  192.168.1.60(rw,sync,no_subtree_check)
```

Don't put a space between the address and `(`. With a space, the options
apply to every host on the network and this client gets read-only defaults.

`rw` allows writing (`ro` for read-only). To allow a whole network instead
of one machine, use `192.168.1.0/24(rw,sync,no_subtree_check)`.

Reload the exports and check them:

```bash
sudo exportfs -ra    # reread /etc/exports without restarting the NFS server
sudo exportfs -v     # each export with its clients and options
```

If `sudo ufw status` says `active`, also open the NFS port to the client
(TCP 2049, enough for NFSv4):

```bash
sudo ufw allow from 192.168.1.60 to any port nfs
```

**NAS.** On Synology, go to Control Panel > Shared Folder, select the
folder, then Edit > NFS Permissions > Create. Enter the client's IP under
Hostname or IP and set Privilege to Read/Write. Other NAS systems have the
same setting on the NFS share's edit page (called hosts, networks or allowed
clients).

If `showmount` works with your server, run it again: the new IP should be in
the list.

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
| `access denied by server while mounting` | The server does not allow your client's IP, or the export path is wrong. Add the client on the server (step 2) and check the exact path (Synology paths start with `/volume1/`). |
| Can read but `Permission denied` when writing | NFS matches users by number (UID/GID), not name. Your `id -u` must match the owner on the server, or set user mapping/squash on the NAS. `root` on the client becomes `nobody` on the server by default. |
| `Protocol not supported` | NFS version mismatch. Try `-o vers=3` or `-o vers=4.1`. |
| Mount hangs | Usually a firewall. NFSv4 needs TCP port 2049; NFSv3 also needs 111. Test with `timeout 3 bash -c '</dev/tcp/nas.lan/2049' && echo open`. |
| `ls` or `df` freezes when the server is off | NFS keeps retrying by default (`hard` mount). Run `sudo umount -f -l /mnt/nas`. Use Option B for servers that go away. |
| `Stale file handle` | The export changed or the server restarted. Run `sudo umount -f -l /mnt/nas`, then mount again. |
| Boot stops in emergency mode | There's a mistake in `/etc/fstab`. In the emergency shell, run `mount -o remount,rw /` and `cp /etc/fstab.bak /etc/fstab`, then reboot. |

If the NAS only offers SMB (Windows) shares, the steps are the same but use
the `cifs-utils` package and `-t cifs`. NFS is the usual choice between Linux
machines.
