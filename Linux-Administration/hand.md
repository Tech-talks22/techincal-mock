# Linux Administration Mastery -- Real-Time Use Case Repository

> A GitHub-ready learning repository covering Linux concepts,
> sub-concepts, commands, production scenarios, practical tasks,
> verification, and troubleshooting.

## How to use this repository

For every sub-concept, follow this workflow:

1.  Understand the purpose.
2.  Read the real-time scenario.
3.  Perform the task in a disposable Linux VM or lab.
4.  Verify the result.
5.  Intentionally reproduce a safe failure and troubleshoot it.
6.  Save your command history and observations.

**OS note:** Commands may differ between Ubuntu/Debian and
RHEL/Rocky/AlmaLinux. Some commands require packages to be installed.
Use `man <command>` and `--help` before running unfamiliar commands.

**Safety:** Never practise destructive disk, filesystem, recursive
permission, account deletion, or firewall changes on a production
server. Use a disposable VM and take a snapshot first.

------------------------------------------------------------------------

# 1. Repository structure

Create this structure in GitHub:

``` text
linux-administration-real-time/
├── README.md
├── 00-learning-roadmap/
│   ├── linux-learning-roadmap.md
│   ├── lab-environment.md
│   └── command-practice-tracker.md
├── 01-files-and-directories/
├── 02-file-viewing-and-searching/
├── 03-system-information/
├── 04-users-and-groups/
├── 05-permissions-and-ownership/
├── 06-process-management/
├── 07-networking/
├── 08-disk-and-storage-management/
├── 09-archive-and-compression/
├── 10-package-management/
├── 11-service-management/
├── 12-log-management/
├── 13-scheduling-and-automation/
├── 14-shell-and-environment/
├── 15-boot-and-kernel/
├── 16-linux-security/
├── 17-backup-and-recovery/
├── 18-hardware-and-devices/
├── 19-performance-and-troubleshooting/
├── 20-virtualization-and-containers/
├── 21-filesystem-internals/
├── 22-shared-storage/
└── templates/
    ├── concept-use-case-template.md
    ├── incident-report-template.md
    └── lab-record-template.md
```

Inside **each numbered topic folder**, create:

``` text
README.md
01-concepts-and-sub-concepts.md
02-command-reference.md
03-real-time-use-cases.md
04-hands-on-labs.md
05-troubleshooting-scenarios.md
06-interview-questions.md
```

------------------------------------------------------------------------

# 2. Master concept and real-time use-case index

Each item below is a sub-concept to study and document. The use case
explains where it appears in real operations.

## 01 -- Files and Directories

  ------------------------------------------------------------------------------
  Sub-concept             Commands to practise    Real-time company use case
  ----------------------- ----------------------- ------------------------------
  Current directory       `pwd`                   An engineer checks which
                                                  directory they are in before
                                                  running a deployment script.

  List files              `ls`, `ls -l`,          Support checks whether an
                          `ls -la`, `ls -lh`      application config file exists
                                                  and who owns it.

  Change directory        `cd`, `cd ..`, `cd ~`,  An administrator navigates
                          `cd -`                  between application, log, and
                                                  configuration folders.

  Create files            `touch`                 Create a placeholder file for
                                                  a new application
                                                  configuration or test.

  Create directories      `mkdir`, `mkdir -p`     Create nested release
                                                  directories such as
                                                  `/opt/app/releases/2026-12`.

  Copy files              `cp`, `cp -r`, `cp -a`  Copy a configuration file
                                                  before changing it or stage
                                                  application files for
                                                  deployment.

  Move and rename         `mv`                    Move a release into its
                                                  deployment directory or rename
                                                  an old config file.

  Remove files            `rm`, `rmdir`           Remove temporary files after a
                                                  successful deployment.

  File types              `file`, `stat`          Identify whether an uploaded
                                                  artifact is a text file,
                                                  archive, or executable.

  Links                   `ln`, `ln -s`,          Point `/opt/app/current` to
                          `readlink`              the active release directory
                                                  for quick rollbacks.

  Directory size          `du`, `du -sh`          Identify which application
                                                  directory is consuming disk
                                                  space.

  File metadata and       `stat`, `touch`         Check when a configuration
  timestamps                                      file was last modified during
                                                  incident investigation.
  ------------------------------------------------------------------------------

## 02 -- File Viewing and Searching

  --------------------------------------------------------------------------
  Sub-concept             Commands to practise       Real-time company use
                                                     case
  ----------------------- -------------------------- -----------------------
  Read complete file      `cat`, `tac`               Read a small
                                                     configuration file or
                                                     view its lines in
                                                     reverse order.

  Read large files        `less`, `more`             Inspect a large
                                                     application log without
                                                     loading the entire file
                                                     into an editor.

  First and last lines    `head`, `tail`             Check the beginning of
                                                     a config or the latest
                                                     application log
                                                     entries.

  Follow live logs        `tail -f`, `tail -F`       Watch an application
                                                     log while reproducing a
                                                     production-like issue.

  Search text             `grep`, `grep -i`,         Find `ERROR`, a request
                          `grep -n`, `grep -r`       ID, or a failed login
                                                     in logs and config
                                                     files.

  Find files              `find`                     Locate all `.log` files
                                                     older than a retention
                                                     threshold.

  Locate command/files    `which`, `whereis`,        Find the executable
                          `locate`                   path or locate a known
                                                     file on a server.

  Count and compare       `wc`, `sort`, `uniq`,      Count errors, identify
                          `diff`                     repeated IPs, or
                                                     compare old and new
                                                     config files.

  Text processing         `cut`, `awk`, `sed`, `tr`  Extract fields from
                                                     access logs or safely
                                                     transform text in a
                                                     copied config.

  Pipelines               `grep ... | sort | uniq`   Produce a quick summary
                                                     of the most frequent
                                                     error messages.
  --------------------------------------------------------------------------

## 03 -- System Information

  ------------------------------------------------------------------------
  Sub-concept             Commands to practise     Real-time company use
                                                   case
  ----------------------- ------------------------ -----------------------
  OS identification       `cat /etc/os-release`,   Confirm OS and version
                          `hostnamectl`            before installing a
                                                   monitoring agent.

  Kernel version          `uname -a`, `uname -r`   Check kernel
                                                   compatibility during a
                                                   driver or security
                                                   investigation.

  Hostname                `hostname`,              Verify the server
                          `hostnamectl`            identity before making
                                                   a change.

  Uptime and load         `uptime`                 Check whether a server
                                                   has been running
                                                   unusually long or is
                                                   under load.

  CPU information         `lscpu`, `nproc`         Confirm CPU count when
                                                   sizing an application
                                                   VM.

  Memory information      `free -h`, `vmstat`      Check available memory
                                                   when an application is
                                                   being killed or slowed.

  System identity         `whoami`, `id`, `who`,   Confirm which account
                          `w`                      is logged in and who
                                                   else is connected.

  Environment details     `env`, `printenv`        Check whether required
                                                   application environment
                                                   variables are present.

  Date and time           `date`, `timedatectl`    Investigate log
                                                   timestamp mismatches
                                                   and time
                                                   synchronization issues.
  ------------------------------------------------------------------------

## 04 -- Users and Groups

  -----------------------------------------------------------------------
  Sub-concept             Commands to practise    Real-time company use
                                                  case
  ----------------------- ----------------------- -----------------------
  Create user             `useradd`, `adduser`    Create a dedicated,
                                                  non-root account for a
                                                  new application support
                                                  engineer.

  Create home directory   `useradd -m`            Ensure a new engineer
                                                  has a home directory
                                                  for SSH keys and shell
                                                  files.

  Set login shell         `useradd -s`, `chsh`    Give a service account
                                                  a non-interactive shell
                                                  where appropriate.

  Set password            `passwd`                Set or reset a local
                                                  lab user's password.

  View user identity      `id`, `whoami`,         Confirm UID, primary
                          `getent passwd`         group, and account
                                                  details during access
                                                  troubleshooting.

  Modify user             `usermod`               Add an engineer to an
                                                  approved support group
                                                  or change account
                                                  attributes.

  Lock and unlock account `passwd -l`,            Temporarily disable a
                          `passwd -u`,            compromised test
                          `usermod -L`,           account while
                          `usermod -U`            investigating.

  Create group            `groupadd`              Create a shared
                                                  `app-support` group for
                                                  a team.

  Modify group            `groupmod`, `gpasswd`   Update group membership
                                                  after an approved team
                                                  change.

  List group membership   `groups`,               Verify whether a
                          `getent group`          developer belongs to
                                                  the deployment group.

  Delete user/group       `userdel`, `groupdel`   Deprovision a lab
                                                  account after
                                                  confirming ownership
                                                  and data retention.

  Password aging          `chage`                 Review password expiry
                                                  settings for local
                                                  accounts.

  Sudo access             `visudo`, `sudo -l`     Grant and audit
                                                  least-privilege
                                                  administrative access.
  -----------------------------------------------------------------------

## 05 -- Permissions and Ownership

  -----------------------------------------------------------------------
  Sub-concept             Commands to practise    Real-time company use
                                                  case
  ----------------------- ----------------------- -----------------------
  Read permission         `chmod`, `ls -l`        Allow an application
                                                  process to read a
                                                  required configuration
                                                  file.

  Write permission        `chmod`                 Allow an approved
                                                  deployment group to
                                                  update a release
                                                  directory.

  Execute permission      `chmod +x`              Fix a deployment script
                                                  that fails with
                                                  `Permission denied`.

  Numeric permissions     `chmod 644`,            Apply standard file and
                          `chmod 755`             directory permissions
                                                  after deployment.

  Symbolic permissions    `chmod u+x`,            Add execute permission
                          `chmod g-w`             for the owner without
                                                  changing other
                                                  permissions.

  Ownership               `chown`                 Assign application
                                                  files to the service
                                                  account that runs the
                                                  application.

  Group ownership         `chgrp`                 Set a shared
                                                  directory's group to
                                                  `app-support`.

  Recursive               `chown -R`, `chmod -R`  Correct ownership in a
  ownership/permissions                           lab release tree;
                                                  verify the target
                                                  carefully before
                                                  recursive changes.

  Default permissions     `umask`                 Ensure newly created
                                                  files are not more
                                                  permissive than company
                                                  policy allows.

  Special bits            setuid, setgid, sticky  Maintain group
                          bit; `chmod`            inheritance on a shared
                                                  team directory or
                                                  protect a shared
                                                  temporary directory.

  ACL                     `getfacl`, `setfacl`    Give one named engineer
                                                  access without changing
                                                  the whole group
                                                  permission model.

  SELinux context         `getenforce`, `ls -Z`,  Diagnose why a web
                          `restorecon`,           server cannot access a
                          `semanage`              file even though Unix
                                                  permissions appear
                                                  correct.
  -----------------------------------------------------------------------

## 06 -- Process Management

  -----------------------------------------------------------------------
  Sub-concept             Commands to practise    Real-time company use
                                                  case
  ----------------------- ----------------------- -----------------------
  List processes          `ps`, `ps aux`,         Identify the process
                          `ps -ef`                running a
                                                  production-like
                                                  application.

  Live process view       `top`, `htop`           Find a process
                                                  consuming excessive CPU
                                                  or memory.

  Process search          `pgrep`, `pidof`, `ps`  Find the PID of a
                                                  service before
                                                  investigating it.

  Stop process            `kill`, `pkill`,        Gracefully stop a stuck
                          `killall`               lab process after
                                                  identifying its owner
                                                  and impact.

  Signals                 `kill -TERM`,           Send the appropriate
                          `kill -KILL`,           signal to a process;
                          `kill -HUP`             use force-kill only as
                                                  a last resort.

  Priority                `nice`, `renice`        Adjust the scheduling
                                                  priority of a
                                                  non-critical batch job
                                                  in a lab.

  Background jobs         `&`, `jobs`, `fg`,      Run a long-running
                          `bg`, `nohup`           maintenance task
                                                  without keeping the
                                                  terminal open.

  Process tree            `pstree`                Understand parent-child
                                                  relationships when a
                                                  service spawns workers.

  Open files              `lsof`                  Identify which process
                                                  is holding a file or
                                                  listening resource
                                                  open.
  -----------------------------------------------------------------------

## 07 -- Networking

  -----------------------------------------------------------------------
  Sub-concept             Commands to practise    Real-time company use
                                                  case
  ----------------------- ----------------------- -----------------------
  IP addresses            `ip addr`,              Confirm the server's
                          `hostname -I`           private IP during
                                                  application
                                                  connectivity checks.

  Interfaces and links    `ip link`               Check whether a network
                                                  interface is up or
                                                  down.

  Routes                  `ip route`              Investigate why a
                                                  server cannot reach
                                                  another subnet.

  DNS lookup              `dig`, `nslookup`,      Check whether an
                          `getent hosts`          application hostname
                                                  resolves to the
                                                  expected IP.

  Connectivity            `ping`                  Test basic reachability
                                                  where ICMP is
                                                  permitted.

  Port connectivity       `nc -vz`, `curl -v`,    Verify whether an
                          `telnet` if installed   application port is
                                                  reachable from another
                                                  host.

  HTTP requests           `curl`, `wget`          Test a health endpoint
                                                  and inspect HTTP
                                                  response headers.

  Listening ports         `ss -tulnp`, `lsof -i`  Find which process is
                                                  listening on port 8080.

  Firewall                `ufw`, `firewall-cmd`,  Check whether host
                          `nft`                   firewall rules allow an
                                                  approved application
                                                  port.

  SSH                     `ssh`, `scp`, `sftp`,   Securely connect to a
                          `ssh-keygen`            server and transfer
                                                  deployment artifacts.

  Packet capture          `tcpdump`               Capture traffic in an
                                                  approved lab to
                                                  investigate connection
                                                  failures.

  Network statistics      `ip -s link`, `ss -s`   Check interface errors
                                                  and socket summary
                                                  during network
                                                  incidents.
  -----------------------------------------------------------------------

## 08 -- Disk and Storage Management

  -----------------------------------------------------------------------
  Sub-concept             Commands to practise    Real-time company use
                                                  case
  ----------------------- ----------------------- -----------------------
  Block devices           `lsblk`, `blkid`        Identify a newly
                                                  attached cloud volume
                                                  before mounting it.

  Disk usage              `df -h`, `df -i`        Investigate disk-full
                                                  and inode-full alerts.

  Directory usage         `du -sh`,               Find which directory is
                          `du -h --max-depth=1`   consuming the most
                                                  space.

  Partition inspection    `fdisk -l`, `parted -l` Inspect a lab disk's
                                                  partition layout before
                                                  planning expansion.

  Partition creation      `fdisk`, `parted`       Create a partition on a
                                                  disposable VM disk.

  Filesystem creation     `mkfs`                  Format a new lab
                                                  partition before
                                                  mounting it.
                                                  **Destructive.**

  Mount and unmount       `mount`, `umount`       Mount a new data volume
                                                  at `/data` for an
                                                  application.

  Persistent mounts       `/etc/fstab`, `findmnt` Ensure a data volume
                                                  mounts after reboot;
                                                  validate carefully
                                                  before rebooting.

  Swap                    `swapon`, `swapoff`,    Inspect swap usage
                          `free -h`               during memory pressure
                                                  investigation.

  LVM                     `pvs`, `vgs`, `lvs`,    Expand a logical volume
                          `pvcreate`, `vgcreate`, after a cloud disk has
                          `lvcreate`, `lvextend`  been enlarged.

  Filesystem growth       `resize2fs`,            Grow an ext4 or XFS
                          `xfs_growfs`            filesystem after
                                                  extending its
                                                  underlying volume.

  RAID                    `mdadm`                 Inspect or practise
                                                  software RAID in a
                                                  disposable multi-disk
                                                  VM.
  -----------------------------------------------------------------------

## 09 -- Archive and Compression

  -----------------------------------------------------------------------
  Sub-concept             Commands to practise    Real-time company use
                                                  case
  ----------------------- ----------------------- -----------------------
  Create tar archive      `tar -cvf`              Bundle application logs
                                                  for a support ticket.

  Extract tar archive     `tar -xvf`              Extract a release
                                                  package into a staging
                                                  directory.

  gzip compression        `gzip`, `gunzip`        Compress older log
                                                  files to reduce storage
                                                  use.

  bzip2 compression       `bzip2`, `bunzip2`      Work with a compressed
                                                  backup supplied by
                                                  another team.

  xz compression          `xz`, `unxz`            Compress large archival
                                                  files where higher
                                                  compression is useful.

  List archive            `tar -tf`               Inspect archive
                                                  contents before
                                                  extracting.

  Zip files               `zip`, `unzip`          Exchange a compressed
                                                  bundle with a team
                                                  using ZIP format.

  Integrity checks        `sha256sum`             Verify that a
                                                  transferred backup or
                                                  artifact matches its
                                                  checksum.
  -----------------------------------------------------------------------

## 10 -- Package Management

  -----------------------------------------------------------------------
  Sub-concept             Commands to practise    Real-time company use
                                                  case
  ----------------------- ----------------------- -----------------------
  Refresh package         `apt update`,           Refresh repository
  metadata                `dnf makecache`         metadata before
                                                  installing an approved
                                                  package.

  Install packages        `apt install`,          Install `curl`, `git`,
                          `dnf install`,          or a monitoring agent
                          `yum install`           on a server.

  Remove packages         `apt remove`,           Remove an obsolete
                          `dnf remove`            package after checking
                                                  dependencies.

  Update packages         `apt upgrade`,          Apply approved OS
                          `dnf upgrade`           package updates during
                                                  a maintenance window.

  Search packages         `apt search`,           Find the package that
                          `dnf search`            provides a required
                                                  utility.

  Package details         `apt show`, `dnf info`, Check package version
                          `rpm -qi`               and metadata during a
                                                  vulnerability review.

  Installed package list  `dpkg -l`, `rpm -qa`    Audit installed
                                                  software on a server.

  Package file ownership  `dpkg -S`, `rpm -qf`    Find which package
                                                  installed a binary or
                                                  config file.

  Repository              `apt` sources,          Troubleshoot package
  configuration           `dnf repolist`          installation failures
                                                  caused by repository
                                                  configuration.
  -----------------------------------------------------------------------

## 11 -- Service Management

  ---------------------------------------------------------------------------------------
  Sub-concept             Commands to practise                    Real-time company use
                                                                  case
  ----------------------- --------------------------------------- -----------------------
  Service status          `systemctl status`                      Check whether Nginx or
                                                                  an application service
                                                                  is running.

  Start and stop          `systemctl start`, `systemctl stop`     Start a service after
                                                                  configuration
                                                                  validation or stop it
                                                                  during maintenance.

  Restart and reload      `systemctl restart`, `systemctl reload` Apply a configuration
                                                                  change using the least
                                                                  disruptive supported
                                                                  operation.

  Enable at boot          `systemctl enable`, `systemctl disable` Ensure an approved
                                                                  application service
                                                                  starts after reboot.

  List services           `systemctl list-units --type=service`   Review active services
                                                                  during server
                                                                  inventory.

  Unit configuration      `systemctl cat`, `systemctl edit`       Inspect or override a
                                                                  service unit safely.

  Failed services         `systemctl --failed`                    Identify services that
                                                                  failed during startup.

  Daemon reload           `systemctl daemon-reload`               Load a changed systemd
                                                                  unit definition.
  ---------------------------------------------------------------------------------------

## 12 -- Log Management

  -----------------------------------------------------------------------
  Sub-concept             Commands to practise    Real-time company use
                                                  case
  ----------------------- ----------------------- -----------------------
  System journal          `journalctl`            Investigate system and
                                                  service events around
                                                  an incident.

  Service-specific logs   `journalctl -u nginx`   Review logs for one
                                                  service instead of
                                                  searching all system
                                                  logs.

  Time-filtered logs      `journalctl --since`,   Narrow an investigation
                          `--until`               to the incident time
                                                  window.

  Follow journal          `journalctl -f`         Watch new service
                                                  events while testing a
                                                  fix.

  Traditional log files   `less`, `tail`, `grep`  Search authentication,
                          on `/var/log`           boot, or application
                                                  logs.

  Authentication logs     `journalctl`,           Investigate failed SSH
                          `/var/log/auth.log`,    logins and sudo
                          `/var/log/secure`       activity; file path
                                                  varies by distribution.

  Log rotation            `logrotate`,            Prevent application
                          `logrotate -d`          logs from filling the
                                                  disk.

  Audit events            `ausearch`, `auditctl`  Investigate
                                                  security-relevant file
                                                  or system activity
                                                  where auditd is
                                                  configured.
  -----------------------------------------------------------------------

## 13 -- Scheduling and Automation

  -------------------------------------------------------------------------
  Sub-concept             Commands to practise      Real-time company use
                                                    case
  ----------------------- ------------------------- -----------------------
  User cron               `crontab -e`,             Schedule a daily report
                          `crontab -l`              or cleanup script for a
                                                    dedicated account.

  System cron             `/etc/crontab`,           Manage centrally
                          `/etc/cron.d/`            configured scheduled
                                                    maintenance jobs.

  Cron logs               `journalctl`, cron log    Troubleshoot a
                          files                     scheduled job that did
                                                    not run.

  One-time scheduling     `at`, `atq`, `atrm`       Schedule a one-off task
                                                    during a maintenance
                                                    window.

  systemd timers          `systemctl list-timers`   Schedule a
                                                    service-based task with
                                                    systemd.

  Script execution        `bash`, `sh`, executable  Automate routine checks
                          scripts                   such as disk usage and
                                                    service status.
  -------------------------------------------------------------------------

## 14 -- Shell and Environment

  -----------------------------------------------------------------------
  Sub-concept             Commands to practise    Real-time company use
                                                  case
  ----------------------- ----------------------- -----------------------
  Shell identification    `echo $SHELL`,          Confirm which shell is
                          `ps -p $$`              used by an automation
                                                  account.

  Variables               `VAR=value`, `export`   Pass environment
                                                  configuration to an
                                                  application process.

  Environment             `env`, `printenv`,      Troubleshoot a missing
                          `unset`                 environment variable in
                                                  a deployment.

  Command history         `history`               Review commands used
                                                  during a lab
                                                  investigation; avoid
                                                  exposing secrets in
                                                  history.

  Aliases                 `alias`, `unalias`      Create safe shortcuts
                                                  for frequently used
                                                  operational commands.

  Redirection             `>`, `>>`, `<`, `2>`,   Save command output and
                          `2>&1`                  errors to an incident
                                                  evidence file.

  Pipes                   `|`                     Chain commands to
                                                  filter and summarize
                                                  diagnostic output.

  Exit status             `$?`, `exit`            Make a shell script
                                                  fail when a critical
                                                  command fails.

  Quoting and expansion   quotes, `$VAR`,         Prevent spaces or
                          `$(command)`            special characters from
                                                  breaking automation
                                                  scripts.

  Shell startup files     `.bashrc`,              Configure PATH and
                          `.bash_profile`,        environment for
                          `/etc/profile`          interactive or login
                                                  sessions.
  -----------------------------------------------------------------------

## 15 -- Boot and Kernel

  --------------------------------------------------------------------------
  Sub-concept             Commands to practise       Real-time company use
                                                     case
  ----------------------- -------------------------- -----------------------
  Boot target             `systemctl get-default`,   Check the server's
                          `systemctl set-default`    default systemd boot
                                                     target.

  Boot logs               `journalctl -b`, `dmesg`   Investigate errors
                                                     reported during the
                                                     latest boot.

  Kernel version          `uname -r`                 Verify the running
                                                     kernel after a planned
                                                     update.

  Kernel messages         `dmesg -T`                 Inspect hardware,
                                                     driver, and kernel
                                                     warnings.

  Kernel modules          `lsmod`, `modinfo`,        Check whether a
                          `modprobe`                 required kernel module
                                                     is loaded.

  Sysctl settings         `sysctl`,                  Review approved kernel
                          `/etc/sysctl.conf`         network or memory
                                                     tuning settings.

  Initramfs and           `lsinitramfs`, `dracut`,   Understand boot
  bootloader              `grubby`                   troubleshooting and
                                                     kernel recovery
                                                     procedures. Do not
                                                     modify a production
                                                     bootloader casually.
  --------------------------------------------------------------------------

## 16 -- Linux Security

  -----------------------------------------------------------------------
  Sub-concept             Commands to practise    Real-time company use
                                                  case
  ----------------------- ----------------------- -----------------------
  Sudo policy             `sudo -l`, `visudo`     Audit which
                                                  administrative commands
                                                  a user can run.

  SSH hardening           `sshd -T`, `ssh-keygen` Review SSH
                                                  configuration and use
                                                  key-based access.

  Firewall policy         `ufw`, `firewall-cmd`,  Confirm only approved
                          `nft`                   inbound ports are
                                                  allowed.

  SELinux                 `getenforce`,           Diagnose policy denials
                          `sestatus`, `ausearch`, affecting a web
                          `restorecon`            application.

  File integrity          `sha256sum`, `aide` if  Detect unexpected
                          installed               changes to important
                                                  files.

  Account review          `getent passwd`,        Review local accounts
                          `last`, `lastlog`       and recent login
                                                  activity.

  Open ports              `ss -tulpen`            Review listening
                                                  services and reduce
                                                  unnecessary exposure.

  Security updates        `apt`, `dnf`            Apply approved security
                                                  patches through change
                                                  management.
  -----------------------------------------------------------------------

## 17 -- Backup and Recovery

  -----------------------------------------------------------------------
  Sub-concept             Commands to practise    Real-time company use
                                                  case
  ----------------------- ----------------------- -----------------------
  File backup             `cp -a`, `tar`          Back up application
                                                  configuration before a
                                                  release.

  Incremental-style sync  `rsync`                 Synchronize application
                                                  data to a backup
                                                  location.

  Remote copy             `scp`, `sftp`,          Transfer backup files
                          `rsync over SSH`        to a secured backup
                                                  host.

  Checksums               `sha256sum`             Verify backup integrity
                                                  after transfer.

  Restore files           `tar -xvf`, `rsync`     Restore a deleted
                                                  configuration file in a
                                                  lab.

  Backup scheduling       `cron`, systemd timers  Run recurring backups
                                                  and report failures.

  Recovery validation     `diff`, `sha256sum`,    Confirm that restored
                          application tests       data is complete and
                                                  usable.
  -----------------------------------------------------------------------

## 18 -- Hardware and Devices

  -----------------------------------------------------------------------
  Sub-concept             Commands to practise    Real-time company use
                                                  case
  ----------------------- ----------------------- -----------------------
  PCI devices             `lspci`                 Identify virtual or
                                                  physical network and
                                                  storage controllers.

  USB devices             `lsusb`                 Inspect attached USB
                                                  devices on a physical
                                                  lab machine.

  CPU details             `lscpu`                 Confirm processor
                                                  topology and
                                                  virtualization
                                                  capabilities.

  Memory details          `free`, `dmidecode` if  Inspect memory capacity
                          installed               and system hardware
                                                  details.

  Block devices           `lsblk`, `blkid`        Identify disks and
                                                  filesystem signatures.

  Device events           `dmesg`, `udevadm`      Investigate a device
                                                  that is not detected
                                                  correctly.

  Hardware sensors        `sensors` if installed  Review temperature and
                                                  fan readings on
                                                  supported hardware.
  -----------------------------------------------------------------------

## 19 -- Performance and Troubleshooting

  -----------------------------------------------------------------------
  Sub-concept             Commands to practise    Real-time company use
                                                  case
  ----------------------- ----------------------- -----------------------
  CPU pressure            `top`, `htop`, `mpstat` Investigate high CPU
                                                  alerts and identify the
                                                  responsible process.

  Memory pressure         `free`, `vmstat`, `sar` Investigate memory
                                                  exhaustion and
                                                  swapping.

  Disk capacity           `df`, `du`, `find`      Find large or old files
                                                  when a disk usage alert
                                                  fires.

  Disk I/O                `iostat`, `iotop` if    Investigate slow
                          installed               application response
                                                  caused by storage
                                                  activity.

  Network performance     `ss`, `sar -n`,         Investigate latency,
                          `iperf3` if installed   retransmissions, or
                                                  throughput problems.

  Process diagnostics     `ps`, `pidstat`, `lsof` Identify resource-heavy
                                                  processes and open
                                                  files.

  Kernel/system events    `dmesg`, `journalctl`   Correlate kernel
                                                  warnings with
                                                  application failures.

  Root-cause method       `date`, `uptime`,       Follow a repeatable
                          `free`, `df`, `ss`,     sequence instead of
                          `journalctl`            running random commands
                                                  during an incident.
  -----------------------------------------------------------------------

## 20 -- Virtualization and Containers

  --------------------------------------------------------------------------
  Sub-concept             Commands to practise       Real-time company use
                                                     case
  ----------------------- -------------------------- -----------------------
  Virtualization check    `lscpu`,                   Confirm whether a Linux
                          `systemd-detect-virt`      host is running in a VM
                                                     or container.

  KVM/libvirt             `virsh`, `virt-install` if Inspect and manage lab
                          installed                  virtual machines.

  Docker containers       `docker ps`,               Inspect a containerized
                          `docker images`,           application during
                          `docker logs`              deployment
                                                     troubleshooting.

  Container execution     `docker exec`,             Inspect configuration
                          `docker inspect`           and processes inside a
                                                     running lab container.

  Container storage       `docker volume ls`,        Verify persistent data
                          `docker volume inspect`    volumes for a
                                                     container.

  Container networking    `docker network ls`,       Troubleshoot
                          `docker network inspect`   communication between
                                                     application containers.

  Kubernetes node basics  `crictl`, `kubectl` where  Inspect container
                          installed/configured       runtime state and
                                                     Kubernetes workloads on
                                                     a cluster node.
  --------------------------------------------------------------------------

## 21 -- Filesystem Internals

  -----------------------------------------------------------------------
  Sub-concept             Commands to practise    Real-time company use
                                                  case
  ----------------------- ----------------------- -----------------------
  Filesystem types        `df -T`, `lsblk -f`     Confirm whether a data
                                                  volume uses XFS, ext4,
                                                  or another filesystem.

  Inodes                  `df -i`, `stat`         Diagnose a server that
                                                  cannot create files
                                                  despite free disk
                                                  capacity.

  Mount table             `findmnt`, `mount`      Trace which filesystem
                                                  backs an application
                                                  directory.

  Filesystem labels and   `blkid`, `lsblk -f`     Use stable identifiers
  UUIDs                                           in persistent mount
                                                  configuration.

  Filesystem checks       `fsck` for supported    Understand filesystem
                          unmounted filesystems   consistency checks in a
                                                  recovery lab. Never run
                                                  repair commands on a
                                                  mounted filesystem.

  XFS tools               `xfs_info`,             Inspect or learn
                          `xfs_repair`            recovery workflows for
                                                  XFS in a safe lab.

  Open/deleted files      `lsof +L1`              Find disk space held by
                                                  a deleted log file that
                                                  a process still has
                                                  open.
  -----------------------------------------------------------------------

## 22 -- Shared Storage

  -------------------------------------------------------------------------------------
  Sub-concept             Commands to practise                  Real-time company use
                                                                case
  ----------------------- ------------------------------------- -----------------------
  NFS client              `showmount`, `mount -t nfs`,          Mount a shared
                          `findmnt`                             application directory
                                                                from an NFS server.

  NFS configuration       `/etc/exports`, `exportfs`            Understand how an NFS
                                                                server exports a shared
                                                                directory in a lab.

  NFS troubleshooting     `rpcinfo`, `showmount`, `journalctl`  Investigate a client
                                                                that cannot mount a
                                                                shared NFS path.

  SMB/CIFS                `mount -t cifs`, `smbclient` if       Access a shared
                          installed                             directory hosted by a
                                                                Windows-compatible file
                                                                server.

  Persistent shared       `/etc/fstab`,                         Ensure a shared
  mounts                  `systemctl status remote-fs.target`   directory is mounted
                                                                reliably after boot.

  Permissions on shared   `id`, `getfacl`, `chmod`, `chown`     Diagnose access issues
  storage                                                       caused by UID/GID or
                                                                ACL mismatches.
  -------------------------------------------------------------------------------------

------------------------------------------------------------------------

# 3. Copy-paste template for every sub-concept

Save this as `templates/concept-use-case-template.md`.

``` markdown
# Concept: <CONCEPT NAME>

## 1. What is it?
Explain the concept in simple words.

## 2. Why is it used?
Explain the operational purpose.

## 3. Sub-concepts
- Sub-concept 1
- Sub-concept 2
- Sub-concept 3

## 4. Commands
| Command | Purpose | Example |
|---|---|---|
| command | What it does | command example |

## 5. Real-time company scenario
**Scenario:** Describe a realistic ticket or incident.

**Business impact:** What is affected?

**Task:** What is the Linux administrator expected to do?

## 6. Hands-on steps
1. Step one
2. Step two
3. Step three

## 7. Verification
Commands and expected result.

## 8. Troubleshooting
| Symptom | Possible cause | Investigation | Fix |
|---|---|---|---|
| Error | Cause | Commands | Safe corrective action |

## 9. Production precautions
- Required approval:
- Backup or rollback:
- Risk:
- Validation:

## 10. Interview questions
1. Question
2. Question
3. Question

## 11. My lab evidence
- Date:
- Linux distribution:
- Lab environment:
- Result:
- Screenshot or terminal output:
```

------------------------------------------------------------------------

# 4. Sample completed use case -- Permissions

Save as `05-permissions-and-ownership/03-real-time-use-cases.md`.

## Ticket: Deployment script fails with Permission denied

**Ticket ID:** LINUX-001\
**Priority:** P2 -- deployment blocked\
**Scenario:** The deployment team reports that `/opt/app/deploy.sh`
exists, but executing it returns `Permission denied`.

### Objective

Investigate the permissions and grant only the access required.

### Investigation

``` bash
whoami
id
ls -l /opt/app/deploy.sh
stat /opt/app/deploy.sh
namei -l /opt/app/deploy.sh
```

### Lab-only example fix

``` bash
# Inspect first. Do not blindly change permissions.
chmod u+x /opt/app/deploy.sh

# Verify the permission changed.
ls -l /opt/app/deploy.sh
```

If the script must be executable by an approved group, use a group-based
permission design rather than granting access to everyone. Confirm
directory traversal permissions and ownership too.

### Verification

``` bash
test -x /opt/app/deploy.sh && echo "Executable"
```

### Root-cause questions

-   Does the user have execute permission on the file?
-   Does the user have execute/traverse permission on every parent
    directory?
-   Is the filesystem mounted with `noexec`?
-   Is SELinux denying access?
-   Is the script interpreter available?

### Production precautions

-   Follow the change approval process.
-   Do not use `chmod 777` as a quick fix.
-   Record the original permissions before changing them.
-   Validate using the same account that runs the deployment.

------------------------------------------------------------------------

# 5. Sample completed use case -- Disk management

Save as `08-disk-and-storage-management/03-real-time-use-cases.md`.

## Ticket: Linux server disk usage reached 95%

**Ticket ID:** LINUX-002\
**Priority:** P1/P2 depending on business impact\
**Scenario:** Monitoring reports that the application server's root
filesystem is almost full.

### Investigation

``` bash
date
hostname
df -hT
df -i
du -xhd1 / 2>/dev/null | sort -h
```

If a directory is large, inspect it further:

``` bash
du -xhd1 /var 2>/dev/null | sort -h
find /var/log -type f -size +100M -ls
```

### Safe response approach

1.  Identify the affected filesystem.
2.  Identify the largest directories and files.
3.  Check whether logs are actively written or held open by processes.
4.  Check log rotation and retention policy.
5.  Get approval before deleting or moving application data.
6.  Recheck `df -hT` and confirm the alert clears.

### Special investigation

``` bash
lsof +L1
```

A deleted file may still consume disk space while a process keeps it
open. Coordinate a safe service restart or reload if appropriate; do not
kill processes blindly.

### Production precautions

Never run `rm -rf` against an unfamiliar path. Do not format,
repartition, or resize a production volume without an approved change,
backup, and recovery plan.

------------------------------------------------------------------------

# 6. Sample completed use case -- Networking

Save as `07-networking/03-real-time-use-cases.md`.

## Ticket: Application cannot connect to database on port 3306

**Ticket ID:** LINUX-003\
**Scenario:** An application host cannot establish a connection to its
database endpoint.

### Investigation from the application host

``` bash
date
hostname
ip addr
ip route
getent hosts <database-hostname>
nc -vz <database-hostname> 3306
```

If `nc` is unavailable, use an approved alternative such as `curl` for
HTTP services or install the required diagnostic package through the
approved process.

### Interpret the result

-   DNS lookup fails: investigate DNS configuration and name resolution.
-   Host resolves but TCP connection times out: check routing, security
    groups/network ACLs, firewall rules, and destination availability.
-   Connection is refused: host is reachable but the port may not be
    listening or a firewall may reject it.
-   TCP connects but application login fails: investigate database
    credentials, grants, TLS, and application configuration.

### Production precautions

Do not open database ports to the internet. Confirm the source,
destination, port, and approved network path before changing firewall or
cloud network rules.

------------------------------------------------------------------------

# 7. Sample completed use case -- Process management

## Ticket: Application process is consuming high CPU

**Ticket ID:** LINUX-004

### Investigation

``` bash
uptime
top
ps -eo pid,ppid,user,%cpu,%mem,stat,etime,cmd --sort=-%cpu | head
```

Inspect a specific process:

``` bash
ps -p <PID> -o pid,ppid,user,%cpu,%mem,stat,etime,cmd
lsof -p <PID>
```

### Response

1.  Identify the process and service owner.
2.  Check application logs and recent deployments.
3.  Determine whether the load is expected.
4.  Contact the service owner before terminating a business-critical
    process.
5.  Use the service manager for a controlled restart if approved.
6.  Verify CPU usage and application health afterward.

**Do not immediately use `kill -9`.** It prevents graceful cleanup and
should be a last resort.

------------------------------------------------------------------------

# 8. Sample completed use case -- Service management

## Ticket: Nginx service failed after configuration change

**Ticket ID:** LINUX-005

### Investigation

``` bash
systemctl status nginx --no-pager
journalctl -u nginx -n 100 --no-pager
```

Validate configuration using the service's supported test command:

``` bash
sudo nginx -t
```

### Response

1.  Read the exact error.
2.  Identify the changed configuration file.
3.  Compare with the last known-good version.
4.  Correct the syntax or restore the approved backup.
5.  Test configuration again.
6.  Reload or restart only after validation.
7.  Verify service status and HTTP health.

``` bash
sudo systemctl reload nginx
systemctl is-active nginx
curl -I http://localhost
```

------------------------------------------------------------------------

# 9. Sample completed use case -- Log management

## Ticket: Users report HTTP 500 errors

**Ticket ID:** LINUX-006

### Investigation

``` bash
date
journalctl --since "30 minutes ago" --no-pager
grep -i "error" /var/log/nginx/error.log | tail -50
tail -F /var/log/nginx/error.log
```

Search by request ID if the application logs one:

``` bash
grep -F "<REQUEST_ID>" /path/to/application.log
```

### Response

Correlate the timestamp, request ID, application logs, reverse-proxy
logs, and recent deployment changes. Redact passwords, tokens, session
IDs, and personal data before attaching logs to a ticket.

------------------------------------------------------------------------

# 10. Incident investigation sequence -- reusable checklist

Use this order when a Linux server issue is reported:

``` bash
# 1. Confirm server and time
date
hostname
uptime

# 2. Check CPU and memory
top
free -h
vmstat 1 5

# 3. Check disk and inodes
df -hT
df -i

# 4. Check processes
ps -eo pid,ppid,user,%cpu,%mem,stat,cmd --sort=-%cpu | head

# 5. Check network
ip addr
ip route
ss -tulnp

# 6. Check services
systemctl --failed
systemctl status <service-name> --no-pager

# 7. Check logs
journalctl -p err -n 100 --no-pager
journalctl -u <service-name> -n 100 --no-pager
```

This is a starting checklist, not a substitute for understanding the
incident. Choose commands based on the symptom and preserve evidence
before making changes.

------------------------------------------------------------------------

# 11. Weekly practical project plan

  -----------------------------------------------------------------------
  Week                    Focus                   Deliverable
  ----------------------- ----------------------- -----------------------
  1                       Files,                  Build a server
                          viewing/searching,      inventory and
                          system information      log-search notes.

  2                       Users, groups,          Create team accounts
                          permissions             and a least-privilege
                                                  shared directory in a
                                                  VM.

  3                       Processes, services,    Troubleshoot a
                          logs                    deliberately broken lab
                                                  service.

  4                       Networking              Diagnose DNS, route,
                                                  and port connectivity
                                                  failures.

  5                       Disk, storage,          Attach a second VM
                          filesystems             disk, partition,
                                                  format, mount, and
                                                  document rollback.

  6                       Packages, archives,     Install tools, package
                          backup                  logs, and test a
                                                  restore.

  7                       Scheduling, shell,      Automate a health-check
                          security                script and schedule it.

  8                       Performance, boot,      Complete incident
                          containers, shared      simulations and write
                          storage                 post-incident reports.
  -----------------------------------------------------------------------

## Completion tracker

For each sub-concept, mark these tasks:

-   [ ] Understand the concept
-   [ ] Practise every listed command
-   [ ] Complete one real-time use case
-   [ ] Verify the expected result
-   [ ] Troubleshoot one failure
-   [ ] Record evidence and lessons learned
-   [ ] Explain the concept in an interview

------------------------------------------------------------------------

# 12. Suggested GitHub README description

``` markdown
# Linux Administration – Real-Time Scenarios

A practical Linux administration repository focused on real-world operations,
DevOps workflows, incident investigation, troubleshooting, and interview preparation.

## Topics
- Files and directories
- File viewing and searching
- System information
- Users and groups
- Permissions and ownership
- Process management
- Networking
- Disk and storage management
- Archive and compression
- Package management
- Service management
- Log management
- Scheduling and automation
- Shell and environment
- Boot and kernel
- Linux security
- Backup and recovery
- Hardware and devices
- Performance and troubleshooting
- Virtualization and containers
- Filesystem internals
- Shared storage

## Learning method
Every topic includes concepts, commands, real-time scenarios, hands-on labs,
verification steps, troubleshooting, and interview questions.

## Lab safety
All destructive operations are practised only in disposable virtual machines.
Never run unreviewed commands on production systems.
```
