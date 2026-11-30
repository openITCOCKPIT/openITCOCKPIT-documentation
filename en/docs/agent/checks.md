# Checks

This page lists all checks of the openITCOCKPIT Monitoring Agent, on which operating systems they are available and what they do.

The agent wizard of openITCOCKPIT (`openITCOCKPIT Agent -> Agent Wizard`) only offers the services which the agent of the host actually reports. For example, the Proxmox VE services are only offered for Proxmox VE nodes and the GPU services only for hosts with a supported GPU.

!!! info "Thresholds and parameters"
    The parameters of a check (thresholds, filters, states, ...) are not described on this page, as they can change with new versions.
    Each check is implemented by a check command in openITCOCKPIT. Its description explains all parameters:
    open `Monitoring -> Objects -> Commands` and search for the name of the check command, e.g. `check_oitc_agent_cpu_total_percentage`.
    The service templates of the agent checks are named `OITC_AGENT_*`.

Legend: ✅ available, - not available

The services are listed with the names openITCOCKPIT uses when it creates them.

## System

| Service                | Windows | Linux | macOS | FreeBSD | AIX |
|------------------------|:-------:|:-----:|:-----:|:-------:|:---:|
| OITC_AGENT_ACTIVE      | ✅      | ✅    | ✅    | ✅      | ✅  |
| Uptime                 | ✅      | ✅    | ✅    | ✅      | ✅  |
| CPU usage percentage   | ✅      | ✅    | ✅    | ✅      | ✅  |
| CPU load               | -       | ✅    | ✅    | ✅      | ✅  |
| Memory usage percentage| ✅      | ✅    | ✅    | ✅      | ✅  |
| Swap usage percentage  | ✅      | ✅    | ✅    | ✅      | ✅  |
| System Time            | ✅      | ✅    | ✅    | ✅      | ✅  |
| System Updates         | ✅      | ✅    | ✅    | -       | -   |

**OITC_AGENT_ACTIVE** (`check_oitc_agent_active`)
: Pull Mode only: queries the agent and processes the check results of all other agent services of the host. The service is created automatically for each host which is monitored in Pull Mode, see [Determining the host status](hoststatus.md).

**Uptime** (`check_oitc_agent_system_uptime`)
: Uptime of the operating system, e.g. to detect an unexpected reboot.

**CPU usage percentage** (`check_oitc_agent_cpu_total_percentage`)
: CPU usage in percent, in total or per CPU core. On AIX, the usage is based on the PURR and is relative to the entitlement on shared processor partitions.

**CPU load** (`check_oitc_agent_system_load`)
: System load average of the last 1, 5 or 15 minutes.

**Memory usage percentage** (`check_oitc_agent_memory_usage`)
: Usage of the main memory. The file cache counts as available memory.

**Swap usage percentage** (`check_oitc_agent_swap_usage`)
: Usage of the swap space. On AIX, the sum of all paging spaces.

**System Time** (`check_oitc_agent_ntp`)
: Checks if the system clock is synchronized with a time source like NTP. If no time service is running, the agent measures the offset to the time server with SNTP.

**System Updates** (`check_oitc_check_updates`)
: Available operating system updates. If supported, security updates and optional updates are counted separately. See [Software Inventory](../monitoring/software-inventory.md).

## Disks and filesystems

| Service                    | Windows | Linux | macOS | FreeBSD | AIX |
|----------------------------|:-------:|:-----:|:-----:|:-------:|:---:|
| Disk Space Used            | ✅      | ✅    | ✅    | ✅      | ✅  |
| Disk Free Space            | ✅      | ✅    | ✅    | ✅      | ✅  |
| Inode usage                | -       | ✅    | ✅    | ✅      | ✅  |
| Read-only filesystems      | -       | ✅    | ✅    | ✅      | ✅  |
| Not responding filesystems | -       | ✅    | ✅    | ✅      | ✅  |
| Missing mounts             | -       | ✅    | -     | ✅      | ✅  |
| Disk Load                  | ✅      | ✅    | ✅    | ✅      | ✅  |
| SMART                      | ✅      | ✅    | ✅    | ✅      | -   |

**Disk Space Used** (`check_oitc_agent_disk_usage`) and **Disk Free Space** (`check_oitc_agent_disk_free`)
: Used or free space of a filesystem, in percent or as absolute value.

**Inode usage** (`check_oitc_agent_disk_inodes`)
: Usage of the inodes of a filesystem. A filesystem without free inodes can not store new files, even if space is available.

**Read-only filesystems** (`check_oitc_agent_mount_readonly`)
: Alerts on filesystems which are mounted read-only, e.g. after filesystem errors.

**Not responding filesystems** (`check_oitc_agent_mount_hanging`)
: Alerts on filesystems which do not respond within 5 seconds, e.g. a NFS or CIFS share of an unreachable server. Such a filesystem does not block the agent.

**Missing mounts** (`check_oitc_agent_missing_mounts`)
: Checks if all filesystems of the `/etc/fstab` (AIX: `/etc/filesystems`) are mounted, e.g. a NFS share after a reboot.

**Disk Load** (`check_oitc_agent_disk_io`)
: Read and write statistics of a disk. On AIX, the I/O history has to be enabled (`chdev -l sys0 -a iostat=true`).

**SMART** (`check_oitc_agent_smart`)
: SMART health of the disks: failed self-assessments, reallocated or pending sectors, temperature and the wear of SSDs. Requires `smartctl` of smartmontools 7.0 or newer.

## Network

| Service               | Windows | Linux | macOS | FreeBSD | AIX |
|-----------------------|:-------:|:-----:|:-----:|:-------:|:---:|
| Network Statistics    | ✅      | ✅    | ✅    | ✅      | ✅  |
| Network Device Status | ✅      | ✅    | ✅    | ✅      | ✅  |
| Network port          | ✅      | ✅    | ✅    | ✅      | ✅  |
| Unexpected ports      | ✅      | ✅    | ✅    | ✅      | ✅  |
| TCP connection states | ✅      | ✅    | ✅    | ✅      | ✅  |
| Ephemeral ports       | ✅      | ✅    | ✅    | ✅      | ✅  |
| TCP errors            | -       | ✅    | -     | -       | -   |

**Network Statistics** (`check_oitc_agent_net_io`)
: Traffic, errors and dropped packets of a network interface.

**Network Device Status** (`check_oitc_agent_net_stats`)
: Alerts if the link of a network interface is down.

**Network port** (`check_oitc_agent_network_port`)
: Checks that a service listens on a port of the host, optionally by a given process. Like `check_tcp`, but without network access from the openITCOCKPIT server. On AIX, the processes of the ports are not reported.

**Unexpected ports** (`check_oitc_agent_unexpected_ports`)
: Alerts on listening ports which are not allowed, e.g. a new service or a forgotten debug port.

**TCP connection states** (`check_oitc_agent_tcp_states`)
: Number of TCP connections per state, e.g. many connections in `CLOSE_WAIT` (an application does not close its connections) or `SYN_RECV`.

**Ephemeral ports** (`check_oitc_agent_ephemeral_ports`)
: Usage of the local port range for outgoing TCP connections. If the range is exhausted, new connections fail.

**TCP errors** (`check_oitc_agent_tcp_errors`)
: Dropped connection attempts, TCP retransmits and UDP buffer errors.

## Processes and services

| Service                       | Windows | Linux | macOS | FreeBSD | AIX |
|-------------------------------|:-------:|:-----:|:-----:|:-------:|:---:|
| Check Process                 | ✅      | ✅    | ✅    | ✅      | ✅  |
| Zombie processes              | -       | ✅    | ✅    | ✅      | ✅  |
| Check windows service running | ✅      | -     | -     | -       | -   |
| Automatic services            | ✅      | -     | -     | -       | -   |
| Check systemd service running | -       | ✅    | -     | -       | -   |
| Failed systemd units          | -       | ✅    | -     | -       | -   |
| Check launchd service running | -       | -     | ✅    | -       | -   |
| SRC subsystem                 | -       | -     | -     | -       | ✅  |

**Check Process** (`check_oitc_agent_process`)
: Number, CPU and memory usage of the processes which match a name or command line.

**Zombie processes** (`check_oitc_agent_zombie_processes`)
: Number of zombie (defunct) processes, grouped by their parent process.

**Check windows service running** (`check_oitc_agent_windows_service_running`)
: Checks if a Windows service is running.

**Automatic services** (`check_oitc_agent_windows_automatic_services`)
: Alerts on Windows services with the start type Automatic which are not running.

**Check systemd service running** (`check_oitc_agent_systemd_service_running`)
: State of a systemd unit.

**Failed systemd units** (`check_oitc_agent_systemd_failed_units`)
: All systemd units in the state failed, like `systemctl --failed`.

**Check launchd service running** (`check_oitc_agent_launchd_service_running`)
: State of a launchd service.

**SRC subsystem** (`check_oitc_agent_src_service`)
: State of a subsystem of the System Resource Controller (`lssrc -a`).

## Logfiles, files, certificates and web services

These checks are defined in their own configuration files of the agent. The definitions can also be deployed with [drop-in directories](drop-in-directories.md).

| Service             | Windows | Linux | macOS | FreeBSD | AIX | Definition         |
|---------------------|:-------:|:-----:|:-----:|:-------:|:---:|--------------------|
| Custom check        | ✅      | ✅    | ✅    | ✅      | ✅  | `customchecks.ini` |
| Logfile             | ✅      | ✅    | ✅    | ✅      | ✅  | `logfiles.ini`     |
| Certificate         | ✅      | ✅    | ✅    | ✅      | ✅  | `certificates.ini` |
| File                | ✅      | ✅    | ✅    | ✅      | ✅  | `files.ini`        |
| Directory           | ✅      | ✅    | ✅    | ✅      | ✅  | `files.ini`        |
| HTTP                | ✅      | ✅    | ✅    | ✅      | ✅  | `http.ini`         |
| Performance counter | ✅      | -     | -     | -       | -   | `perfcounters.ini` |

**Custom check** (`check_oitc_agent_customcheck`)
: Runs a monitoring plugin (Nagios, Naemon, Icinga, ...) or an own script on the host, as replacement of `check_by_ssh` or `check_nrpe`. See [Define custom checks](define-customchecks.md).

**Logfile** (`check_oitc_agent_logfile`)
: Counts the lines of a log file which match a regular expression within a time window. On Linux, the journal can be read as well, on macOS the unified log.

**Certificate** (`check_oitc_agent_certificate`)
: Expiry, trust and weak cryptography of a certificate file or a TLS endpoint. On Windows, also certificates of the certificate store.

**File** (`check_oitc_agent_file`)
: Age and size of the newest matching file, e.g. to monitor that a backup was created.

**Directory** (`check_oitc_agent_directory`)
: Number of files, age of the newest and oldest file and the total size of a directory, e.g. a spool directory.

**HTTP** (`check_oitc_agent_http`)
: Status code, content and response time of an HTTP(S) endpoint. The agent can reach internal services, which are not reachable by the openITCOCKPIT server.

**Performance counter** (`check_oitc_agent_windows_perfcounter`)
: Value of a Windows performance counter.

## Windows

| Service                         | Windows |
|---------------------------------|:-------:|
| Check windows event log entries | ✅      |
| Scheduled task                  | ✅      |

**Check windows event log entries** (`check_oitc_agent_windows_eventlog`)
: Entries of a Windows event log (e.g. System or Application), filtered by level, event ID, source and message.

**Scheduled task** (`check_oitc_agent_windows_scheduled_task`)
: Last run and result of Windows scheduled tasks.

## Hardware

| Service            | Windows | Linux | macOS | FreeBSD | AIX |
|--------------------|:-------:|:-----:|:-----:|:-------:|:---:|
| Temperature Sensor | -       | ✅    | ✅    | -       | -   |
| Battery Level      | -       | ✅    | ✅    | -       | -   |
| IPMI health        | ✅      | ✅    | -     | -       | -   |
| IPMI sensors       | ✅      | ✅    | -     | -       | -   |
| IPMI event log     | ✅      | ✅    | -     | -       | -   |
| Redfish health     | ✅      | ✅    | ✅    | ✅      | ✅  |
| Redfish sensors    | ✅      | ✅    | ✅    | ✅      | ✅  |
| Redfish power      | ✅      | ✅    | ✅    | ✅      | ✅  |
| Redfish storage    | ✅      | ✅    | ✅    | ✅      | ✅  |
| Redfish event log  | ✅      | ✅    | ✅    | ✅      | ✅  |
| GPU health         | ✅      | ✅    | -     | -       | -   |
| GPU usage          | ✅      | ✅    | -     | -       | -   |

**Temperature Sensor** (`check_oitc_agent_temperature`)
: Temperature of a hardware sensor, e.g. of the CPU.

**Battery Level** (`check_oitc_agent_battery`)
: Capacity of the battery in percent.

**IPMI health** (`check_oitc_agent_ipmi_health`), **IPMI sensors** (`check_oitc_agent_ipmi_sensors`) and **IPMI event log** (`check_oitc_agent_ipmi_sel`)
: Health, sensors (temperatures, fans, voltages, power, ...) and the system event log (SEL) of the local BMC of the server. No `ipmitool` is required. On Linux, the agent requires `/dev/ipmi0` and has to run as root, on Windows the IPMI driver.

**Redfish health**, **Redfish sensors**, **Redfish power**, **Redfish storage** and **Redfish event log** (`check_oitc_agent_redfish_*`)
: Hardware of servers (Dell iDRAC, HPE iLO, Lenovo XClarity, Supermicro, ...) through the Redfish API of their BMCs: health, temperatures and fans, power supplies, storage and the event log. The BMCs are defined in the `redfish.ini`, so a single agent in the management network can monitor many servers.

**GPU health** (`check_oitc_agent_gpu_health`)
: Health of all GPUs: ECC errors, row remapping, required GPU resets, GPUs which have fallen off the bus, throttling and errors of the GPU drivers. NVIDIA GPUs are read with `nvidia-smi` (Linux and Windows), AMD and Intel GPUs on Linux and the GPUs of all vendors on Windows.

**GPU usage** (`check_oitc_agent_gpu_usage`)
: Utilization, memory, temperature, power and fan of a GPU.

## Security

| Service                     | Windows | Linux | macOS | FreeBSD | AIX |
|-----------------------------|:-------:|:-----:|:-----:|:-------:|:---:|
| Firewall                    | ✅      | ✅    | ✅    | -       | -   |
| SELinux                     | -       | ✅    | -     | -       | -   |
| AppArmor                    | -       | ✅    | -     | -       | -   |
| Microsoft Defender          | ✅      | -     | -     | -       | -   |
| BitLocker                   | ✅      | -     | -     | -       | -   |
| FileVault                   | -       | -     | ✅    | -       | -   |
| System Integrity Protection | -       | -     | ✅    | -       | -   |

**Firewall** (`check_oitc_agent_firewall`)
: Checks if the firewall is enabled. On Linux, the firewall is active if nftables or iptables contain rules for incoming connections (e.g. firewalld, ufw or the Proxmox VE firewall).

**SELinux** (`check_oitc_agent_selinux`) and **AppArmor** (`check_oitc_agent_apparmor`)
: Mode of SELinux, state of AppArmor and its profiles.

**Microsoft Defender** (`check_oitc_agent_windows_defender`)
: Antivirus, real-time protection and the age of the signatures.

**BitLocker** (`check_oitc_agent_bitlocker`)
: Encryption and protection of the drives. The agent has to run as service.

**FileVault** (`check_oitc_agent_filevault`) and **System Integrity Protection** (`check_oitc_agent_system_integrity_protection`)
: Disk encryption and System Integrity Protection (SIP) of macOS.

## Containers and virtualization

| Service                          | Windows | Linux | macOS | FreeBSD      | AIX |
|----------------------------------|:-------:|:-----:|:-----:|:------------:|:---:|
| Docker Container Running         | ✅      | ✅    | ✅    | ✅ untested  | -   |
| Docker Container CPU Percentage  | ✅      | ✅    | ✅    | ✅ untested  | -   |
| Docker Container Memory Usage    | ✅      | ✅    | ✅    | ✅ untested  | -   |
| Docker container health          | ✅      | ✅    | ✅    | ✅ untested  | -   |
| Proxmox cluster                  | -       | ✅    | -     | -            | -   |
| Proxmox storages                 | -       | ✅    | -     | -            | -   |
| Proxmox guest                    | -       | ✅    | -     | -            | -   |
| Proxmox backups                  | -       | ✅    | -     | -            | -   |
| Proxmox replication              | -       | ✅    | -     | -            | -   |
| Check VM state via libvirt       | -       | ✅    | -     | -            | -   |

**Docker Container Running**, **Docker Container CPU Percentage** and **Docker Container Memory Usage** (`check_oitc_agent_docker_running`, `check_oitc_agent_docker_cpu`, `check_oitc_agent_docker_memory`)
: State, CPU and memory usage of a Docker container.

**Docker container health** (`check_oitc_agent_docker_container_health`)
: Healthcheck state, restart loops and OOM kills of a Docker container.

**Proxmox cluster**, **Proxmox storages**, **Proxmox guest**, **Proxmox backups** and **Proxmox replication** (`check_oitc_agent_proxmox_*`)
: Quorum, nodes and HA resources of the cluster, the storages of the node, the state of a virtual machine or container, the backups (vzdump) and the storage replication jobs. Only on Proxmox VE nodes.

**Check VM state via libvirt** (`check_oitc_agent_libvirt`)
: State, CPU and memory usage of a virtual machine of libvirt. Requires an agent which was [built with libvirt support](build-binary.md#enable-libvirt-support-linux-only).

## Storage

| Service       | Windows | Linux | macOS | FreeBSD | AIX |
|---------------|:-------:|:-----:|:-----:|:-------:|:---:|
| ZFS pools     | -       | ✅    | -     | ✅      | -   |
| ZFS ARC       | -       | ✅    | -     | ✅      | -   |
| Ceph health   | -       | ✅    | -     | -       | -   |
| Ceph OSDs     | -       | ✅    | -     | -       | -   |
| Ceph usage    | -       | ✅    | -     | -       | -   |
| LVM thin pool | -       | ✅    | -     | -       | -   |
| Volume group  | -       | -     | -     | -       | ✅  |
| Multipath     | -       | -     | -     | -       | ✅  |
| Paging spaces | -       | -     | -     | -       | ✅  |

**ZFS pools** (`check_oitc_agent_zfs_pool`) and **ZFS ARC** (`check_oitc_agent_zfs_arc`)
: Health, capacity and the last scrub of ZFS pools, size and hit ratio of the ARC.

**Ceph health**, **Ceph OSDs** and **Ceph usage** (`check_oitc_agent_ceph_*`)
: Health of a Ceph cluster, OSDs and placement groups, raw usage of the cluster or usage of a pool, e.g. on Proxmox VE nodes with Ceph.

**LVM thin pool** (`check_oitc_agent_lvm_thin`)
: Usage of the data and metadata of LVM thin pools, e.g. `local-lvm` of Proxmox VE. A full thin pool corrupts the filesystems of its volumes.

**Volume group** (`check_oitc_agent_volume_groups`)
: Volume groups of AIX with their logical and physical volumes: stale partitions, missing physical volumes and the usage of the physical partitions.

**Multipath** (`check_oitc_agent_multipath`)
: MPIO paths of the disks of AIX (`lspath`).

**Paging spaces** (`check_oitc_agent_paging_spaces`)
: Usage and state of each paging space of AIX.

## Mail queues

| Service        | Windows | Linux | macOS | FreeBSD | AIX |
|----------------|:-------:|:-----:|:-----:|:-------:|:---:|
| Postfix queue  | -       | ✅    | -     | ✅      | ✅  |
| Exim queue     | -       | ✅    | -     | ✅      | -   |
| Sendmail queue | -       | -     | -     | -       | ✅  |

**Postfix queue** (`check_oitc_agent_postfix_queue`)
: Number and age of the messages in the Postfix queues (Postfix 3.1 or newer). A stopped Postfix is critical.

**Exim queue** (`check_oitc_agent_exim_queue`)
: Number and age of the messages in the Exim queue, including frozen messages.

**Sendmail queue** (`check_oitc_agent_sendmail_queue`)
: Number and age of the messages in the sendmail queue, including deferred messages. Requires root.

## Linux system health

| Service                    | Linux |
|----------------------------|:-----:|
| Software RAID              | ✅    |
| OOM kills                  | ✅    |
| File descriptors           | ✅    |
| Conntrack table            | ✅    |
| Pressure stall information | ✅    |
| Network bond               | ✅    |
| Filesystem errors          | ✅    |
| Memory errors (ECC)        | ✅    |

**Software RAID** (`check_oitc_agent_mdraid`)
: Linux software RAID arrays (`/proc/mdstat`): failed or missing disks, rebuilds and resyncs.

**OOM kills** (`check_oitc_agent_oom_kill`)
: Processes killed by the out of memory killer.

**File descriptors** (`check_oitc_agent_file_descriptors`)
: System wide usage of file descriptors.

**Conntrack table** (`check_oitc_agent_conntrack`)
: Usage of the netfilter connection tracking table. A full table drops new connections.

**Pressure stall information** (`check_oitc_agent_pressure`)
: Percentage of time in which tasks were stalled waiting for CPU, memory or I/O (Linux 4.20 or newer).

**Network bond** (`check_oitc_agent_bonding`)
: Linux network bonds: failed links and slaves which are not part of the active LACP aggregator.

**Filesystem errors** (`check_oitc_agent_filesystem_errors`)
: Error counters of ext4 and btrfs filesystems, often the first sign of a failing disk.

**Memory errors (ECC)** (`check_oitc_agent_edac`)
: Corrected and uncorrected errors of ECC memory reported by the EDAC driver.

## AIX

| Service              | AIX |
|----------------------|:---:|
| LPAR processor usage | ✅  |
| AIX error log        | ✅  |
| Network adapter      | ✅  |
| PowerHA cluster      | ✅  |

The AIX checks for SRC subsystems, volume groups, multipath, paging spaces and the sendmail queue are listed in the sections above.

**LPAR processor usage** (`check_oitc_agent_lpar`)
: Processor usage of a logical partition with shared processors: consumed physical processors (physc), entitlement consumption and the usage of the capacity the partition can use at most.

**AIX error log** (`check_oitc_agent_errpt`)
: Entries of the AIX error log (`errpt`) within a time window.

**Network adapter** (`check_oitc_agent_network_adapters`)
: Ethernet adapters including EtherChannel, IEEE 802.3ad and Network Interface Backup: link state, virtual LAN state and which adapter of a channel is active.

**PowerHA cluster** (`check_oitc_agent_powerha`)
: PowerHA SystemMirror from the view of the node: cluster services, resource groups, applications, Cluster-Aware AIX and the repository disks. Requires root.
