# Shared Storage

> GitHub-ready command and real-time practice reference.

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| NFS client | Inspect and mount NFS shares | `showmount -e, mount -t nfs, findmnt` | Mount a shared application directory from an NFS server. |
| NFS server exports | Inspect and export shared paths | `/etc/exports, exportfs -v, exportfs -ra` | Configure and review NFS exports in a lab. |
| NFS troubleshooting | Inspect RPC and NFS service | `rpcinfo, showmount, journalctl` | Investigate why a client cannot mount a shared NFS path. |
| SMB/CIFS client | Access SMB shares | `mount -t cifs, smbclient` | Access a shared directory hosted by a Windows-compatible file server. |
| Persistent shared mounts | Configure remote mounts | `/etc/fstab, systemctl status remote-fs.target` | Ensure a shared directory mounts reliably after boot. |
| Shared permissions | Investigate UID, GID and ACL | `id, getfacl, chmod, chown` | Diagnose access issues caused by UID/GID or ACL mismatches. |

## Lab record
- Date:
- Linux distribution/version:
- Lab environment:
- Commands practised:
- Expected result:
- Actual result:
- Troubleshooting notes:
- Evidence/screenshot:

## Safety
Practise destructive operations only on disposable VM disks and test accounts. Review command manuals and verify target paths/devices before changes.
