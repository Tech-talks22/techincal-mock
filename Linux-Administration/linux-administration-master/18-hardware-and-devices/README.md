# Hardware & Devices

> GitHub-ready command and real-time practice reference.

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| PCI devices | List PCI hardware | `lspci` | Identify virtual or physical network and storage controllers. |
| USB devices | List USB hardware | `lsusb` | Inspect attached USB devices on a physical lab machine. |
| CPU details | Inspect processor topology | `lscpu` | Confirm processor topology and virtualization capabilities. |
| Memory details | Inspect memory hardware | `free -h, dmidecode` | Collect memory capacity and hardware information where supported. |
| Block devices | Inspect disks | `lsblk, blkid` | Identify attached disks and filesystem signatures. |
| Device events | Inspect kernel and udev events | `dmesg, udevadm` | Investigate a device that is not detected correctly. |
| Sensors | Inspect temperature and fans | `sensors` | Review temperature and fan readings on supported hardware. |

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
