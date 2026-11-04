# kayraspi NFS access

Status as of 2026-11-03, 19:11 America/Anchorage: storage server recovered;
kayraspi client verification and exit-node configuration inspection remain
blocked by kayraspi being unreachable. Canonical tracking:
[#112](https://github.com/NeonButrfly/iCloudPlugin/issues/112), open.
No milestone: isolated infrastructure bug.

## Request and findings

Restore iCloud NFS access for kayraspi's current wireless address and establish
a dedicated SSH key login on the storage server. The last live inspection
of kayraspi confirmed wlan0 192.168.50.232/24 and this read-only fstab entry:
`192.168.50.86:/srv/cloud-vault /srv/cloud-vault nfs ro,_netdev 0 0`.
The client mount was absent and its journal reported connection refused.

Authenticated inspection identified kayraspi2 (192.168.50.86) as the server.
Its existing export already authorizes 192.168.50.232 and 192.168.50.196,
both rw with all_squash, anonuid/anongid 1000. Export ACLs were not changed;
the client's read-only fstab setting remains separate from server permissions.
Historical reports describing the export as read-only are superseded by this
live inspection.

The storage disk was missing from Linux block devices despite its Seagate USB
bridge being present. Kernel logs showed USB/UAS errors, aborted ext4 journal,
and filesystem removal on September 27. The USB storage interface had no
bound driver; the configured vault mount and NFS server were inactive.

## Changes and validation

- Installed the authorized dedicated Ed25519 public key for kay on kayraspi2.
  Verified a new connection using only that key; passwords and private keys
  are outside Git. The operator Mac now has SSH alias `kayraspi2-nfs`.
- A usb-storage bind attempt returned no such device; rebinding the existing
  USB interface 2-1:1.0 to uas recovered /dev/sda1 and the expected UUID
  7704e917-424f-41d6-a44f-4cad2bb2805a.
- Read-only e2fsck completed with exit 4 while journal recovery was pending.
  Safe automatic e2fsck preen recovered the journal and returned exit 0,
  reporting a clean filesystem (465113 files).
- Mounted the existing fstab entry on /srv/cloud-vault. Verified ext4 on
  /dev/sda1 and actual vault directories.
- Started the already-enabled nfs-server service. Verified active state,
  TCP 2049 listeners and both original exports.
- On authenticated tichuml1 (192.168.50.196), verified the existing NFSv4.2
  mount from 192.168.50.86 and successful remote document-vault directory reads.

No code tests were added; live filesystem, service, export and remote-client
checks validate this runtime recovery. No export/fstab permissions changed.

## Remaining work and risks

kayraspi's known LAN addresses and Tailscale address remain unreachable.
SSH also times out from kayraspi2, so its exit-node configuration could not
be read and its NFS mount could not be retried. Keep #112 open until kayraspi
is online, then verify its current wireless address, Tailscale configuration,
read-only NFS mount source/options and actual reads. Do not infer health
from the exit-node advertisement alone.

The historical USB disconnects may recur; inspect drive power/cabling if
they return. No hardware reliability guarantee is implied by this recovery.
NFS retains its existing RequiresMountsFor=/srv/cloud-vault dependency.

Snapshot before live changes:
`3b96b2ce9362b3b51b8bbbf51919f326199b00ce` —
`chore: snapshot before live NFS server repair`.
Earlier blocked attempts are recorded in #112 comments and Git history.
