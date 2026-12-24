## Ersteinrichtung und Netzwerk

- **Setup window closed.** Solange noch kein Admin-Konto angelegt wurde, öffnet `docker compose -f compose.controller.yaml restart runrs-runr-controller` ein neues 15-Minuten-Fenster. Öffne danach die Startseite erneut. Bei einem bereits eingerichteten Volume führt sie zur Anmeldung.
- **Das Formular verlangt einen Einmalcode oder zwölf Passwortzeichen.** Prüfe, ob du den älteren Controller-Build verwendest. [Erststart und Versionshinweis](Controller-installieren#admin-konto-im-15-minuten-fenster-anlegen)
- **Setup-Seite lässt sich vom eigenen Rechner nicht öffnen.** Öffne sie lokal auf dem Docker-Host oder via SSH-Tunnel mit `http://localhost:8082/`. Prüfe bei abweichendem Port den veröffentlichten Port in Compose. Nach der Einrichtung kannst du einen privaten HTTPS-Zugang in **Controller setup → Network** setzen.
- **Controller kann seinen Zustand nicht speichern.** Bei einem Bind Mount prüfe den Schreibzugriff des Container-Benutzers (UID `10001` bei Standard-Docker-Mapping) auf `/state`. [Controller installieren](Controller-installieren)

## Job läuft auf GitHub in die Warteschlange

| Symptom | Prüfung |
| --- | --- |
| Job fehlt auch im Controller | Aktuelle Webhook-Zustellung und letzten REST-Abgleich ansehen. Die Organisation und das Repository müssen unter **Controller setup** ausgewählt sein. Das gesendete Label muss genau einem Controller-Profil entsprechen. |
| Job erscheint, aber ohne Reservierung | Prüfe **Resume starts**, freigegebene Installation, Runner-Gruppe und Host. `runs-on.labels` darf nur das einzelne `rr-`-Profil-Label enthalten. Ein Host mit passendem Profil muss online sein und genügend Budget für einen weiteren Job haben. |
| Reservierung entsteht, aber kein Runner nimmt den Job an | Prüfe, ob die GitHub-Gruppe exakt die freigegebenen privaten Repositories enthält. Vergleiche den **Namen** der Gruppe im Workflow mit der ausgewählten Gruppe in **Controller setup**. Prüfe im Agent-Log das lokale Image, Ressourcen und JIT-Start. |
| Der erwartete Job und der gestartete Job unterscheiden sich | Vergleiche die erwartete und tatsächliche Job-ID im Dashboard. GitHub entscheidet, welcher passende Job den Runner erhält. [Architektur und Jobablauf](Architektur-und-Jobablauf) |
| Bereinigung oder Startstatus bleibt unklar | Host zunächst drainen und Reservierung, GitHub-Runner, Agent-Log und den tatsächlichen Prozess bzw. Containerzustand prüfen. Ein gesperrter Slot kann bedeuten, dass der Agent eine saubere Beendigung noch nicht nachweisen konnte. Vor Freigabe den tatsächlichen Zustand klären. |

[GitHub-App und Workflows](GitHub-App-und-Workflows) · [Caches und Ressourcen](Caches-und-Ressourcen)

## Webhooks, REST und Agent-Verbindung

Die Einladung zur Agent-Anmeldung ist 15 Minuten gültig. Sie gehört zum Host-Bundle und ist vom Erststart des Controllers unabhängig.

- `401 invalid webhook signature` im Webhook bedeutet, dass die Signaturprüfung fehlgeschlagen ist. Prüfe, ob das Secret in GitHub mit dem beim Import hinterlegten Wert übereinstimmt. Prüfe, dass der Reverse-Proxy den ursprünglichen Request-Body und `X-Hub-Signature-256` unverändert durchreicht.
- `403` beim Webhook bedeutet, dass Projektkonfiguration und Absender auseinanderliegen können. Prüfe die App in der Webhook-URL sowie die ausgewählte Organisation und Repository-Freigabe. `404` weist bei erreichbarem Webhook-Dienst auf URL, Methode oder App-Namen hin.
- Bei `401` oder `403` von der GitHub-API prüfe in **Administration** die Verbindung, den App-Schlüssel, die Client-ID, den Installationszugriff und die tatsächlich gewährten Berechtigungen.
- Bei Agent-TLS-Fehlern vergleiche **Private agent address** mit der Adresse aus dem Bundle. Prüfe die Erreichbarkeit des veröffentlichten Compose-Ports vom Agent-Host aus und verwende das CA-Zertifikat aus dem Bundle desselben Controllers. Agent-TLS endet direkt beim Controller. [Controller-Netzwerk](Controller-installieren#netzwerk-in-der-weboberfläche-einstellen)
- Hängt die Anmeldung auf **pending approval**, vergleiche den Fingerprint und genehmige den korrekten Host. Bei einer abgelaufenen Einladung für einen noch nicht angemeldeten Host lade in **Runner hosts** ein neues Bundle herunter. Ersetze bei einem bereits installierten Dienst dessen Einladungsdatei mit denselben Dateirechten und starte den Dienst erneut. Bei einem zuvor angemeldeten Agent achte darauf, dass der Dienst mit seinem ursprünglichen Zustandsverzeichnis startet.

## Docker, Android und macOS

- **Linux-Agent meldet Docker-Zugriffsfehler.** Prüfe Docker Engine, Socket-Pfad und die Gruppen des Dienstkontos. Verwaltete General- und Android-Caches erwarten UID und GID `10001`. Die Host-Ansicht und `docker image inspect <image:tag>` helfen bei fehlendem Image oder falscher Architektur.
- **General-Job erreicht den Docker-Daemon nicht.** Prüfe `trusted_docker`, `docker_image`, Daemon-Budgets und lokal gepulltes Dind-Image. Vergleiche mit dem [Agent-Beispiel](https://github.com/derDeno/runrs-runr/blob/dev/examples/linux-profiles-agent.json). Führe im laufenden General-Job `docker version` aus.
- **Playwright findet Chromium nicht.** Prüfe die Playwright-Version im Lockfile, den Pfad `PLAYWRIGHT_BROWSERS_PATH` und das tatsächliche General-Image. Das vorinstallierte Chromium passt zur im Image installierten Playwright-Version.
- **Android-Build meldet fehlendes SDK, NDK oder Java.** Prüfe `rr-android`, die Agent-Architektur und die Tool-Versionen aus dem [Android-Profil](Runner-Profile#android-flutter-und-gradle). Jobinterne Setup-Schritte können `JAVA_HOME` und `ANDROID_SDK_ROOT` überschreiben.
- **macOS-Host meldet kein einsatzbereites Profil.** Prüfe die gemeldete Toolchain, `xcodebuild -showsdks` unter dem konfigurierten `DEVELOPER_DIR`, die Zuordnung zu den Standardkonten und root-kontrollierte Pfade. `launchctl print system/com.runrs-runr.agent` und die `launchd`-Logs zeigen Startfehler. [macOS-Agent](macOS-Agent-installieren)

## Der Runner-Host hat zu wenig Speicher

Unterscheide RAM-Mangel von vollem Datenträger. Ein Job kann trotz freier CPU im Scheduler warten, wenn ein Profil mehr RAM oder freien Plattenplatz verlangt, als der Host meldet. Bei abgebrochenen Android-Builds prüfe Speicherereignisse des Hosts und reduziere bei Bedarf Parallelität, Gradle-Heap oder Worker. Für vollen Datenträger vergleiche `docker system df`, freien Platz auf dem Docker-Datenpfad und den Verbrauch des Agent-Verzeichnisses. Prüfe inaktive Cache-Bereiche und alte Image-Tags erst nach dem Entleeren des Hosts. [Caches und Ressourcen](Caches-und-Ressourcen)

## Relevante Logs

| Komponente | Zugriff |
| --- | --- |
| Controller | `docker compose -f compose.controller.yaml logs --tail=100 runrs-runr-controller` oder `/state/logs/controller.jsonl` im Container. |
| Linux-Agent | `sudo journalctl -u runrs-runr-agent.service -n 100 --no-pager` oder die rotierenden JSON-Logs unter `/var/lib/runrs-runr/logs/`. |
| macOS-Agent | `launchd.out.log`, `launchd.err.log` und `logs/agent.jsonl` unter `/private/var/lib/runrs-runr-macos/state/`. |
| GitHub | Workflow-Joblog, App-Webhook-Zustellungen und die Runner-Ansicht der Organisation. |

Für eine Fehlermeldung sind Versionen, Zeitstempel, Workflow-Job-ID, Installations-ID und der beobachtete Zustand der Reservierung hilfreich. Entferne Schlüssel, Einladungen, Tokens und JIT-Konfiguration aus geteilten Ausgaben.
