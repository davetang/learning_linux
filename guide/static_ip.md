# Set a static IP address on Debian/Ubuntu

Replace these placeholders with your own values:

| Placeholder          | Example          | Meaning                                              |
|----------------------|------------------|------------------------------------------------------|
| `enp1s0`             | `eth0`, `wlp2s0` | Network interface name                               |
| `192.168.1.50/24`    |                  | New address and prefix (`/24` = `255.255.255.0`)     |
| `192.168.1.1`        |                  | Gateway (usually your router), also used for DNS     |
| `1.1.1.1`            | `9.9.9.9`        | Second DNS server                                    |
| `Wired connection 1` |                  | NetworkManager connection name (section A only)      |

This guide covers IPv4 only.

**Easier option:** most home routers can reserve an address for a device
("DHCP reservation", set on the router's admin page). The machine stays on
DHCP but always gets the same IP, and nothing changes on Linux.

**Working over SSH?** Your session drops when the address changes. Reconnect
to the new address. Keep console access (keyboard and screen, or the VM
console) in case something goes wrong.

**Cloud VM?** Set the address in the provider's console instead. A static IP
inside the VM can cut you off.

## 1. Find your current settings

```bash
ip -br addr                 # interface names and addresses
ip route | grep default     # "default via 192.168.1.1 dev enp1s0": gateway and interface
cat /etc/resolv.conf        # DNS servers ("nameserver" lines)
```

If `/etc/resolv.conf` only shows `nameserver 127.0.0.53`, systemd-resolved is
in use. Run `resolvectl dns` to see the real servers.

Pick an address on the same network that is outside the router's DHCP range
(see the router's admin page), so the router never gives it to another
device. Check that nothing answers on it:

```bash
ping -c 2 192.168.1.50      # should get no reply
```

## 2. Find what manages the network

Run these checks in order and go to the section for the **first** match.
`command not found` means that tool isn't installed: go to the next row.

| Check                                | If you see                     | Go to                |
|--------------------------------------|--------------------------------|----------------------|
| `nmcli device status`                | `enp1s0` is `connected`        | A. NetworkManager    |
| `ls /etc/netplan/`                   | one or more `.yaml` files      | B. Netplan           |
| `grep iface /etc/network/interfaces` | `iface enp1s0 inet dhcp`       | C. ifupdown          |
| `networkctl list`                    | `enp1s0` is `configured`       | D. systemd-networkd  |

Rule of thumb: desktops use NetworkManager, Ubuntu Server uses Netplan, and
Debian servers use ifupdown.

## A. NetworkManager (`nmcli`)

Find the connection name (the `NAME` column). It is often
`Wired connection 1`, `netplan-enp1s0`, or the Wi-Fi network name.

```bash
nmcli connection show
```

Set the address and bring the connection up again:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses 192.168.1.50/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "192.168.1.1 1.1.1.1"
sudo nmcli connection up "Wired connection 1"
```

The setting is saved and survives a restart. For Wi-Fi it applies to that
network only; other Wi-Fi networks still use DHCP.

To go back to DHCP:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method auto ipv4.addresses "" ipv4.gateway "" ipv4.dns ""
sudo nmcli connection up "Wired connection 1"
```

`nmtui` gives a text menu for the same settings if you prefer.

## B. Netplan (Ubuntu Server, some cloud images)

Back up the folder, then open the file in it. The name varies, for example
`50-cloud-init.yaml` or `00-installer-config.yaml`.

```bash
sudo cp -a /etc/netplan ~/netplan.bak
sudo vi /etc/netplan/50-cloud-init.yaml
```

Make the block for your interface look like this (leave any other interfaces
in the file alone):

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp1s0:
      dhcp4: false
      addresses:
        - 192.168.1.50/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [192.168.1.1, 1.1.1.1]
```

Indent with spaces, never tabs. Older guides use `gateway4:`, which is
deprecated: use `routes:` as shown. For Wi-Fi the block sits under `wifis:`
instead of `ethernets:`; keep its `access-points:` part.

If the file is `50-cloud-init.yaml`, stop cloud-init from rewriting it at the
next boot:

```bash
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

Check and apply:

```bash
sudo chmod 600 /etc/netplan/*.yaml   # netplan warns if other users can read them
sudo netplan generate                # reports mistakes in the file
sudo netplan try                     # applies it; press Enter within 120 s to keep it
```

If you don't press Enter, `netplan try` puts the old settings back, so a
mistake can't lock you out.

Over SSH, run `netplan try` inside `tmux` (or `screen`). When the address
changes your session drops: SSH to the new address, run `tmux attach`, and
press Enter. If you can't get back in, it reverts on its own and the old
address works again. Add `--timeout 300` for more time.

`sudo netplan apply` applies the file straight away, with no rollback.

## C. ifupdown (`/etc/network/interfaces`, Debian)

```bash
sudo cp /etc/network/interfaces /etc/network/interfaces.bak
sudo vi /etc/network/interfaces
```

Change the DHCP stanza:

```
allow-hotplug enp1s0
iface enp1s0 inet dhcp
```

to:

```
allow-hotplug enp1s0
iface enp1s0 inet static
    address 192.168.1.50/24
    gateway 192.168.1.1
```

Keep the `allow-hotplug` or `auto` line that is already there.

### DNS

With a static address nothing updates `/etc/resolv.conf` any more, so set
DNS yourself. See what kind of file it is:

```bash
ls -l /etc/resolv.conf
```

| `/etc/resolv.conf` is                       | Set DNS like this                                                                                      |
|---------------------------------------------|--------------------------------------------------------------------------------------------------------|
| A plain file                                | `sudo vi /etc/resolv.conf`: one `nameserver 192.168.1.1` line per server                               |
| A link to `/run/resolvconf/...`             | Add `dns-nameservers 192.168.1.1 1.1.1.1` to the `iface` stanza above                              |
| A link to `/run/systemd/resolve/...`        | Set `DNS=192.168.1.1 1.1.1.1` in `/etc/systemd/resolved.conf`, then `sudo systemctl restart systemd-resolved` |

### Apply

The simplest way is to reboot, then connect to the new address:

```bash
sudo reboot
```

Without a reboot (from the console only): run `sudo ifdown enp1s0` **before**
you edit the file, and `sudo ifup enp1s0` after. `ifdown` reads the file to
decide how to stop the interface. If you edit first, the DHCP client keeps
running in the background.

## D. systemd-networkd (without Netplan)

```bash
ls /etc/systemd/network/
```

If a `.network` file there has `Name=enp1s0`, edit it. Otherwise create a
new one:

```bash
sudo vi /etc/systemd/network/10-enp1s0.network
```

```ini
[Match]
Name=enp1s0

[Network]
Address=192.168.1.50/24
Gateway=192.168.1.1
DNS=192.168.1.1
DNS=1.1.1.1
```

There must be no `DHCP=yes` line. networkd uses the first matching file in
name order, so the `10-` prefix puts this file ahead of catch-all files such
as `Name=en*`.

```bash
sudo systemctl restart systemd-networkd
```

`DNS=` only works if systemd-resolved is running
(`systemctl is-active systemd-resolved`). If it isn't, set DNS in
`/etc/resolv.conf` as in section C.

## 3. Check it works

```bash
ip -br addr show enp1s0      # shows 192.168.1.50/24
ip route | grep default      # default via 192.168.1.1
ping -c 3 192.168.1.1        # reaches the router
ping -c 3 1.1.1.1            # reaches the internet
ping -c 3 debian.org         # DNS works
```

Reboot once and run the checks again to make sure the setting is saved.

## 4. Troubleshooting

| Problem | Likely fix |
|---------|------------|
| SSH freezes after the change | Expected when the address changes. Connect to the new address. If that fails, log in on the console and restore the backup. |
| Old and new address both shown | The DHCP client is still running. Reboot. |
| `ping 1.1.1.1` works but `ping debian.org` fails | DNS isn't set. Check `/etc/resolv.conf` (or `resolvectl dns`) and the DNS step for your section. |
| Router answers but nothing beyond it | Wrong gateway. Check `ip route`. |
| Network drops in and out | Another device has the same address. Check with `sudo arping -D -c 3 -I enp1s0 192.168.1.50` (package `iputils-arping`): any reply means the address is taken. Pick one outside the router's DHCP range. |
| Netplan: `Permissions for ... are too open` | `sudo chmod 600 /etc/netplan/*.yaml` |
| Netplan: `Invalid YAML` or `inconsistent indentation` | A tab or a wrong indent. Use spaces only and match the example. |
| Static IP gone after a reboot (Ubuntu) | cloud-init rewrote `50-cloud-init.yaml`. Disable it (section B) and set the address again. |
| `nmcli device status` shows `unmanaged` | NetworkManager is leaving the interface to another tool (ifupdown or Netplan). Use that tool's section. |
