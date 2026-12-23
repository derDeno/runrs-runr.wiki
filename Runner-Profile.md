## Entscheidungshilfe

Die unten genannten Versionen stammen aus den Images und Beispielen auf `dev`. Für einen eingesetzten Release-Stand prüfe das Host-Inventar und den Dockerfile-Stand des zugehörigen Commits.

| Profil | Plattform und Bezug | Werkzeuge und typische Aufgaben |
| --- | --- | --- |
| **Linux** | Linux amd64 und arm64. `runrs-runr-linux` in GHCR. | Ubuntu 24.04, GitHub Actions Runner, Git, curl und die Laufzeitbibliotheken des Runners. Für Shell-Skripte, Repo-Aufgaben oder Workflows, die ihre übrigen Tools selbst einrichten. |
| **General** | Linux amd64 und arm64 unter demselben GHCR-Tag. `runrs-runr-general`. | Linux-Basis plus Node.js 24.12.0, npm, Python 3 mit pip und venv, FFmpeg, OpenSSH-Client, Playwright 1.62.1 mit Chromium und Docker CLI mit Compose und Buildx. Für Web-Builds, Browser-Tests und Docker-Images. |
| **Android** | Linux amd64. `runrs-runr-android` in GHCR. | Linux-Basis plus Flutter 3.50.1 mit Dart, JDK 21, Android SDK APIs 34, 35 und 36, Build Tools 36.0.0, NDK 28.2.13676358, CMake 3.22.1, `adb`, `sdkmanager` und Flutter-Artefakte für Android. |
| **macOS** | Apple silicon. Native Agent-Datei und Runner-Archiv aus GitHub Releases. | Xcode mit iOS SDK und Swift vom Mac, Flutter aus einer lokalen arm64-Vorlage. Für iOS- und macOS-Builds. [Installation und Pflege](macOS-Agent-installieren) |

## Linux, schlanker Runner

Wähle für den [Linux-Host](Linux-Agent-installieren) unter **Controller setup → Runner hosts** das Profil **Linux base**. Der Installer des Bundles lädt `runrs-runr-linux` und richtet das Profil ein. Stelle im GitHub-Workflow `runs-on.group` auf die freigegebene Gruppe und `runs-on.labels` auf `rr-linux`.

Der schlanke Runner liefert keine vorinstallierte Projekt-Toolchain wie Node.js, Python oder Docker CLI. Ein Workflow kann Tools bei Bedarf im Workspace beziehen. Das Basis-Profil braucht keinen `cache_kind` und keinen Job-Docker-Daemon.

## General, Web- und Docker-Jobs

1. Wähle **General** für den [Linux-Host](Linux-Agent-installieren) und prüfe das Budget unter **Resource budgets**. Der Bundle-Installer lädt das General-Image. Der Workflow fordert `rr-general` an.
2. Für Playwright muss die Projektversion im Lockfile zum vorinstallierten Browser passen. Chromium ist für beide Architekturen enthalten. Browser-Artefakte liegen unter `PLAYWRIGHT_BROWSERS_PATH`. Installiere Projektabhängigkeiten weiterhin aus dem Lockfile, etwa `npm ci`. Passe bei Bedarf die Worker-Anzahl an die verfügbare CPU-Zuteilung an, zum Beispiel `npm run test:e2e -- --workers="$RUNRS_RUNR_CPUS"`.
3. Für Docker-Builds oder Compose-Dienste aktiviere beim Anlegen des Hosts **Give trusted General jobs a private Docker daemon**. Der Daemon verbraucht einen Teil des General-Budgets. `docker version` im Job prüft CLI und Daemon gemeinsam.

General enthält die Linux-Basisschichten bereits im Image. Für einen General-Auftrag muss der Host daher kein separat getaggtes `runrs-runr-linux`-Image bereithalten. Mit Docker aktiviert betreibt der Agent je General-Auftrag einen eigenen privilegierten Daemon. Der Job verwendet dessen Socket. Runner und Daemon teilen sich den Workspace-Pfad `/runner/_work` und den Netzwerk-Namespace, sodass veröffentlichte Ports von Compose-Diensten im Job über Loopback erreichbar sind. Verwende diese Option für vertrauenswürdige Workflows. [Dockerfile](https://github.com/derDeno/runrs-runr/blob/dev/images/linux/general.Dockerfile)

## Android, Flutter und Gradle

1. Wähle **Android** für einen [Linux-x64-Host](Linux-Agent-installieren). Der Installer lädt das passende Image. Der Workflow fordert `rr-android` an.
2. Das SDK liegt im Image unter `/opt/android`, Flutter unter `/opt/flutter`. `ANDROID_HOME`, `ANDROID_SDK_ROOT` und `JAVA_HOME` sind gesetzt. Die Android-SDK-Lizenzen wurden beim Image-Build angenommen. Die normalen App-Schritte wie `flutter pub get` und `flutter test` bzw. `flutter build apk` bleiben im Workflow. Gradle verwendet den Wrapper des Projekts.
3. Gleiche die SDK-, Build-Tools- und NDK-Versionen deines Projekts mit dem Image ab. Halte den Gradle-Heap unter dem Runner-RAM-Limit und reserviere Speicher für Flutter, Kotlin und andere Prozesse. Für einen kleinen Host beginne mit einem Job und begrenze Gradle-Worker nach verfügbarem RAM. Android-Emulatoren gehören nicht zum Image. [Dockerfile](https://github.com/derDeno/runrs-runr/blob/dev/images/linux/android.Dockerfile)

## macOS, Xcode und iOS

Wähle **macOS** auf einem Apple-Silicon-Host. Installiere Xcode lokal. Der Bundle-Installer bereitet GitHub-Runner und Flutter SDK als root-kontrollierte Vorlagen vor. Der Agent kopiert die Vorlagen je Auftrag in einen eigenen Workspace. Der Workflow fordert `rr-macos` an. Auf einem Mac läuft jeweils ein macOS-Auftrag. Für einen Einstieg starte manuell einen unsignierten Build mit `flutter build ios --no-codesign`. [macOS-Agent installieren](macOS-Agent-installieren)
