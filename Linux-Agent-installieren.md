## Voraussetzungen

- Linux mit lokalem Docker Engine und Compose v2. `x86_64` entspricht `amd64`, `aarch64` entspricht `arm64`. Das Android-Profil ist nur für `amd64` verfügbar.
- Ein [Controller im Pilotmodus](Controller-installieren#pilot-mit-host-agenten-aktivieren), seine private HTTPS-Origin, das öffentliche CA-Zertifikat und eine 15 Minuten gültige Einladung für diesen Host.
- Ein persistentes lokales Agent-Verzeichnis. Der Agent braucht Zugriff auf den lokalen Docker-Socket und verwendet Docker-Datenpfad und Workspace für seine Speicherprüfung. Docker-Socket-Zugriff ist privilegiert. Verwende einen dedizierten CI-Host mit freigegebenen privaten Repositories und vertrauenswürdigen Workflow-Autoren.

## Images und ausführbare Datei installieren

1. Lade das passende Archiv `runrs-runr-agent-linux-amd64-*.tar.gz` oder `runrs-runr-agent-linux-arm64-*.tar.gz` unter **Assets** des [gewählten Releases](https://github.com/derDeno/runrs-runr/releases). Entpacke das Archiv und installiere die darin enthaltene Datei.

   ```sh
   tar -xzf runrs-runr-agent-linux-amd64-dev.tar.gz
   sudo install -m 0755 runrs-runr-agent /usr/local/bin/runrs-runr-agent
   runrs-runr-agent --version
   ```

2. Klone den Checkout mit den Compose- und Beispiel-Dateien, sofern er auf dem Host noch fehlt. Führe die passenden Pulls aus. Für einen festen Stand setze `RUNRS_RUNR_TAG` und verwende denselben Tag bei allen dazugehörigen `profiles.<profil>.image`-Referenzen. Als Beispiel sind hier alle drei Varianten gezeigt.

   ```sh
   git clone --branch dev https://github.com/derDeno/runrs-runr.git
   cd runrs-runr
   export RUNRS_RUNR_TAG=dev
   docker compose -f compose.clients.yaml --profile linux pull
   docker compose -f compose.clients.yaml --profile general pull
   # Nur auf amd64, wenn dieser Host Android-Jobs ausführen soll
   docker compose -f compose.clients.yaml --profile android pull
   ```

   Die Client-Compose-Datei dient zum Vorladen. Der native Agent startet die eigentlichen Runner-Container erst bei einem Auftrag. General und Android laden zusätzlich das Hilfsimage `docker:29.10.2-dind`.

3. Lege ein Dienstkonto mit UID und GID `10001` für verwaltete Profile an. Prüfe vorher mit `getent passwd 10001` und `getent group 10001`, ob beide IDs frei sind. Passen die IDs in deiner Umgebung zu einem bestehenden dedizierten CI-Konto, kannst du dieses verwenden und die Unit anpassen. Beispiel für freie IDs und die Standard-Unit:

   ```sh
   sudo groupadd --gid 10001 runrs-runr
   sudo useradd --uid 10001 --gid runrs-runr --system --no-create-home \
     --shell /usr/sbin/nologin runrs-runr
   sudo install -d -o root -g runrs-runr -m 0750 /etc/runrs-runr
   sudo install -o root -g runrs-runr -m 0640 \
     examples/linux-profiles-agent.json /etc/runrs-runr/host-agent.json
   ```

   Die Unit ergänzt die Gruppe `docker`. Wenn dein Socket eine andere Zugriffsgruppe oder einen anderen Pfad verwendet, passe die Unit und `docker_socket` an. Für das schlanke Profil kannst du von [host-agent.json](https://github.com/derDeno/runrs-runr/blob/dev/examples/host-agent.json) ausgehen. Dieses Beispiel nennt den Schlüssel `general`, obwohl die Image-Referenz auf das schlanke `runrs-runr-linux`-Image zeigt. Wie du daraus ein separates Profil `linux` machst, steht unter [Runner-Profile](Runner-Profile#linux-schlanker-runner).

4. Bearbeite `/etc/runrs-runr/host-agent.json`. Setze `controller` auf die private HTTPS-Origin, `ca_file` auf `host-ca.crt` und `enrollment_file` auf `enrollment.code`. Lass nur die Profile in der Datei, die dieser Host ausführen soll. Lokale Profilnamen müssen mit `profiles` in `github.json` und `hosts.<hostname>` in `pilot.json` übereinstimmen. Passe `parallel` und die CPU-, RAM- und Disk-Werte an den Host an. [Caches und Ressourcen](Caches-und-Ressourcen)

5. Installiere CA-Datei und Einladung aus den gesichert empfangenen Dateien. Starte den systemd-Dienst.

   ```sh
   sudo install -o root -g runrs-runr -m 0640 host-ca.crt /etc/runrs-runr/host-ca.crt
   sudo install -o root -g runrs-runr -m 0640 enrollment.code /etc/runrs-runr/enrollment.code
   sudo install -m 0644 examples/runrs-runr-agent.service /etc/systemd/system/runrs-runr-agent.service
   sudo systemctl daemon-reload
   sudo systemctl enable --now runrs-runr-agent.service
   sudo journalctl -u runrs-runr-agent.service -n 60 --no-pager
   ```

6. Vergleiche den Fingerprint im Agent-Log und im Controller und bestätige den Host. Entferne die Einladung nach erfolgreicher Anmeldung. Prüfe unter **Administration → Hosts** die gemeldeten Profile und Image-Versionen. Starte danach den [manuellen GitHub-Test](GitHub-App-und-Workflows#einen-job-manuell-ausprobieren).

`/var/lib/runrs-runr` enthält Agent-Identität, SQLite-Journal und lokale Arbeits- und Cache-Daten. Erhalte das Verzeichnis bei Updates und verwende es immer mit demselben Dienstkonto. [systemd-Unit](https://github.com/derDeno/runrs-runr/blob/dev/examples/runrs-runr-agent.service) · [General/Android-Agent-Konfiguration](https://github.com/derDeno/runrs-runr/blob/dev/examples/linux-profiles-agent.json)
