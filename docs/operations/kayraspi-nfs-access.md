# kayraspi NFS access

Status as of 2026-11-03 (America/Anchorage): blocked, not repaired.
Canonical tracking: [#112](https://github.com/NeonButrfly/iCloudPlugin/issues/112).
No milestone: isolated infrastructure bug.

The requested repair is to allow kayraspi's current wireless address to access
its iCloud cloud-vault NFS share. Live inspection confirms wlan0 is
192.168.50.232/24 and /etc/fstab specifies
`192.168.50.86:/srv/cloud-vault /srv/cloud-vault nfs ro,_netdev 0 0`.
The share is not mounted; the boot journal reports connection refused.

kayraspi2.local resolves to 192.168.50.86. From kayraspi, TCP 22 and 111
respond on both 192.168.50.86 and 192.168.50.88, but TCP 2049 refuses
connections on both. Historical discovery lists 192.168.50.232 as an
allowed read-only client; the current server export configuration is unverified.
Do not assume an export ACL change alone fixes this failure.

SSH key-only login to kayraspi2.local as kay, admin, and root failed.
The operator has been asked for the correct SSH account or key access.
No server configuration or client mount configuration has changed.

Next: establish authenticated server access and verify hostname, backing disk,
NFS service logs, active exports and firewall. Preserve other clients and
read-only access for kayraspi. Back up configuration before edits, restore
service as evidence requires, then mount from kayraspi and verify source,
read-only options and actual directory reads. Update #112 with evidence;
close only after validation succeeds.

Validation performed: live client identity/address/fstab/mount journal,
server name resolution, and client-to-server TCP reachability.
No implementation tests added because no runtime repair has been applied.

## Follow-up: SSH key provisioning and connectivity

The operator authorized password bootstrap and a dedicated key login. An
Ed25519 key was generated locally outside the repository; it has not been
installed on the server. No credentials or private keys are committed.
Snapshot before this attempt: `f3eef910ccfef0bc2bd902a30fd7a0954c05f6d8`
(`chore: snapshot before NFS and SSH access repair`).

At 16:12 AKST, the Mac was on 172.20.10.12, outside the Pi LAN. Direct SSH
connections to 192.168.50.86, 192.168.50.88 and 192.168.50.232 timed out.
The Mac's existing Tailscale connection was enabled, but kayraspi at
100.96.90.42 remained offline and two Tailscale pings timed out; kayraspi2
was not listed in that tailnet. No password authentication was reached.
The immediate blocker is now network reachability, followed by installation
and verification of the authorized SSH key and the pending NFS repair.
The operator was asked to bring either Pi online in Tailscale or restore LAN
access. Issue #112 remains open; no repair is claimed.
