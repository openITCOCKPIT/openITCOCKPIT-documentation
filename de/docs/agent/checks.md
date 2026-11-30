# Checks

Diese Seite listet alle Checks des openITCOCKPIT Monitoring Agenten auf, auf welchen Betriebssystemen sie verfügbar sind und was sie prüfen.

Der Agent Wizard von openITCOCKPIT (`openITCOCKPIT Agent -> Agent Wizard`) bietet nur die Services an, die der Agent des Hosts auch tatsächlich liefert. Die Proxmox-VE-Services werden zum Beispiel nur für Proxmox-VE-Nodes angeboten und die GPU-Services nur für Hosts mit einer unterstützten GPU.

!!! info "Schwellwerte und Parameter"
    Die Parameter eines Checks (Schwellwerte, Filter, Status, ...) sind auf dieser Seite nicht beschrieben, da sie sich mit neuen Versionen ändern können.
    Jeder Check wird in openITCOCKPIT durch ein Check-Kommando umgesetzt. Dessen Beschreibung erklärt alle Parameter:
    Öffnen Sie `Monitoring -> Objekte -> Kommandos` und suchen Sie nach dem Namen des Check-Kommandos, z. B. `check_oitc_agent_cpu_total_percentage`.
    Die Service-Vorlagen der Agent-Checks heißen `OITC_AGENT_*`.

Legende: ✅ verfügbar, - nicht verfügbar

Die Namen der Services entsprechen den Namen, die openITCOCKPIT beim Anlegen der Services verwendet.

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
: Nur im Pull-Modus: fragt den Agenten ab und verarbeitet die Check-Ergebnisse aller anderen Agent-Services des Hosts. Der Service wird für jeden Host, der im Pull-Modus überwacht wird, automatisch angelegt, siehe [Bestimmung des Hoststatus](hoststatus.md).

**Uptime** (`check_oitc_agent_system_uptime`)
: Laufzeit des Betriebssystems, z. B. um einen unerwarteten Neustart zu erkennen.

**CPU usage percentage** (`check_oitc_agent_cpu_total_percentage`)
: CPU-Auslastung in Prozent, gesamt oder pro CPU-Kern. Unter AIX basiert die Auslastung auf dem PURR und bezieht sich bei Shared-Processor-Partitionen auf das Entitlement.

**CPU load** (`check_oitc_agent_system_load`)
: Durchschnittliche Systemlast der letzten 1, 5 oder 15 Minuten.

**Memory usage percentage** (`check_oitc_agent_memory_usage`)
: Auslastung des Arbeitsspeichers. Der Datei-Cache zählt als verfügbarer Speicher.

**Swap usage percentage** (`check_oitc_agent_swap_usage`)
: Auslastung des Swap-Speichers. Unter AIX die Summe aller Paging Spaces.

**System Time** (`check_oitc_agent_ntp`)
: Prüft, ob die Systemzeit mit einer Zeitquelle wie NTP synchronisiert ist. Läuft kein Zeitdienst, misst der Agent die Abweichung zum Zeitserver per SNTP.

**System Updates** (`check_oitc_check_updates`)
: Verfügbare Updates des Betriebssystems. Wenn unterstützt, werden Sicherheitsupdates und optionale Updates getrennt gezählt. Siehe [Software Inventar](../monitoring/software-inventory.md).

## Festplatten und Dateisysteme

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

**Disk Space Used** (`check_oitc_agent_disk_usage`) und **Disk Free Space** (`check_oitc_agent_disk_free`)
: Belegter oder freier Speicherplatz eines Dateisystems, in Prozent oder als absoluter Wert.

**Inode usage** (`check_oitc_agent_disk_inodes`)
: Belegung der Inodes eines Dateisystems. Ein Dateisystem ohne freie Inodes kann keine neuen Dateien speichern, auch wenn noch Platz frei ist.

**Read-only filesystems** (`check_oitc_agent_mount_readonly`)
: Alarmiert bei Dateisystemen, die nur lesbar eingehängt sind, z. B. nach Dateisystemfehlern.

**Not responding filesystems** (`check_oitc_agent_mount_hanging`)
: Alarmiert bei Dateisystemen, die nicht innerhalb von 5 Sekunden antworten, z. B. eine NFS- oder CIFS-Freigabe eines nicht erreichbaren Servers. Ein solches Dateisystem blockiert den Agenten nicht.

**Missing mounts** (`check_oitc_agent_missing_mounts`)
: Prüft, ob alle Dateisysteme der `/etc/fstab` (AIX: `/etc/filesystems`) eingehängt sind, z. B. eine NFS-Freigabe nach einem Neustart.

**Disk Load** (`check_oitc_agent_disk_io`)
: Lese- und Schreibstatistiken einer Festplatte. Unter AIX muss die I/O-Historie aktiviert sein (`chdev -l sys0 -a iostat=true`).

**SMART** (`check_oitc_agent_smart`)
: SMART-Zustand der Festplatten: fehlgeschlagene Selbsttests, neu zugewiesene oder ausstehende Sektoren, Temperatur und Verschleiß von SSDs. Benötigt `smartctl` aus smartmontools 7.0 oder neuer.

## Netzwerk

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
: Datenverkehr, Fehler und verworfene Pakete einer Netzwerkschnittstelle.

**Network Device Status** (`check_oitc_agent_net_stats`)
: Alarmiert, wenn der Link einer Netzwerkschnittstelle down ist.

**Network port** (`check_oitc_agent_network_port`)
: Prüft, ob ein Dienst auf einem Port des Hosts lauscht, optional durch einen bestimmten Prozess. Wie `check_tcp`, aber ohne Netzwerkzugriff vom openITCOCKPIT-Server. Unter AIX werden die Prozesse der Ports nicht gemeldet.

**Unexpected ports** (`check_oitc_agent_unexpected_ports`)
: Alarmiert bei lauschenden Ports, die nicht erlaubt sind, z. B. ein neuer Dienst oder ein vergessener Debug-Port.

**TCP connection states** (`check_oitc_agent_tcp_states`)
: Anzahl der TCP-Verbindungen pro Status, z. B. viele Verbindungen in `CLOSE_WAIT` (eine Anwendung schließt ihre Verbindungen nicht) oder `SYN_RECV`.

**Ephemeral ports** (`check_oitc_agent_ephemeral_ports`)
: Belegung des lokalen Portbereichs für ausgehende TCP-Verbindungen. Ist der Bereich erschöpft, schlagen neue Verbindungen fehl.

**TCP errors** (`check_oitc_agent_tcp_errors`)
: Verworfene Verbindungsversuche, TCP-Retransmits und UDP-Pufferfehler.

## Prozesse und Dienste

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
: Anzahl, CPU- und Speicherauslastung der Prozesse, die auf einen Namen oder eine Kommandozeile passen.

**Zombie processes** (`check_oitc_agent_zombie_processes`)
: Anzahl der Zombie-Prozesse (defunct), gruppiert nach ihrem Elternprozess.

**Check windows service running** (`check_oitc_agent_windows_service_running`)
: Prüft, ob ein Windows-Dienst läuft.

**Automatic services** (`check_oitc_agent_windows_automatic_services`)
: Alarmiert bei Windows-Diensten mit dem Starttyp Automatisch, die nicht laufen.

**Check systemd service running** (`check_oitc_agent_systemd_service_running`)
: Status einer systemd-Unit.

**Failed systemd units** (`check_oitc_agent_systemd_failed_units`)
: Alle systemd-Units im Status failed, wie `systemctl --failed`.

**Check launchd service running** (`check_oitc_agent_launchd_service_running`)
: Status eines launchd-Dienstes.

**SRC subsystem** (`check_oitc_agent_src_service`)
: Status eines Subsystems des System Resource Controllers (`lssrc -a`).

## Logdateien, Dateien, Zertifikate und Webdienste

Diese Checks werden in eigenen Konfigurationsdateien des Agenten definiert. Die Definitionen können auch über [Drop-in-Verzeichnisse](drop-in-directories.md) verteilt werden.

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
: Führt ein Monitoring-Plugin (Nagios, Naemon, Icinga, ...) oder ein eigenes Skript auf dem Host aus, als Ersatz für `check_by_ssh` oder `check_nrpe`. Siehe [Benutzerdefinierte Checks definieren](define-customchecks.md).

**Logfile** (`check_oitc_agent_logfile`)
: Zählt die Zeilen einer Logdatei, die innerhalb eines Zeitfensters auf einen regulären Ausdruck passen. Unter Linux kann auch das Journal gelesen werden, unter macOS das Unified Log.

**Certificate** (`check_oitc_agent_certificate`)
: Ablauf, Vertrauen und schwache Kryptografie einer Zertifikatsdatei oder eines TLS-Endpunkts. Unter Windows auch Zertifikate des Zertifikatspeichers.

**File** (`check_oitc_agent_file`)
: Alter und Größe der neuesten passenden Datei, z. B. um zu überwachen, dass ein Backup erstellt wurde.

**Directory** (`check_oitc_agent_directory`)
: Anzahl der Dateien, Alter der neuesten und ältesten Datei und Gesamtgröße eines Verzeichnisses, z. B. eines Spool-Verzeichnisses.

**HTTP** (`check_oitc_agent_http`)
: Statuscode, Inhalt und Antwortzeit eines HTTP(S)-Endpunkts. Der Agent erreicht auch interne Dienste, die der openITCOCKPIT-Server nicht erreichen kann.

**Performance counter** (`check_oitc_agent_windows_perfcounter`)
: Wert eines Windows-Leistungsindikators.

## Windows

| Service                         | Windows |
|---------------------------------|:-------:|
| Check windows event log entries | ✅      |
| Scheduled task                  | ✅      |

**Check windows event log entries** (`check_oitc_agent_windows_eventlog`)
: Einträge eines Windows-Ereignisprotokolls (z. B. System oder Application), gefiltert nach Ebene, Ereignis-ID, Quelle und Meldung.

**Scheduled task** (`check_oitc_agent_windows_scheduled_task`)
: Letzte Ausführung und Ergebnis von geplanten Aufgaben unter Windows.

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
: Temperatur eines Hardware-Sensors, z. B. der CPU.

**Battery Level** (`check_oitc_agent_battery`)
: Kapazität des Akkus in Prozent.

**IPMI health** (`check_oitc_agent_ipmi_health`), **IPMI sensors** (`check_oitc_agent_ipmi_sensors`) und **IPMI event log** (`check_oitc_agent_ipmi_sel`)
: Zustand, Sensoren (Temperaturen, Lüfter, Spannungen, Leistung, ...) und das System Event Log (SEL) des lokalen BMC des Servers. `ipmitool` wird nicht benötigt. Unter Linux benötigt der Agent `/dev/ipmi0` und muss als root laufen, unter Windows den IPMI-Treiber.

**Redfish health**, **Redfish sensors**, **Redfish power**, **Redfish storage** und **Redfish event log** (`check_oitc_agent_redfish_*`)
: Hardware von Servern (Dell iDRAC, HPE iLO, Lenovo XClarity, Supermicro, ...) über die Redfish-API ihrer BMCs: Zustand, Temperaturen und Lüfter, Netzteile, Storage und das Ereignisprotokoll. Die BMCs werden in der `redfish.ini` definiert, so kann ein einzelner Agent im Management-Netz viele Server überwachen.

**GPU health** (`check_oitc_agent_gpu_health`)
: Zustand aller GPUs: ECC-Fehler, Row Remapping, erforderliche GPU-Resets, GPUs, die vom Bus gefallen sind, Drosselung und Fehler der GPU-Treiber. NVIDIA-GPUs werden mit `nvidia-smi` gelesen (Linux und Windows), AMD- und Intel-GPUs unter Linux und die GPUs aller Hersteller unter Windows.

**GPU usage** (`check_oitc_agent_gpu_usage`)
: Auslastung, Speicher, Temperatur, Leistungsaufnahme und Lüfter einer GPU.

## Sicherheit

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
: Prüft, ob die Firewall aktiviert ist. Unter Linux gilt die Firewall als aktiv, wenn nftables oder iptables Regeln für eingehende Verbindungen enthalten (z. B. firewalld, ufw oder die Firewall von Proxmox VE).

**SELinux** (`check_oitc_agent_selinux`) und **AppArmor** (`check_oitc_agent_apparmor`)
: Modus von SELinux, Status von AppArmor und seinen Profilen.

**Microsoft Defender** (`check_oitc_agent_windows_defender`)
: Virenschutz, Echtzeitschutz und das Alter der Signaturen.

**BitLocker** (`check_oitc_agent_bitlocker`)
: Verschlüsselung und Schutz der Laufwerke. Der Agent muss als Dienst laufen.

**FileVault** (`check_oitc_agent_filevault`) und **System Integrity Protection** (`check_oitc_agent_system_integrity_protection`)
: Festplattenverschlüsselung und System Integrity Protection (SIP) von macOS.

## Container und Virtualisierung

| Service                          | Windows | Linux | macOS | FreeBSD         | AIX |
|----------------------------------|:-------:|:-----:|:-----:|:---------------:|:---:|
| Docker Container Running         | ✅      | ✅    | ✅    | ✅ ungetestet   | -   |
| Docker Container CPU Percentage  | ✅      | ✅    | ✅    | ✅ ungetestet   | -   |
| Docker Container Memory Usage    | ✅      | ✅    | ✅    | ✅ ungetestet   | -   |
| Docker container health          | ✅      | ✅    | ✅    | ✅ ungetestet   | -   |
| Proxmox cluster                  | -       | ✅    | -     | -               | -   |
| Proxmox storages                 | -       | ✅    | -     | -               | -   |
| Proxmox guest                    | -       | ✅    | -     | -               | -   |
| Proxmox backups                  | -       | ✅    | -     | -               | -   |
| Proxmox replication              | -       | ✅    | -     | -               | -   |
| Check VM state via libvirt       | -       | ✅    | -     | -               | -   |

**Docker Container Running**, **Docker Container CPU Percentage** und **Docker Container Memory Usage** (`check_oitc_agent_docker_running`, `check_oitc_agent_docker_cpu`, `check_oitc_agent_docker_memory`)
: Status, CPU- und Speicherauslastung eines Docker-Containers.

**Docker container health** (`check_oitc_agent_docker_container_health`)
: Healthcheck-Status, Neustart-Schleifen und OOM-Kills eines Docker-Containers.

**Proxmox cluster**, **Proxmox storages**, **Proxmox guest**, **Proxmox backups** und **Proxmox replication** (`check_oitc_agent_proxmox_*`)
: Quorum, Nodes und HA-Ressourcen des Clusters, die Storages des Nodes, der Status einer virtuellen Maschine oder eines Containers, die Backups (vzdump) und die Storage-Replikation. Nur auf Proxmox-VE-Nodes.

**Check VM state via libvirt** (`check_oitc_agent_libvirt`)
: Status, CPU- und Speicherauslastung einer virtuellen Maschine von libvirt. Benötigt einen Agenten, der [mit libvirt-Unterstützung gebaut](build-binary.md#libvirt-unterstutzung-aktivieren-nur-linux) wurde.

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

**ZFS pools** (`check_oitc_agent_zfs_pool`) und **ZFS ARC** (`check_oitc_agent_zfs_arc`)
: Zustand, Kapazität und letzter Scrub von ZFS-Pools, Größe und Trefferquote des ARC.

**Ceph health**, **Ceph OSDs** und **Ceph usage** (`check_oitc_agent_ceph_*`)
: Zustand eines Ceph-Clusters, OSDs und Placement Groups, Rohbelegung des Clusters oder Belegung eines Pools, z. B. auf Proxmox-VE-Nodes mit Ceph.

**LVM thin pool** (`check_oitc_agent_lvm_thin`)
: Belegung der Daten und Metadaten von LVM Thin Pools, z. B. `local-lvm` von Proxmox VE. Ein voller Thin Pool beschädigt die Dateisysteme seiner Volumes.

**Volume group** (`check_oitc_agent_volume_groups`)
: Volume Groups von AIX mit ihren logischen und physischen Volumes: veraltete (stale) Partitionen, fehlende physische Volumes und die Belegung der physischen Partitionen.

**Multipath** (`check_oitc_agent_multipath`)
: MPIO-Pfade der Festplatten von AIX (`lspath`).

**Paging spaces** (`check_oitc_agent_paging_spaces`)
: Belegung und Status jedes Paging Space von AIX.

## Mail-Warteschlangen

| Service        | Windows | Linux | macOS | FreeBSD | AIX |
|----------------|:-------:|:-----:|:-----:|:-------:|:---:|
| Postfix queue  | -       | ✅    | -     | ✅      | ✅  |
| Exim queue     | -       | ✅    | -     | ✅      | -   |
| Sendmail queue | -       | -     | -     | -       | ✅  |

**Postfix queue** (`check_oitc_agent_postfix_queue`)
: Anzahl und Alter der Nachrichten in den Warteschlangen von Postfix (Postfix 3.1 oder neuer). Ein gestopptes Postfix ist kritisch.

**Exim queue** (`check_oitc_agent_exim_queue`)
: Anzahl und Alter der Nachrichten in der Warteschlange von Exim, einschließlich eingefrorener Nachrichten.

**Sendmail queue** (`check_oitc_agent_sendmail_queue`)
: Anzahl und Alter der Nachrichten in der Warteschlange von sendmail, einschließlich zurückgestellter Nachrichten. Benötigt root.

## Linux-Systemzustand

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
: Software-RAID-Verbünde von Linux (`/proc/mdstat`): ausgefallene oder fehlende Festplatten, Rebuilds und Resyncs.

**OOM kills** (`check_oitc_agent_oom_kill`)
: Prozesse, die vom Out-of-Memory-Killer beendet wurden.

**File descriptors** (`check_oitc_agent_file_descriptors`)
: Systemweite Belegung der File-Deskriptoren.

**Conntrack table** (`check_oitc_agent_conntrack`)
: Belegung der Connection-Tracking-Tabelle von netfilter. Eine volle Tabelle verwirft neue Verbindungen.

**Pressure stall information** (`check_oitc_agent_pressure`)
: Anteil der Zeit, in der Prozesse auf CPU, Speicher oder I/O warten mussten (Linux 4.20 oder neuer).

**Network bond** (`check_oitc_agent_bonding`)
: Netzwerk-Bonds von Linux: ausgefallene Links und Slaves, die nicht Teil des aktiven LACP-Aggregators sind.

**Filesystem errors** (`check_oitc_agent_filesystem_errors`)
: Fehlerzähler von ext4- und btrfs-Dateisystemen, oft das erste Anzeichen einer ausfallenden Festplatte.

**Memory errors (ECC)** (`check_oitc_agent_edac`)
: Korrigierte und nicht korrigierte Fehler von ECC-Speicher, die der EDAC-Treiber meldet.

## AIX

| Service              | AIX |
|----------------------|:---:|
| LPAR processor usage | ✅  |
| AIX error log        | ✅  |
| Network adapter      | ✅  |
| PowerHA cluster      | ✅  |

Die AIX-Checks für SRC-Subsysteme, Volume Groups, Multipath, Paging Spaces und die sendmail-Warteschlange sind in den Abschnitten oben aufgeführt.

**LPAR processor usage** (`check_oitc_agent_lpar`)
: Prozessorauslastung einer logischen Partition mit Shared Processors: verbrauchte physische Prozessoren (physc), Auslastung des Entitlements und Auslastung der Kapazität, die die Partition maximal nutzen kann.

**AIX error log** (`check_oitc_agent_errpt`)
: Einträge des AIX Error Logs (`errpt`) innerhalb eines Zeitfensters.

**Network adapter** (`check_oitc_agent_network_adapters`)
: Ethernet-Adapter einschließlich EtherChannel, IEEE 802.3ad und Network Interface Backup: Link-Status, Status virtueller LANs und welcher Adapter eines Channels aktiv ist.

**PowerHA cluster** (`check_oitc_agent_powerha`)
: PowerHA SystemMirror aus Sicht des Nodes: Cluster-Dienste, Ressourcengruppen, Anwendungen, Cluster-Aware AIX und die Repository-Disks. Benötigt root.
