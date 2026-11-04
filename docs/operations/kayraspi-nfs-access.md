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
