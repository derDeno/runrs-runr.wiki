## Voraussetzungen

- Linux mit systemd, lokalem Docker Engine und einem Administratorkonto mit `sudo`. `x86_64` entspricht `amd64`, `aarch64` entspricht `arm64`. Android ist nur auf Linux amd64 verfügbar.
- Ein [eingerichteter Controller](Controller-installieren#netzwerk-in-der-weboberfläche-einstellen), dessen **Private agent address** vom Linux-Host erreichbar ist.
- Das zur Architektur und zur Controller-Version passende Agent-Archiv unter **Assets** des [zugehörigen Releases](https://github.com/derDeno/runrs-runr/releases). Für das Web-Setup-Release heißen die Dateien `runrs-runr-agent-linux-amd64-dev.tar.gz` und `runrs-runr-agent-linux-arm64-dev.tar.gz`. [Beispiel-Release](https://github.com/derDeno/runrs-runr/releases/tag/runrs-runr-0.1.0-dev-gb677df48cb9f)

Der Dienst verwendet das lokale Docker-Socket `/var/run/docker.sock`. Nutze einen dedizierten CI-Host mit freigegebenen privaten Repositories und vertrauenswürdigen Workflow-Autoren. Der Installer verwendet das Dienstkonto `runrs-runr` mit UID und GID `10001` und ergänzt den Socket-Zugriff über die systemd-Unit. Falls die IDs bereits belegt sind oder dein Docker-Socket anders konfiguriert ist, prüfe die Dienstkonfiguration vor der Installation. [Alternatives systemd-Beispiel](https://github.com/derDeno/runrs-runr/blob/dev/examples/runrs-runr-agent.service)

## Host in der Weboberfläche anlegen

1. Prüfe in **Controller setup → Network** die Agent-Adresse und die Anzahl paralleler Jobs. Wähle unter **Resource budgets** CPU, RAM und freien Speicher für die benötigten Profile. Die Werte werden beim Download in die Agent-Konfiguration übernommen.
2. Öffne **Runner hosts → Configure a host**. Vergib einen Hostnamen, z. B. `linux-01`, und wähle **Linux x64** oder **Linux ARM64**. Markiere **Linux base**, **General** oder **Android** passend zur Aufgabe. Aktiviere **Give trusted General jobs a private Docker daemon**, wenn freigegebene General-Workflows Docker oder Compose verwenden. Speichere mit **Save host**. [Runner-Profile](Runner-Profile)
3. Lade mit **Download enrollment bundle** das Paket für diesen Host herunter. Das Paket enthält die Agent-Konfiguration, das öffentliche CA-Zertifikat, eine **15 Minuten gültige Einladung** und die Installationsdateien. Lade es erst herunter, wenn der Host und das Agent-Archiv bereit sind.

## Paket installieren und Host freigeben

Übertrage das Bundle und das Agent-Archiv geschützt an den Host. Dieses Beispiel verwendet `linux-01` auf x64. Ersetze den Archivnamen bei ARM64 durch den entsprechenden Download.

```sh
umask 077
mkdir -p "$HOME/runrs-runr-enrollment"
tar -xzf "$HOME/Downloads/linux-01-runrs-runr.tar.gz" -C "$HOME/runrs-runr-enrollment"
cd "$HOME/runrs-runr-enrollment"
sudo sh install.sh "$HOME/Downloads/runrs-runr-agent-linux-amd64-dev.tar.gz"
```

Der Installer legt die Konfiguration unter `/etc/runrs-runr/host-agent.json` ab, aktiviert den systemd-Dienst und lädt die für den Host gewählten Runner-Images vor. Der Agent startet die Runner-Container später pro Auftrag.

```sh
sudo systemctl status runrs-runr-agent.service
sudo journalctl -u runrs-runr-agent.service -n 60 --no-pager
```

Vergleiche den Fingerprint im Agent-Log und unter **Administration → Hosts**. Genehmige dort den Host und prüfe, ob er regelmäßig Ressourcen und Profilversionen meldet. Entferne Kopien des Einladungsbundles und der Einladungsdatei nach erfolgreicher Anmeldung. [Test-Workflow](GitHub-App-und-Workflows#einen-job-manuell-ausprobieren)

Bei einer abgelaufenen Einladung für einen noch nicht angemeldeten Host lade ein neues Bundle herunter und ersetze auf dem Linux-Host die Datei `/etc/runrs-runr/enrollment.code` durch die neue Einladung mit denselben Zugriffsrechten. Starte den Agent neu und vergleiche den angezeigten Fingerprint erneut. [Fehlerbehebung](Fehlerbehebung#webhooks-rest-und-agent-verbindung)

## Einen bestehenden Agent pflegen

Das Verzeichnis `/var/lib/runrs-runr` enthält Agent-Identität, SQLite-Journal und lokale Arbeits- und Cache-Daten. Erhalte es bei Updates und verwende weiterhin dasselbe Dienstkonto. Für bestehende Hosts ziehst du neue Images und aktualisierst Binärdatei oder Profilkonfiguration im Rahmen einer Wartung. [Betrieb und Updates](Betrieb-und-Updates) · [Manuelle Einrichtung für dateibasierte Controller](https://github.com/derDeno/runrs-runr/blob/dev/README.md#connect-a-native-linux-host)
