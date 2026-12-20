# Boot & Kernel

> GitHub-ready command and real-time practice reference.

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Boot target | Inspect default systemd target | `systemctl get-default, systemctl list-units` | Confirm whether server boots into multi-user or graphical mode. |
| Boot logs | Inspect current and previous boot | `journalctl -b, journalctl -b -1` | Investigate errors during latest or previous boot. |
| Kernel version | Inspect running kernel | `uname -r` | Verify active kernel after a planned update. |
| Kernel messages | Inspect kernel messages | `dmesg, dmesg -T` | Investigate hardware, driver and kernel warnings. |
| Kernel modules | List and inspect modules | `lsmod, modinfo` | Check whether a required kernel module is loaded. |
| Module management | Load or remove module | `modprobe` | Load a required module in a controlled lab. |
| Sysctl | Inspect kernel parameters | `sysctl -a, sysctl -n` | Review approved kernel network or memory tuning settings. |
| Initramfs | Inspect or rebuild initramfs | `lsinitramfs, dracut` | Learn recovery procedures for missing drivers or initramfs issues. |
| Bootloader | Inspect boot entries | `grubby, grubby --info=ALL` | Review kernel boot entries in a lab; avoid casual production changes. |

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
