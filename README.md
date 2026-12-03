# template-config
Scripts to help configure my Proxmox template VMs and the VMs cloned from them.

> These scripts are written for my own network and ship with defaults that reflect it (private
> IPv4 ranges, an internal domain name, and an IPv6 ULA prefix - see below). If you're using these
> scripts outside of my network, look for the comments in `config.sh` and `templatize.sh` marking
> which default values are network-specific and change them (or answer the relevant prompt
> differently) before running.

## Workflow

1. Build/update a "golden" VM (hostname `debian-template`), then run `templatize.sh` on it to scrub
   host-specific state and shut it down. Convert the resulting disk into a Proxmox template.
2. Clone a new VM from the template, boot it, and run `config.sh` to give it its own hostname,
   addressing, and secrets.
3. `regenerate-secrets.sh` is a standalone remediation script for VMs that were already cloned
   from a template before host key regeneration worked correctly (see below) - it rotates a live,
   in-service VM's SSH host keys and systemd random seed without touching anything else.

### Getting these scripts onto a VM

The golden/template VMs are built minimal (no guaranteed network client like `curl`), so these
scripts are never fetched by the guest itself:
- Normally, `proxmox/build-debian-template.sh` (in the `misc` repo) fetches the current versions
  straight into the golden VM's target filesystem using the *build host's* `curl`, before the VM
  ever boots.
- To update an already-built `debian-template` VM without rebuilding it (e.g. after a
  `template-config` change), run `push-scripts.sh [host]` (defaults to `debian-template`) from
  your workstation - it scp's `templatize.sh`/`config.sh` over and fixes ownership/permissions.

## Scripts

- **templatize.sh** - run on the golden VM before converting it to a template. Clears the
  machine-id, SSH host keys, package caches, user history/SSH state, logs, DHCP leases, and the
  systemd random seed, then sets a placeholder network config and shuts the VM down. The
  placeholder config is IPv6 only: a static ULA address built by the convention below, with a
  static gateway. It sets `IPv6AcceptRA=no` because the
  template has no machine-id at this point and accepting the router's RA would trigger a DHCPv6
  client that needs one to generate a DUID.

  Clearing `/etc/machine-id` here only fixes half the problem: on this systemd-boot (BLS)
  golden image, `misc/proxmox/build-debian-template.sh` pins `/etc/kernel/entry-token` to a
  static `debian` string *before* it first calls `kernel-install add`, in the chroot, ahead of
  where this script ever runs. Without that pin, `kernel-install` falls back to machine-id as
  the boot entry's token, generates one on the spot (since none exists yet at that point), and
  bakes it into the entry's kernel cmdline as `systemd.machine_id=<id>` - which unconditionally
  overwrites `/etc/machine-id` on every boot, for every VM cloned from that one template,
  regardless of what this script or `config.sh` set it to. See
  `misc/proxmox/machine-id-boot-entry-plan.md` for the full writeup. If you're adapting these
  scripts for a different template build pipeline, make sure whatever builds your golden image
  does the same before its first `kernel-install add`.
- **config.sh** - run as root on a freshly cloned VM. Interactively prompts for hostname, whether
  the host is IPv6 only (the default), address, VLAN, IPv4 gateway (dual-stack only), DNS, and the IPv6 ULA prefix (see
  below), writes the network config, regenerates the machine-id and SSH host keys, and reboots.
- **push-scripts.sh** - run from your workstation to scp the current `templatize.sh`/`config.sh`
  onto a target VM's `/opt/template-config` (defaults to `debian-template`). See "Getting these
  scripts onto a VM" above - not fetched by `build-debian-template.sh`, never ends up on a
  template or a clone.
- **regenerate-secrets.sh** - run as root on an already-configured, in-service VM to rotate its
  SSH host keys and systemd random seed. Safe to run live: existing SSH sessions are unaffected,
  but any client that has previously connected will see a host key mismatch until it refreshes its
  `known_hosts` (the script prints the new fingerprints and refresh instructions). Not part of the
  golden/clone lifecycle above - a one-off remediation tool, scp it over only when needed.

## IPv6 addressing convention

Every host gets a static IPv6 address, built by encoding
IPv4-style octets and VLAN tag directly into an IPv6 ULA (Unique Local Address, RFC 4193) prefix for
readability. An IPv6-only host still picks its octets this way; a dual-stack host also gets them as
its IPv4 address:

```
<ULA prefix>:<VLAN tag>:<octet1>:<octet2>:<octet3>:<octet4>
```

For example, with the ULA prefix `fdc1:e344:ba0a` (my own network's prefix, used as the default
below), `10.2.12.100` on VLAN `12` becomes `fdc1:e344:ba0a:12:10:2:12:100`. A configured host
takes its IPv6 default route from router advertisements. The template placeholder ignores those,
so it has a static gateway, encoded the same way as its address. DNS servers always use VLAN `5`, regardless of which
VLAN the host itself is on.

**The ULA prefix is private to my network and must not be reused elsewhere** - a ULA prefix is
meant to be randomly generated so that two networks are unlikely to collide if ever connected
(e.g. generate your own at https://www.unique-local-ipv6.com/). `config.sh` prompts for the ULA
prefix (defaulting to mine, for my own convenience - override it if you're not me) along with the
address and VLAN tag, and computes the IPv6 values automatically. `templatize.sh`
holds its own settings as variables (`ulaPrefix`, `templateOctets`, `templateVlan`, `dnsServer1`,
`domain`, etc.) near the top of the file with a comment marking them as network-specific - edit
them there before running.
