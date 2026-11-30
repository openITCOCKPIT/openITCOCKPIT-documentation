# Drop-in-Verzeichnisse

Seit Version 3.8.0 kann der openITCOCKPIT Monitoring Agent seine Definitionen (Custom Checks, Logdateien, Zertifikate, ...) nicht nur aus einer Datei lesen, sondern zusätzlich aus einem Drop-in-Verzeichnis neben dieser Datei.

Das ist praktisch, um einzelne Checks mit Konfigurationsmanagement-Tools wie Ansible, Puppet oder SCCM zu verteilen:

- Jedes Team oder jede Rolle verteilt eine eigene Datei, z. B. `customchecks.d/50-database.ini`, ohne eine gemeinsame Datei zu bearbeiten.
- Ein Check kann gezielt nur auf ausgewählte Hosts verteilt werden.
- Checks in einem Drop-in-Verzeichnis werden nicht überschrieben, wenn openITCOCKPIT die Konfiguration des Agenten aktualisiert. openITCOCKPIT ändert nur die Hauptdateien, niemals die Drop-in-Verzeichnisse.

## Verfügbare Drop-in-Verzeichnisse

Neben jeder Definitionsdatei liest der Agent alle `*.ini`-Dateien eines Verzeichnisses mit demselben Namen und der Endung `.d`:

| Drop-in-Verzeichnis      | Hauptdatei                 | Definitionen                                      |
|--------------------------|----------------------------|---------------------------------------------------|
| `customchecks.d`         | `customchecks.ini`         | [Custom Checks](define-customchecks.md)          |
| `logfiles.d`             | `logfiles.ini`             | Logdateien                                        |
| `certificates.d`         | `certificates.ini`         | Zertifikate                                       |
| `files.d`                | `files.ini`                | Dateien und Verzeichnisse                         |
| `http.d`                 | `http.ini`                 | HTTP(S)-Checks                                    |
| `perfcounters.d`         | `perfcounters.ini`         | Windows-Leistungsindikatoren                      |
| `redfish.d`              | `redfish.ini`              | Redfish (BMC)                                     |
| `prometheus_exporters.d` | `prometheus_exporters.ini` | [Prometheus Exporter](prometheus-proxy.md)       |

Die Verzeichnisse liegen im Konfigurationsverzeichnis des Agenten:

| Betriebssystem       | Beispiel                                                      |
|----------------------|---------------------------------------------------------------|
| Linux, FreeBSD, AIX  | `/etc/openitcockpit-agent/customchecks.d/`                    |
| macOS                | `/Applications/openitcockpit-agent/customchecks.d/`           |
| Windows              | `C:\Program Files\openitcockpit\openitcockpit-agent\customchecks.d\` |

Wurde der Pfad einer Definitionsdatei in der `config.ini` geändert, liegt das Drop-in-Verzeichnis neben dieser Datei. Das Drop-in-Verzeichnis von `/opt/monitoring/mychecks.ini` ist zum Beispiel `/opt/monitoring/mychecks.d/`.

!!! info
    Der Agent legt die Drop-in-Verzeichnisse nicht selbst an. Erstellen Sie diese nur, wenn Sie sie benötigen.

## Wie die Dateien gelesen werden

- Der Agent liest zuerst die Hauptdatei und danach die Dateien des Drop-in-Verzeichnisses in **alphabetischer Reihenfolge**. Mit einem Präfix wie `10-`, `20-`, ... legen Sie die Reihenfolge fest.
- Es werden nur Dateien mit der Endung `.ini` gelesen. Dateien, die mit einem Punkt beginnen (z. B. Swap-Dateien eines Editors), andere Dateien (z. B. `.bak` oder `.txt`) und Unterverzeichnisse werden ignoriert.
- Die Hauptdatei ist optional. Custom Checks können auch nur in `customchecks.d` definiert werden.
- Eine Datei, die nicht gelesen werden kann, wird mit einem Fehler im Log des Agenten übersprungen. Die Definitionen aller anderen Dateien werden weiterhin verwendet.
- Wie bei den Hauptdateien werden Änderungen nach einem Neustart des Agenten übernommen.

### Abschnitte mit demselben Namen

Jeder Abschnitt ist eine Definition (z. B. ein Custom Check). Enthält eine spätere Datei einen Abschnitt mit demselben Namen, **ersetzt er den früheren Abschnitt vollständig**. Die Einstellungen beider Abschnitte werden nicht zusammengeführt, der neue Abschnitt muss also alle benötigten Einstellungen enthalten.

So können Sie eine Definition der Hauptdatei ändern oder deaktivieren, ohne die Hauptdatei zu bearbeiten.

`customchecks.ini`:
```ini
[check_disk]
  command = /usr/lib/nagios/plugins/check_disk -w 10% -c 5%
  interval = 60
  enabled = true

[check_users]
  command = /usr/lib/nagios/plugins/check_users -w 5 -c 10
  enabled = true
```

`customchecks.d/90-override.ini`:
```ini
# Andere Schwellwerte für check_disk. interval ist nicht gesetzt, daher gilt das Standardintervall.
[check_disk]
  command = /usr/lib/nagios/plugins/check_disk -w 20% -c 10%
  enabled = true

# check_users auf diesem Host deaktivieren
[check_users]
  enabled = false
```

Läuft der Agent mit `--verbose`, protokolliert er, welche Datei eine Definition einer anderen Datei ersetzt.

## Beispiel: Einen Custom Check verteilen

`customchecks.d/50-my-app.ini`:
```ini
[check_my_app]
  command = /opt/my-app/bin/check_my_app
  interval = 60
  timeout = 10
  enabled = true
```

Starten Sie den Agenten neu und fügen Sie den neuen Custom Check zur Überwachung hinzu, wie unter [Benutzerdefinierte Checks definieren](define-customchecks.md#benutzerdefinierte-checks-zur-uberwachung-hinzufugen) beschrieben.

## Sicherheit

Der Agent führt Custom Checks mit seinen eigenen Rechten aus, in der Regel root (Linux, macOS, FreeBSD, AIX) oder SYSTEM (Windows). Wer in `customchecks.d` schreiben kann, kann Befehle mit diesen Rechten ausführen.

Stellen Sie sicher, dass nur root bzw. die Administratoren in die Drop-in-Verzeichnisse schreiben können. Das ist der Fall, wenn Sie die Verzeichnisse im Standard-Konfigurationsverzeichnis des Agenten anlegen.
