## Voraussetzungen

Ein Mac mit Apple silicon und ein [eingerichteter Controller](Controller-installieren#netzwerk-in-der-weboberfläche-einstellen), dessen private Agent-HTTPS-Adresse vom Mac erreichbar ist. Lege in macOS unter **Systemeinstellungen → Benutzer:innen & Gruppen** ein eigenes lokales Standardkonto je GitHub-App-Installation an. Halte die CI-Konten abgemeldet. Der `launchd`-Dienst startet als root, um Jobs unter dem jeweils zugeordneten Standardkonto auszuführen.

## Toolchain vor dem Download der Einladung vorbereiten

1. Installiere und initialisiere Xcode unter `/Applications/Xcode.app`. Prüfe das iOS SDK und die Architektur:

   ```sh
   export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
   xcodebuild -version
   xcodebuild -showsdks
   uname -m
   ```

   Die erwartete Architektur ist `arm64`. [Xcode-Toolchain auswählen](https://developer.apple.com/documentation/xcode/configuring-command-line-tools-settings)

2. Lade `runrs-runr-agent-darwin-arm64-*.tar.gz` und `actions-runner-osx-arm64-*.tar.gz` aus dem [passenden runrs-runr-Release](https://github.com/derDeno/runrs-runr/releases). Vergleiche die SHA-256-Prüfsumme des Runner-Archivs (`shasum -a 256 DATEI`) mit der entsprechenden [GitHub-Actions-Runner-Version](https://github.com/actions/runner/releases). Der Installer entpackt den Runner später als Vorlage. Die Registrierung geschieht erst beim Start eines Jobs.
3. Entpacke ein [Flutter SDK für macOS arm64](https://docs.flutter.dev/install/archive) in ein beschreibbares Verzeichnis, etwa `$HOME/tools/flutter`. Bereite es als normaler Benutzer vor:

   ```sh
   "$HOME/tools/flutter/bin/flutter" precache --ios
   "$HOME/tools/flutter/bin/flutter" --version --machine
   ```

## Mac in der Weboberfläche anlegen

1. Verbinde zuerst die [GitHub-Organisationen](GitHub-App-und-Workflows#repositories-und-runner-gruppen-auswählen), für die der Mac Jobs ausführen soll. Prüfe unter **Resource budgets** das Profil `macos`.
2. Öffne **Controller setup → Runner hosts → Configure a host**. Gib einen Namen wie `mac-01` ein, wähle **macOS Apple silicon** und markiere nur das Profil **macOS**. Öffne **macOS CI accounts** und trage je gewünschter Organisation den eigenen lokalen Standardbenutzer ein. Speichere mit **Save host**.
3. Lade **Download enrollment bundle** erst nach der Toolchain-Vorbereitung herunter. Die Einladung ist ab dem Download 15 Minuten gültig.

## Paket installieren und Mac freigeben

Übertrage das Bundle geschützt zum Mac und entpacke es. Ersetze die Datei- und Verzeichnisnamen im Beispiel entsprechend deinen Downloads. Die verwendeten Namen stammen aus [dem Web-Setup-Release](https://github.com/derDeno/runrs-runr/releases/tag/runrs-runr-0.1.0-dev-gb677df48cb9f).

```sh
umask 077
mkdir -p "$HOME/runrs-runr-enrollment"
tar -xzf "$HOME/Downloads/mac-01-runrs-runr.tar.gz" -C "$HOME/runrs-runr-enrollment"
cd "$HOME/runrs-runr-enrollment"
sudo sh install.sh \
  "$HOME/Downloads/runrs-runr-agent-darwin-arm64-dev.tar.gz" \
  "$HOME/Downloads/actions-runner-osx-arm64-2.339.1.tar.gz" \
  "$HOME/tools/flutter"
```

Der Installer richtet `com.runrs-runr.agent` als LaunchDaemon ein. Die Agent-Datei sowie Runner- und Flutter-Vorlagen liegen unter `/opt/runrs-runr/`. Die Agent-Konfiguration liegt in `/private/etc/runrs-runr/agent.json`, der persistente Zustand in `/private/var/lib/runrs-runr-macos/state`.

```sh
sudo launchctl print system/com.runrs-runr.agent
sudo tail -n 50 /private/var/lib/runrs-runr-macos/state/launchd.out.log
```

Vergleiche den Fingerprint mit **Administration → Hosts** und genehmige den Agent. Prüfe die gemeldete Toolchain und entferne Kopien des Einladungsbundles und der Einladungsdatei nach erfolgreicher Anmeldung. Ein Mac hat einen lokalen Slot. Für einen ersten iOS-Job verwende [den manuellen Workflow](GitHub-App-und-Workflows#einen-job-manuell-ausprobieren) mit `rr-macos` und teste einen unsignierten Build mit `flutter build ios --no-codesign`.

## Was pro Job wiederverwendet wird

Xcode bleibt auf dem Host und wird über `developer_dir` verwendet. Der Agent kopiert Runner und Flutter SDK in den Jobbereich, nach Möglichkeit als APFS-Dateiklon. Home-Verzeichnis und temporäre Daten sind jobbezogen. Für einen direkten `xcodebuild`-Aufruf können Workflows `-clonedSourcePackagesDirPath "$RUNRS_RUNR_SWIFT_PACKAGES"` und `-derivedDataPath "$RUNRS_RUNR_DERIVED_DATA"` setzen. Falls du später Signierung einrichtest, verwende jobbezogene Schlüsseldateien unter `RUNRS_RUNR_KEYCHAIN`. Die Bereinigung entfernt die privaten Jobdaten. [Apple LaunchDaemons](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/DesigningDaemons.html)

Für ein Update behalte das private Zustandsverzeichnis bei und wechsle bei Bedarf die Vorlagenpfade in `agent.json`. [Betrieb und Updates](Betrieb-und-Updates) · [Manuelle Einrichtung für dateibasierte Controller](https://github.com/derDeno/runrs-runr/blob/dev/README.md#connect-a-native-macos-host)
