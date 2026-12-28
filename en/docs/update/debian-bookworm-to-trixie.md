# Update Debian Bookworm (12) to Debian Trixie (13)

!!! danger "Backup"
    Before you begin, make sure you have created a **working backup** of your system!
    On virtual machines, create a snapshot as well, so the complete upgrade can be rolled back.

Run all commands as the `root` user.

To always use the latest version of openITCOCKPIT, it is important to keep the underlying operating system up to date.  
With this guide, you can upgrade your Debian Bookworm system to Debian Trixie.

!!! info "openITCOCKPIT version"
    The upgrade installs the latest openITCOCKPIT version that is available for Debian Trixie.
    It is not possible to keep the previous openITCOCKPIT version during the operating system upgrade.

!!! info "Duration and availability"
    Expect 15 to 60 minutes, depending on the number of packages and the performance of the system.
    From the moment PHP-FPM is stopped, the openITCOCKPIT web interface is not available until the
    configuration has been rewritten at the end of this guide.

---

## Requirements
- openITCOCKPIT version 5.x
- No packages containing `lxd`
- Internet access to download Docker repository keys
- At least 5 GB free disk space on `/` - about 2 GB of packages are downloaded during the upgrade

Check the free disk space before you start:

```bash
df -h /
```

---

## Remove all `lxd` packages
If `lxd` packages are installed on your system, they must be removed first. You can check with:

```bash
apt list --installed | grep lxd
```

If packages are installed, remove them with:

```bash
apt -y remove lxd*
```

---

## Add Docker repository
openITCOCKPIT requires Docker - the graphing backend with Graphite and Grafana runs in containers.
The repository is added so that Docker is installed from the official sources in a version that is
supported by openITCOCKPIT:

```bash
# Create keyring directory
install -d -m 0755 /etc/apt/keyrings

# Store Docker GPG key
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc

# Add repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
| tee /etc/apt/sources.list.d/docker.list > /dev/null
```

---

## Install all updates (still on Bookworm)
Before starting the upgrade to Debian Trixie, make sure all available updates are installed:

```bash
apt update
apt -y full-upgrade
```

---

## Stop PHP-FPM
Before the upgrade, PHP-FPM 8.2 should be stopped to avoid conflicts:

```bash
systemctl stop php8.2-fpm.service
```

If you are running a different PHP version, stop the corresponding `phpX.Y-fpm.service` instead.

---

## Remove legacy systemd units
openITCOCKPIT 5.9 replaces Statusengine 3 by Statusengine 4. Statusengine 3 shipped
`statusengine_cleanup.service` and `statusengine_cleanup.timer`; Statusengine 4 ships **no cleanup
unit at all**. The only Statusengine unit left is `statusengine.service`, which runs the worker.

Data retention is no longer a separate timer. Since 5.9 it is the openITCOCKPIT cronjob
`DatabaseCleanup`, which runs once a day via `oitc_cronjobs.timer` and drops the partitions of the
`statusengine_*` history tables that are older than the retention configured under
*System settings → Archive*.

A leftover unit from Statusengine 3 below `/etc/systemd/system` therefore does not shadow a new unit.
It just fails with `status=203/EXEC`, because `/opt/openitc/statusengine3/worker/bin/Console.php` no
longer exists. That is harmless, but it shows up in `systemctl --failed`. Check for it:

```bash
systemctl list-unit-files 'statusengine*'
ls -l /etc/systemd/system/statusengine_cleanup.* 2>/dev/null
```

If such a unit exists, disable it and move it out of the way. Do not enable it again - there is no
replacement unit:

```bash
systemctl disable --now statusengine_cleanup.timer statusengine_cleanup.service 2>/dev/null
mkdir -p /root/backup_units
mv /etc/systemd/system/statusengine_cleanup.* /root/backup_units/
systemctl daemon-reload
systemctl reset-failed statusengine_cleanup.service statusengine_cleanup.timer 2>/dev/null
```

After this step `statusengine.service` from `/usr/lib/systemd/system` is the only Statusengine unit
left. Do not recreate the cleanup unit by hand: the binary
`/opt/openitc/statusengine4/worker/bin/db_cleanup` is still shipped, but openITCOCKPIT does not
schedule it, its `age_*` settings default to `0` (never delete) and next to `DatabaseCleanup` it
would delete the same data twice.

---

## Identify openITCOCKPIT packages
Next, gather all installed openITCOCKPIT packages and store them in a variable:

```bash
openitcockpit_upd=$(apt-mark showmanual | grep openitcockpit | grep -v '^openitcockpit-statusengine3-worker$' | xargs echo)" "$(apt-mark showauto | grep openitcockpit | grep -v '^openitcockpit-statusengine3-worker$' | xargs echo)
```

!!! warning "Do not pin openitcockpit-statusengine3-worker"
    Since openITCOCKPIT 5.9 the package `openitcockpit-statusengine3-worker` is replaced by
    `openitcockpit-statusengine4-worker`. If the old package is requested explicitly, apt aborts with
    `openitcockpit-statusengine4-worker : Conflicts: openitcockpit-statusengine3-worker`.

---

## Update package sources
The Debian package sources now need to be adjusted to the new Trixie release:

```bash
for f in /etc/apt/sources.list /etc/apt/sources.list.d/*.list /etc/apt/sources.list.d/*.sources; do
    [ -f "$f" ] && sed -i 's/bookworm/trixie/g' "$f"
done
```

This also updates `/etc/apt/sources.list.d/debian.sources` and the openITCOCKPIT repository in
`/etc/apt/sources.list.d/openitcockpit.sources` - both use the deb822 format.

Verify that no Bookworm source is left:

```bash
grep -rn bookworm /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null
```

The `grep` command must not return any line.

---

## Perform the upgrade
Now start the actual upgrade:

```bash
apt update

# Simulation (check only) - must not report unmet dependencies
apt -s full-upgrade $openitcockpit_upd

# Perform the upgrade
apt -y -o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confold" full-upgrade $openitcockpit_upd
```

The `Dpkg::Options` keep existing configuration files without asking. Configuration files that are
managed by openITCOCKPIT are rewritten by the update script in the last step.

If the upgrade fails, continue with:

```bash
dpkg --configure -a
```

---

## Remove unnecessary packages
```bash
apt -y autoremove
```

---

## Start PHP after the upgrade
```bash
systemctl restart php8.4-fpm.service
```

---

## Update configuration
As the last step, update and regenerate all configuration files if needed.

### openITCOCKPIT Master
If you are performing the update on an openITCOCKPIT Master system, use the following command:

```bash
openitcockpit-update --cc
```

### openITCOCKPIT Satellite
On an openITCOCKPIT Satellite, use the following command:

```bash
/opt/openitc/frontend/UPDATE.sh
```

---

## Reboot
A restart of the system is required to activate the new kernel:

```bash
reboot
```

---

## Verification
After the reboot, check that the upgrade was completed successfully:

```bash
grep PRETTY_NAME /etc/os-release
systemctl --failed
systemctl status php8.4-fpm.service
systemctl status statusengine.service
systemctl status oitc_cronjobs.timer
```

`systemctl --failed` must not list any unit. `statusengine.service` (the Statusengine 4 worker) and
`oitc_cronjobs.timer` (which runs the `DatabaseCleanup` retention job) must be active. A
`statusengine_cleanup.*` unit does not exist any more - `systemctl list-unit-files 'statusengine*'`
lists only `statusengine.service`.
