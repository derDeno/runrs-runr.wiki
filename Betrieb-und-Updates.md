## Die passende Version auswählen

- **Docker-Images** stehen in [GitHub Packages](https://github.com/users/derDeno/packages?repo_name=runrs-runr). `:dev` zeigt auf den jeweils aktuellen Dev-Build. `:0.1.0-dev-gb677df48cb9f` ist ein Beispiel für einen festen Dev-Build. Sobald stabile Releases veröffentlicht sind, stehen Tags wie `:0.1.0` und der bewegliche Tag `:latest` bereit.
- **Native Downloads** stehen unter **Assets** des [zugehörigen Releases](https://github.com/derDeno/runrs-runr/releases). Wähle die Plattform und Architektur des Hosts. Für macOS gehören der Apple-Silicon-Agent und das `actions-runner-osx-arm64`-Archiv zusammen. Linux-Runner-Images enthalten den GitHub-Runner bereits.
- Verwende möglichst denselben veröffentlichten Stand für Controller, Agenten und Linux-Images. Die identischen Dateinamen eines Release-Assets können in verschiedenen Releases unterschiedliche Builds enthalten. Die Release-Seite gibt den Build an.

## Geplantes Update

1. Wähle in **Administration** zuerst **Pause starts**. Für ein Update eines einzelnen Hosts kannst du stattdessen **Drain host** verwenden. Warte, bis laufende Jobs beendet und ihre Reservierungen bereinigt sind. Bei einem Controller-Update sichere vorher den Zustand.
2. **Controller:** Setze in der Compose-Umgebung `RUNRS_RUNR_TAG` oder `RUNRS_RUNR_CONTROLLER_IMAGE` auf den Zielstand. Starte Compose mit denselben Dateien, demselben Port und demselben Mount unter `/state` neu. Ist ein fester `RUNRS_RUNR_CONTROLLER_IMAGE` gesetzt, hat er Vorrang vor `RUNRS_RUNR_TAG`.

   ```sh
   docker compose -f compose.controller.yaml \
     pull runrs-runr-controller
   docker compose -f compose.controller.yaml up -d --wait
   docker compose -f compose.controller.yaml \
     exec -T runrs-runr-controller runrs-runr-controller --version
   ```

   Für mit der Weboberfläche eingerichtete Controller reicht `compose.controller.yaml`. Erhalte bei einer dateibasierten Installation die bisherigen Compose-Dateien und die externe Konfiguration. Bei nativer Installation aktualisiere auch `hostctl` und `statectl` und verwende dasselbe Zustandsverzeichnis.

3. **Linux-Agent und Images:** Ziehe die tatsächlich benötigten Compose-Profile mit dem Ziel-Tag vor. Ändere `profiles.<profil>.image`, wenn sich die Referenz ändert. Danach stoppe den Agent-Dienst, ersetze `/usr/local/bin/runrs-runr-agent` aus dem passenden Asset und starte den Dienst. Wenn sich die Unit ändert, installiere sie neu und führe `sudo systemctl daemon-reload` aus.

   ```sh
   sudo systemctl stop runrs-runr-agent.service
   sudo install -m 0755 ./runrs-runr-agent /usr/local/bin/runrs-runr-agent
   sudo systemctl start runrs-runr-agent.service
   runrs-runr-agent --version
   sudo journalctl -u runrs-runr-agent.service -n 50 --no-pager
   ```

   Bei geänderter Toolchain prüfe `cache_version`. Damit der Host auch nach dem Update als derselbe Host erkannt wird, bleibt `/var/lib/runrs-runr` erhalten. Die Image-Inventarliste zeigt den lokal gepullten Stand nach dem nächsten Inventarbericht.

4. **macOS-Agent, Runner und Toolchain:** Bereite bei einem Wechsel neue Versionsverzeichnisse für Runner und Flutter vor. Installiere und initialisiere Xcode bei einem Toolchain-Wechsel und prüfe das iOS SDK. Ändere `runner_template`, `flutter_template` und `developer_dir` in `agent.json` passend zum neuen Stand. Erhöhe `profile.cache_version` bei inkompatiblen Toolchain-Wechseln. Stoppe den entleerten Dienst, ersetze die Agent-Datei und lade die LaunchDaemon-Definition wieder. Behalte `/private/var/lib/runrs-runr-macos/state`.

   ```sh
   sudo launchctl bootout system/com.runrs-runr.agent
   sudo install -o root -g wheel -m 0755 ./runrs-runr-agent /opt/runrs-runr/agent
   sudo launchctl bootstrap system /Library/LaunchDaemons/com.runrs-runr.agent.plist
   sudo launchctl print system/com.runrs-runr.agent
   /opt/runrs-runr/agent --version
   ```

5. Prüfe **Administration → Hosts**. Vergleiche Agent-Build, Image-ID, GitHub-Runner-Version und macOS-Toolchain mit dem geplanten Stand. Prüfe den letzten REST-Abgleich und die freien Slots. Aktiviere **Accept new jobs** beziehungsweise **Resume starts** und führe einen [manuellen Testjob](GitHub-App-und-Workflows#einen-job-manuell-ausprobieren) pro verwendetem Profil aus.

Behalte für eine Rückkehr den verwendeten alten Image-Tag, die Agent-Dateien, die macOS-Vorlagen und ein Backup vor dem Wechsel im Zugriff. Wenn sich das Datenformat geändert hat, prüfe die Kompatibilität, bevor ein älterer Controller auf den neueren Zustand zugreift. Verwende bei Bedarf eine frische Wiederherstellung aus dem alten Backup.

## Controller-Zustand sichern und wiederherstellen

1. Pausiere neue Starts, warte auf die Bereinigung laufender Aufträge und stoppe den Controller. Schließe parallel laufende `hostctl`-Aufrufe vor der Sicherung.
2. Sichere mit `statectl` auf einem Pfad, den der Container-Benutzer schreiben kann. Das Beispiel setzt eine Standard-Docker-UID-Zuordnung voraus. Eine vorhandene Zieldatei wird von `statectl` abgelehnt.

   ```sh
   BACKUP_DIR=/srv/runrs-runr/backups
   sudo install -d -o 10001 -g 10001 -m 0700 "$BACKUP_DIR"
   docker compose -f compose.controller.yaml stop runrs-runr-controller
   docker compose -f compose.controller.yaml run --rm --no-deps -T \
     -v "$BACKUP_DIR:/backups" --entrypoint statectl runrs-runr-controller \
     -data=/state backup "/backups/controller-$(date -u +%Y%m%dT%H%M%SZ).tar.gz"
   ```

   Das Archiv enthält auch `setup.db`, wenn du den Controller im Browser eingerichtet hast. Darin liegen die Web-Konfiguration, GitHub-App-Zugangsdaten und der private Schlüssel der Host-CA. Schütze das Archiv entsprechend und bewahre die Compose-Datei separat auf. Bei einer dateibasierten Installation sichere zusätzlich die Konfigurations- und Schlüsseldateien. Behalte die Agent-Zustände auf den Hosts.

3. Für eine Wiederherstellung verwende ein **neues leeres Volume** und einen zum Backup passenden Controller-Stand. Im Beispiel ersetzt du `IMAGE` durch den festen Controller-Image-Tag und den Archivnamen durch dein Backup.

   ```sh
   IMAGE=ghcr.io/derdeno/runrs-runr-controller:0.1.0-dev-gb677df48cb9f
   docker volume create runrs-runr-restored
   docker run --rm --entrypoint statectl \
     -v runrs-runr-restored:/state -v "$BACKUP_DIR:/backups:ro" \
     "$IMAGE" -data=/state restore /backups/controller-TIMESTAMP.tar.gz
   ```

   Setze bei der Web-Einrichtung in `compose.controller.yaml` den obersten Volume-Eintrag `controller-state` auf `external: true` und `name: runrs-runr-restored`. Der Dienst-Mount bleibt `controller-state:/state`. Bei einem Bind Mount verwende stattdessen den neuen wiederhergestellten Pfad. Behalte den alten Datenstand getrennt. Bei einem Backup mit `setup.db` verwendest du das wiederhergestellte Admin-Konto und dieselbe Host-CA. Bei einer dateibasierten Installation stelle auch die zugehörigen Konfigurations- und Schlüsseldateien wieder bereit. Die Wiederherstellung pausiert neue Starts und verwirft veraltete Host-Berichte und offene Einladungen. Prüfe neue Host-Berichte, aktive GitHub-Runner und alle Berechtigungsänderungen seit dem Backup, bevor du Starts wieder freigibst.

## Eine neue runrs-runr-Version veröffentlichen

Die nächste Basisversion kommt in `VERSION` auf `dev`. Der Build veröffentlicht einen Dev-Tag mit Commit-Kennung und ein Prerelease. Nach dem Merge in `main` startet **Build and publish** manuell. Das stabile Release übernimmt dieselbe Basisversion, zum Beispiel `v0.1.0` für GitHub und `:0.1.0` sowie `:latest` für Images. Die Workflow-Artefakte sind Zwischenprodukte und werden nach erfolgreichem Upload entfernt. [Release-Workflow](https://github.com/derDeno/runrs-runr/blob/dev/.github/workflows/publish.yml) · [Release-Anleitung im README](https://github.com/derDeno/runrs-runr/blob/dev/README.md#publish-a-stable-release)
