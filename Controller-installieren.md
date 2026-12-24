## Controller mit Docker Compose starten

Voraussetzung ist ein Linux-Host mit Docker Engine und Compose v2. Der Controller braucht ausgehenden HTTPS-Zugriff auf GitHub. Lade [compose.controller.yaml](https://github.com/derDeno/runrs-runr/blob/dev/compose.controller.yaml) herunter oder verwende die Datei aus dem `dev`-Checkout.

```sh
git clone --branch dev https://github.com/derDeno/runrs-runr.git
cd runrs-runr
docker compose -f compose.controller.yaml up --pull always -d --wait
```

Für eine neue Installation sind **ein veröffentlichter Port und ein beschreibbarer Mount unter `/state`** die beiden Deployment-Einstellungen. Die Datei nutzt standardmäßig `127.0.0.1:8082:8080` und das benannte Volume `controller-state`. Bei einem Bind Mount muss der Container-Benutzer mit UID `10001` Zugriff auf das Verzeichnis haben. Der Mount nimmt unter anderem die Konfiguration, SQLite-Datenbanken, GitHub-App-Zugangsdaten und die Host-CA auf. Behalte ihn beim Update bei. [Betrieb und Updates](Betrieb-und-Updates)

Der Standard-Tag ist `:dev`. Für einen festen Stand setze `RUNRS_RUNR_TAG`, zum Beispiel auf `0.1.0-dev-gb677df48cb9f`. Alternativ gib eine vollständige Referenz in `RUNRS_RUNR_CONTROLLER_IMAGE` an. [Controller-Image in GHCR](https://github.com/derDeno/runrs-runr/pkgs/container/runrs-runr-controller)

## Admin-Konto im 15-Minuten-Fenster anlegen

1. Lass den Port für die Ersteinrichtung auf Loopback. Öffne `http://localhost:8082/` auf dem Docker-Host oder über einen SSH-Tunnel. Der Standard-Port lässt sich mit `ssh -N -L 8082:127.0.0.1:8082 BENUTZER@CONTROLLER-HOST` weiterleiten.
2. Der Assistent öffnet sich direkt. Setze das Passwort für `admin` mit mindestens **sechs Zeichen** und bestätige es. Melde dich anschließend an und öffne **Controller setup**.

Die **15 Minuten zählen ab dem Start** des Controllers mit einem noch nicht eingerichteten Volume. Läuft das Fenster vorher ab, öffnet `docker compose -f compose.controller.yaml restart runrs-runr-controller` ein neues. Nach Anlegen des Kontos führt die Startseite auch nach einem Neustart zur Anmeldung. Die übrigen Einstellungen sind nach Anmeldung jederzeit verfügbar.

<details>
<summary>Älterer Dev-Build zeigt „One-time setup code“</summary>

Der veröffentlichte Build `0.1.0-dev-gb677df48cb9f` fordert beim Erststart einen Code und mindestens zwölf Passwortzeichen. Falls dein Formular dieses Feld zeigt, lies den Code auf dem Docker-Host aus. Nach Ablauf des Fensters starte den Controller neu und lies den neuen Code aus.

```sh
docker compose -f compose.controller.yaml exec -T runrs-runr-controller cat /state/.setup-code
```

</details>

## Netzwerk in der Weboberfläche einstellen

Unter **Controller setup → Network** trägst du je nach Einsatz die folgenden Adressen ein. Alle drei Wege verwenden denselben veröffentlichten Controller-Port als Ziel auf dem Docker-Host.

| Feld | Beispiel | Anschluss |
| --- | --- | --- |
| **Private agent address** | `https://ci.example.net:8082` | Direkte HTTPS-Verbindung vom Agent zum Controller. Verwende den tatsächlich erreichbaren privaten DNS-Namen oder die IP mit dem veröffentlichten Port. Der Controller erzeugt die Zertifikate, und der Agent erhält das öffentliche CA-Zertifikat im Paket. |
| **Public webhook address** | `https://hooks.example.net` | Der öffentliche HTTPS-Reverse-Proxy reicht `POST /webhooks/github/*` an den **HTTP**-Port des Controllers durch. Trage hier die Origin ohne Pfad ein. Die konkrete URL pro App zeigt die Oberfläche nach dem Verbinden an. |
| **Private admin HTTPS address** | `https://ci-admin.example.net` | Optional für einen privaten HTTPS-Reverse-Proxy vor Dashboard und Admin-Oberfläche. Der Proxy verbindet sich per HTTP zum Controller und erhält den ursprünglichen `Host`-Header. Der lokale SSH-Zugang bleibt eine Option. |

Sobald das Admin-Konto angelegt ist, kannst du den Port für Agenten auf anderen Rechnern erreichbar machen. Binde ihn an eine erreichbare private Schnittstelle oder veröffentliche ihn mit passenden Firewall-Regeln. Bei einem Proxy für die Agent-Schnittstelle muss Agent-TLS bis zum Controller durchgereicht werden. Der öffentliche GitHub-Webhook hat seine eigene HTTPS-Origin. Der REST-Abgleich kann schon über ausgehendes HTTPS funktionieren, während du die öffentliche Webhook-Route einrichtest.

Unter **Parallel jobs per Linux host** wählst du einen oder zwei Slots. Mit einem Slot kannst du den ersten Host über mehrere Organisationen hinweg nutzen. Die Budgets pro Profil stehen unter **Resource budgets**. [Caches und Ressourcen](Caches-und-Ressourcen)

## GitHub und Hosts verbinden

1. [GitHub-App verbinden](GitHub-App-und-Workflows) und die privaten Repositories pro Organisation auswählen.
2. Einen [Linux-Host](Linux-Agent-installieren) oder [Apple-Silicon-Mac](macOS-Agent-installieren) in **Runner hosts** konfigurieren und das Installationspaket herunterladen.
3. Unter **Administration → Hosts** den Fingerprint abgleichen und den Agent genehmigen. Prüfe, dass der Host seine Profile und Ressourcen meldet. Aktiviere **Resume starts**, wenn GitHub-Verbindung, Freigaben und Host geprüft sind. [Test-Workflow](GitHub-App-und-Workflows#einen-job-manuell-ausprobieren)

Vor späteren Konfigurationsänderungen an einem aktiven Planer pausiere neue Starts in **Administration** und warte, bis laufende Reservierungen bereinigt sind.

## Bestehende dateibasierte Installation

Für bestehende Installationen mit `github.json`, `pilot.json` und eigener Host-CA gibt es weiterhin den dateibasierten Start über `compose.github.yaml` und optional `compose.pilot.yaml`. Behalte dabei das bisherige Compose-Projekt und den Zustandsmount. Plane einen Wechsel auf die Web-Einrichtung als separate Einrichtung mit gesichertem altem Zustand. [Dateibasierte Einrichtung](https://github.com/derDeno/runrs-runr/blob/dev/README.md#observe-github-actions-jobs-with-config-files) · [Native Linux-Downloads](https://github.com/derDeno/runrs-runr/releases)
