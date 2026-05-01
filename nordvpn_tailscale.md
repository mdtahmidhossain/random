# Using Tailscale with NordVPN Kill Switch on Linux

This note explains how to let Tailscale keep working while NordVPN's Linux kill switch is enabled.

It is written with placeholders so it can be shared publicly.

## Goal

Use both services at the same time:

```text
NordVPN: connected
NordVPN Kill Switch: enabled
Tailscale: connected
```

NordVPN protects normal internet traffic.
Tailscale remains usable for private device-to-device access.

## Why this is needed

On Linux, NordVPN's allowlist is subnet/port based.
Traffic that matches allowlist rules bypasses the VPN tunnel and is not blocked by the kill switch.

Tailscale needs a few exceptions so it can:

- reach other Tailscale devices;
- reach the Tailscale login/control-plane service;
- use direct peer connections where possible.

## Minimum useful allowlist

Replace `<HOME_LAN_SUBNET>` with your own local LAN CIDR.

Example formats:

```text
192.168.x.0/24
10.x.x.0/24
172.16.x.0/24
```

Run:

```bash
nordvpn allowlist add subnet <HOME_LAN_SUBNET>
nordvpn allowlist add subnet 100.64.0.0/10
nordvpn allowlist add subnet 192.200.0.0/24
nordvpn allowlist add port 41641 protocol UDP
```

## What each rule does

```text
<HOME_LAN_SUBNET>
```

Allows access to local LAN devices while NordVPN kill switch is enabled.

```text
100.64.0.0/10
```

Allows traffic to Tailscale device IPs.

```text
192.200.0.0/24
```

Allows access to Tailscale login/control-plane endpoints.

```text
41641 UDP
```

Helps Tailscale create direct peer-to-peer connections instead of relying only on relays.

## Optional rule

```bash
nordvpn allowlist add subnet 199.165.136.0/24
```

This is for Tailscale logging infrastructure.
It may help reduce Tailscale health warnings, but it is not usually required for basic device-to-device access.

## Check NordVPN settings

```bash
nordvpn settings
```

Expected shape:

```text
Kill Switch: enabled
Allowlisted ports:
    41641 UDP
Allowlisted subnets:
    <HOME_LAN_SUBNET>
    100.64.0.0/10
    192.200.0.0/24
```

Optional:

```text
    199.165.136.0/24
```

## Start or reconnect Tailscale

If Tailscale is already authenticated:

```bash
sudo systemctl restart tailscaled
sudo tailscale up --accept-dns=false
```

If the machine is not authenticated yet, create a Tailscale auth key in the Tailscale admin console, then run:

```bash
read -r -s -p "Paste Tailscale auth key: " TSKEY
echo

sudo tailscale up \
  --auth-key="$TSKEY" \
  --accept-dns=false

unset TSKEY
```

Do not commit auth keys to files or shell scripts.

## Test

Check Tailscale status:

```bash
tailscale status
tailscale ip -4
```

Ping another Tailscale device:

```bash
tailscale ping <TAILSCALE_DEVICE_IP>
```

For a TCP service on another Tailscale device:

```bash
nc -z -G 2 <TAILSCALE_DEVICE_IP> <PORT>
```

Example service checks:

```bash
nc -z -G 2 <TAILSCALE_DEVICE_IP> 22
nc -z -G 2 <TAILSCALE_DEVICE_IP> 445
```

## Remove rules

Remove a subnet:

```bash
nordvpn allowlist remove subnet <SUBNET>
```

Remove UDP port 41641:

```bash
nordvpn allowlist remove port 41641 protocol UDP
```

Remove all allowlist entries:

```bash
nordvpn allowlist remove all
```

## References

- Tailscale firewall ports and IP ranges: https://tailscale.com/docs/reference/faq/firewall-ports
- NordVPN Linux allowlist commands: https://support.nordvpn.com/hc/en-us/articles/19618692366865-What-is-Split-Tunneling-and-how-to-use-it-with-NordVPN
