## Voraussetzungen

Ein Mac mit Apple silicon, ein [Controller im Pilotmodus](Controller-installieren#pilot-mit-host-agenten-aktivieren) mit privater HTTPS-Origin und ein dediziertes lokales Standardkonto je GitHub-App-Installation. Lege die Konten in macOS unter **Systemeinstellungen → Benutzer:innen & Gruppen** an. Die Konten müssen verschieden, ohne Admin-Rechte und für CI reserviert sein. Halte sie abgemeldet. Der `launchd`-Dienst startet als root, um Jobs unter dem jeweils zugeordneten Standardkonto auszuführen.

## Toolchain und Agent vorbereiten

1. Installiere Xcode an einem root-kontrollierten Ort, beispielsweise `/Applications/Xcode.app`. Führe die erste Einrichtung aus und installiere das von deinem Projekt benötigte iOS SDK. Prüfe mit dem Xcode-Pfad aus der späteren Agent-Konfiguration:

   ```sh
   export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
   xcodebuild -version
   xcodebuild -showsdks
   uname -m
   ```

   Die erwartete Architektur ist `arm64`. Bei frischem Xcode kannst du die Ersteinrichtung mit `sudo xcodebuild -runFirstLaunch` durchführen, nachdem du geprüft hast, welche Xcode-Installation für diesen Befehl ausgewählt ist. [Xcode-Toolchain auswählen](https://developer.apple.com/documentation/xcode/configuring-command-line-tools-settings)

2. Lade `runrs-runr-agent-darwin-arm64-*.tar.gz` und `actions-runner-osx-arm64-*.tar.gz` vom selben [runrs-runr-Release](https://github.com/derDeno/runrs-runr/releases). Vergleiche die SHA-256-Prüfsumme des Runner-Archivs (`shasum -a 256 DATEI`) mit der entsprechenden [GitHub-Actions-Runner-Version](https://github.com/actions/runner/releases). Entpacke den Agent und den GitHub-Runner in separate Verzeichnisse. Die Runner-Vorlage bleibt unregistriert. Der Agent startet sie später mit der JIT-Konfiguration.
3. Lade den passenden [Flutter SDK für macOS arm64](https://docs.flutter.dev/install/archive). Entpacke ihn zunächst in einem beschreibbaren Arbeitsverzeichnis. Führe als normaler Benutzer `./flutter/bin/flutter precache --ios` und `./flutter/bin/flutter --version --machine` aus. Lege anschließend die vollständige Flutter-Vorlage und die unveränderte GitHub-Runner-Vorlage unter `/opt/runrs-runr/` ab. Verwende Versionsverzeichnisse passend zu deinen Downloads, etwa `runner-2.339.1` und `flutter-3.50.1`.
4. Lege die Verzeichnisse an und installiere den Agent. Verwende bei Konfiguration und Dienst die absoluten Pfade aus den Beispielen.

   ```sh
   sudo install -d -o root -g wheel -m 0755 /opt/runrs-runr /private/etc/runrs-runr /private/var/lib/runrs-runr-macos
   sudo install -d -o root -g wheel -m 0700 /private/var/lib/runrs-runr-macos/state
   sudo install -d -o root -g wheel -m 0711 /private/var/lib/runrs-runr-macos/work
   sudo install -o root -g wheel -m 0755 ./runrs-runr-agent /opt/runrs-runr/agent
   /opt/runrs-runr/agent --version
   ```

   Xcode, Extra-Toolpfade sowie Runner- und Flutter-Vorlagen müssen root-kontrolliert sein. Wenn du die Vorlagen aus einem Benutzerverzeichnis kopierst, setze Eigentümer und Gruppe der beiden Zielbäume auf `root:wheel` und entferne Schreibrechte für Gruppe und andere. Das private Agent-Verzeichnis bleibt `0700`, das Workspace-Verzeichnis erlaubt den CI-Konten das Traversieren. Die Arbeits- und Tool-Verzeichnisse dürfen sich nicht überschneiden.

## Konfigurieren, anmelden und starten

1. Kopiere [examples/macos-agent.json](https://github.com/derDeno/runrs-runr/blob/dev/examples/macos-agent.json) nach `/private/etc/runrs-runr/agent.json`. Setze `controller`, `runner_template`, `flutter_template`, `work_root` und `developer_dir`. Trage unter `installations` die echten numerischen Installations-IDs und die zugehörigen lokalen Kontonamen ein. Bei Bedarf ergänze unter `extra_path` vertrauenswürdige absolute Tool-Verzeichnisse.
2. Erzeuge auf dem Controller eine Einladung für zum Beispiel `mac-01`. Installiere das öffentliche `host-ca.crt` und `enrollment.code` im privaten Konfigurationsverzeichnis. Verwende root als Eigentümer und Modus `0600` für `agent.json`, CA-Datei und Einladung. `ca_file` und `enrollment_file` sind im Beispiel relativ zur JSON-Datei angegeben.
3. Installiere und starte die [LaunchDaemon-Definition](https://github.com/derDeno/runrs-runr/blob/dev/examples/com.runrs-runr.agent.plist) aus dem Checkout. Erst nach abgeglichenem Fingerprint bestätigst du den Host im Controller.

   ```sh
   sudo install -o root -g wheel -m 0644 examples/com.runrs-runr.agent.plist \
     /Library/LaunchDaemons/com.runrs-runr.agent.plist
   sudo plutil -lint /Library/LaunchDaemons/com.runrs-runr.agent.plist
   sudo launchctl bootstrap system /Library/LaunchDaemons/com.runrs-runr.agent.plist
   sudo launchctl print system/com.runrs-runr.agent
   sudo tail -n 50 /private/var/lib/runrs-runr-macos/state/launchd.err.log
   ```

   Lies bei Bedarf auch `launchd.out.log` und die rotierenden Agent-Logs unter `state/`. Entferne die Einladung nach erfolgreicher Anmeldung.

4. Ergänze `"macos": "rr-macos"` in `config/github.json`. Füge den Host und `profiles.macos` aus [examples/macos-pilot.json](https://github.com/derDeno/runrs-runr/blob/dev/examples/macos-pilot.json) in `config/pilot.json` ein. Falls dort Linux-Hosts existieren, übernimm nur die zusätzlichen Einträge. Aktualisiere die Controller-Konfiguration und prüfe unter **Administration → Hosts** die gemeldete Toolchain. Ein Mac meldet einen lokalen Slot. Für einen ersten iOS-Job verwende [den manuellen Workflow](GitHub-App-und-Workflows#einen-job-manuell-ausprobieren) mit `rr-macos` und teste einen unsignierten Build.

## Was pro Job wiederverwendet wird

Xcode bleibt auf dem Host und wird über `developer_dir` verwendet. Der Agent kopiert Runner und Flutter SDK in den Jobbereich, nach Möglichkeit als APFS-Dateiklon. Home-Verzeichnis und temporäre Daten sind jobbezogen. Für einen direkten `xcodebuild`-Aufruf können Workflows `-clonedSourcePackagesDirPath "$RUNRS_RUNR_SWIFT_PACKAGES"` und `-derivedDataPath "$RUNRS_RUNR_DERIVED_DATA"` setzen. Falls du später Signierung einrichtest, verwende jobbezogene Schlüsseldateien unter `RUNRS_RUNR_KEYCHAIN`. Die Bereinigung entfernt die privaten Jobdaten. [Apple LaunchDaemons](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/DesigningDaemons.html)
